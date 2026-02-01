# Image Transformations

**Status:** Ready for Implementation
**Priority:** Medium
**Dependencies:** storage.md, storage_interface.md

This document specifies on-the-fly image transformation capabilities for the Orbit file storage system, enabling dynamic resizing, format conversion, and optimization.

## Overview

Image transformations allow clients to request modified versions of stored images through URL parameters, enabling responsive images, thumbnails, and format optimization without storing multiple copies.

## Features

| Transformation | Description | Use Case |
|---------------|-------------|----------|
| **Resize** | Change dimensions (width/height) | Thumbnails, responsive images |
| **Crop** | Extract region from image | Profile pictures, focus areas |
| **Format** | Convert between image formats | WebP for browsers, JPEG for compatibility |
| **Quality** | Adjust compression quality | Bandwidth optimization |
| **Rotate** | Rotate image | EXIF orientation correction |
| **Fit** | Object-fit behavior (cover, contain, fill) | Responsive layouts |
| **Blur** | Apply Gaussian blur | Placeholder images, privacy |
| **Brightness/Contrast** | Adjust image appearance | Image enhancement |

## API Design

### URL-Based Transformations

Transformations are specified via query parameters on storage URLs:

```
https://storage.orbit.io/files/{storage_id}?w=800&h=600&fit=cover&q=80&f=webp
```

### Parameters

| Parameter | Type | Range | Default | Description |
|-----------|------|-------|---------|-------------|
| `w` | integer | 1-8192 | - | Target width in pixels |
| `h` | integer | 1-8192 | - | Target height in pixels |
| `fit` | string | cover, contain, fill, inside, outside | cover | Resize fit mode |
| `q` | integer | 1-100 | 85 | JPEG/WebP quality (%) |
| `f` | string | auto, webp, jpeg, png, avif | auto | Output format |
| `crop` | string | - | - | Crop region (x,y,w,h) |
| `rot` | integer | 0, 90, 180, 270 | 0 | Rotation angle |
| `blur` | float | 0-100 | 0 | Gaussian blur radius |
| `bright` | integer | -100 to 100 | 0 | Brightness adjustment |
| `contrast` | integer | -100 to 100 | 0 | Contrast adjustment |
| `sat` | integer | -100 to 100 | 0 | Saturation adjustment |

### Fit Modes

```rust
pub enum ImageFit {
    /// Cover the entire area, cropping if necessary
    Cover,
    /// Fit within dimensions, letterboxing if necessary
    Contain,
    /// Fill exact dimensions, stretching if necessary
    Fill,
    /// Scale to fit within dimensions, maintaining aspect ratio
    Inside,
    /// Scale to cover dimensions, maintaining aspect ratio
    Outside,
}
```

## Usage Examples

### Responsive Image

```html
<img src="https://storage.orbit.io/files/img_123?w=800&q=80&f=webp"
     srcset="https://storage.orbit.io/files/img_123?w=400&q=80&f=webp 400w,
             https://storage.orbit.io/files/img_123?w=800&q=80&f=webp 800w,
             https://storage.orbit.io/files/img_123?w=1200&q=80&f=webp 1200w"
     sizes="(max-width: 600px) 400px, 800px"
     alt="Responsive image">
```

### Profile Picture Thumbnail

```
https://storage.orbit.io/files/avatar_456?w=200&h=200&fit=cover&crop=faces
```

### Placeholder Blur

```
https://storage.orbit.io/files/hero_789?w=50&blur=20&q=30
```

### Format Optimization

```
https://storage.orbit.io/files/product_123?w=600&f=auto
```

The `auto` format selects the best format based on Accept headers (WebP, AVIF, JPEG).

## Implementation

### Architecture

```
┌─────────────┐     Request Image       ┌─────────────┐
│   Client    │────────────────────────▶│    CDN      │
│             │                         │   (Cache)   │
│             │◀────────────────────────│             │
│             │   Transformed Image     │             │
└─────────────┘                         └──────┬──────┘
                                               │
                          Cache Miss           │
                                               ▼
                                        ┌─────────────┐
                                        │   Gateway   │
                                        │             │
                                        └──────┬──────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │  Transform  │
                                        │   Service   │
                                        │             │
                                        │ ┌─────────┐ │
                                        │ │ Decode  │ │
                                        │ │ Apply   │ │
                                        │ │ Encode  │ │
                                        │ └─────────┘ │
                                        └─────────────┘
```

### Service Interface

```rust
pub struct ImageTransformService {
    storage: Arc<dyn StorageProvider>,
    cache: Arc<dyn Cache>,
    config: TransformConfig,
}

pub struct TransformConfig {
    /// Maximum output dimensions
    pub max_width: u32,
    pub max_height: u32,
    /// Maximum input file size
    pub max_input_size: usize,
    /// Output quality range
    pub default_quality: u8,
    /// Supported formats
    pub supported_formats: Vec<ImageFormat>,
    /// Cache TTL for transformed images
    pub cache_ttl: Duration,
}

pub struct TransformRequest {
    pub storage_id: StorageId,
    pub transformations: Transformations,
    pub accept_formats: Vec<ImageFormat>,
}

pub struct Transformations {
    pub width: Option<u32>,
    pub height: Option<u32>,
    pub fit: ImageFit,
    pub quality: u8,
    pub format: OutputFormat,
    pub crop: Option<CropRegion>,
    pub rotate: Rotation,
    pub blur: Option<f32>,
    pub brightness: i8,
    pub contrast: i8,
    pub saturation: i8,
}

pub struct TransformResult {
    pub image_data: Bytes,
    pub content_type: String,
    pub width: u32,
    pub height: u32,
    pub cache_key: String,
}
```

### Processing Pipeline

```rust
impl ImageTransformService {
    pub async fn transform(
        &self,
        request: TransformRequest,
    ) -> Result<TransformResult, TransformError> {
        // Check cache
        let cache_key = self.generate_cache_key(&request);
        if let Some(cached) = self.cache.get(&cache_key).await? {
            return Ok(cached);
        }

        // Fetch original
        let original = self.storage.get(&request.storage_id).await?;

        // Validate input
        self.validate_input(&original)?;

        // Decode
        let mut image = self.decode(&original)?;

        // Apply transformations
        image = self.apply_transforms(image, &request.transformations)?;

        // Encode
        let encoded = self.encode(image, &request.transformations)?;

        // Build result
        let result = TransformResult {
            image_data: encoded.data,
            content_type: encoded.content_type,
            width: encoded.width,
            height: encoded.height,
            cache_key: cache_key.clone(),
        };

        // Cache result
        self.cache.set(cache_key, &result, self.config.cache_ttl).await?;

        Ok(result)
    }

    fn decode(&self, data: &Bytes) -> Result<DynamicImage, DecodeError> {
        // Use image crate or similar
        let format = image::guess_format(data)?;
        let image = image::load_from_memory_with_format(data, format)?;
        Ok(image)
    }

    fn apply_transforms(
        &self,
        mut image: DynamicImage,
        transforms: &Transformations,
    ) -> Result<DynamicImage, TransformError> {
        // Apply rotation first
        image = match transforms.rotate {
            Rotation::R90 => image.rotate90(),
            Rotation::R180 => image.rotate180(),
            Rotation::R270 => image.rotate270(),
            Rotation::R0 => image,
        };

        // Apply crop
        if let Some(crop) = &transforms.crop {
            image = image.crop(
                crop.x,
                crop.y,
                crop.width,
                crop.height,
            );
        }

        // Apply resize with fit mode
        if let (Some(w), Some(h)) = (transforms.width, transforms.height) {
            image = match transforms.fit {
                ImageFit::Cover => image.resize_to_fill(w, h, FilterType::Lanczos3),
                ImageFit::Contain => image.resize(w, h, FilterType::Lanczos3),
                ImageFit::Fill => image.resize_exact(w, h, FilterType::Lanczos3),
                ImageFit::Inside => image.resize(w, h, FilterType::Lanczos3),
                ImageFit::Outside => image.resize(w, h, FilterType::Lanczos3),
            };
        } else if let Some(w) = transforms.width {
            let ratio = w as f32 / image.width() as f32;
            let h = (image.height() as f32 * ratio) as u32;
            image = image.resize(w, h, FilterType::Lanczos3);
        } else if let Some(h) = transforms.height {
            let ratio = h as f32 / image.height() as f32;
            let w = (image.width() as f32 * ratio) as u32;
            image = image.resize(w, h, FilterType::Lanczos3);
        }

        // Apply blur
        if let Some(radius) = transforms.blur {
            image = image.blur(radius);
        }

        // Apply brightness/contrast/saturation
        if transforms.brightness != 0 || transforms.contrast != 0 || transforms.saturation != 0 {
            image = self.apply_color_adjustments(image, transforms)?;
        }

        Ok(image)
    }

    fn encode(
        &self,
        image: DynamicImage,
        transforms: &Transformations,
    ) -> Result<EncodedImage, EncodeError> {
        let mut buffer = Vec::new();

        let format = match transforms.format {
            OutputFormat::Auto => self.select_format(&transforms.accept_formats),
            OutputFormat::Webp => ImageOutputFormat::WebP,
            OutputFormat::Jpeg => ImageOutputFormat::Jpeg(transforms.quality),
            OutputFormat::Png => ImageOutputFormat::Png,
            OutputFormat::Avif => ImageOutputFormat::Avif,
        };

        image.write_to(&mut Cursor::new(&mut buffer), format)?;

        Ok(EncodedImage {
            data: Bytes::from(buffer),
            content_type: format.to_mime_type(),
            width: image.width(),
            height: image.height(),
        })
    }
}
```

## Face Detection Cropping

For profile pictures and portraits, automatic face detection can improve cropping:

```rust
pub struct FaceDetectionConfig {
    /// Enable face-aware cropping
    pub enabled: bool,
    /// Padding around detected face (percentage)
    pub padding_percent: f32,
    /// Minimum face size (percentage of image)
    pub min_face_size: f32,
}

impl ImageTransformService {
    fn apply_face_crop(
        &self,
        image: &DynamicImage,
        target_width: u32,
        target_height: u32,
    ) -> Result<CropRegion, Error> {
        // Use face detection library (e.g., dlib, opencv)
        let faces = self.detect_faces(image)?;

        if faces.is_empty() {
            // Fall back to center crop
            return self.center_crop(image, target_width, target_height);
        }

        // Use largest face
        let face = faces.iter()
            .max_by_key(|f| f.width * f.height)
            .unwrap();

        // Calculate crop with padding
        let padding = (face.width as f32 * self.config.face_padding) as u32;

        Ok(CropRegion {
            x: (face.x.saturating_sub(padding)).min(image.width() - target_width),
            y: (face.y.saturating_sub(padding)).min(image.height() - target_height),
            width: target_width,
            height: target_height,
        })
    }
}
```

## Caching Strategy

Transformed images are cached using a content-addressed key:

```rust
fn generate_cache_key(&self, request: &TransformRequest) -> String {
    let mut hasher = Sha256::new();
    hasher.update(request.storage_id.as_bytes());
    hasher.update(&serde_json::to_vec(&request.transformations).unwrap());

    format!("transform:{}", hex::encode(hasher.finalize()))
}
```

Cache headers:

```http
HTTP/1.1 200 OK
Content-Type: image/webp
Cache-Control: public, max-age=31536000, immutable
ETag: "abc123..."
Vary: Accept
```

## Rate Limiting

```rust
pub struct TransformRateLimits {
    /// Transformations per minute per IP
    pub per_ip: u32,
    /// Transformations per minute per storage ID
    pub per_storage: u32,
    /// Total transformation bandwidth per minute
    pub bandwidth_limit: usize,
}
```

## Security

1. **Input validation** - Reject malformed images
2. **Resource limits** - Prevent DoS via large images
3. **Access control** - Respect original file ACLs
4. **Signature validation** - Optional signed URLs for transforms

## SDK Integration

### TypeScript SDK

```typescript
import { useImageUrl } from "@orbit/react";

function ProductImage({ productId }: { productId: string }) {
  // Generates responsive image URLs with automatic format selection
  const imageUrl = useImageUrl(productId, {
    width: 800,
    quality: 85,
    format: "auto",
  });

  return <img src={imageUrl} alt="Product" />;
}

// Hook generates:
// https://storage.orbit.io/files/prod_123?w=800&q=85&f=webp
```

## Error Handling

| Error | HTTP Status | Description |
|-------|-------------|-------------|
| `image_not_found` | 404 | Storage ID doesn't exist |
| `invalid_transform` | 400 | Invalid transformation parameters |
| `unsupported_format` | 400 | Input format not supported |
| `image_too_large` | 413 | Input exceeds max size |
| `transform_failed` | 500 | Processing error |

## Metrics

```rust
pub struct TransformMetrics {
    /// Transform requests by type
    pub requests_total: CounterVec<["transform_type"]>,
    /// Transform latency
    pub duration_seconds: Histogram,
    /// Cache hit rate
    pub cache_hits: Counter,
    pub cache_misses: Counter,
    /// Output size distribution
    pub output_bytes: Histogram,
    /// Errors by type
    pub errors_total: CounterVec<["error_type"]>,
}
```

## Related Specifications

- `storage.md` - File storage system
- `storage_interface.md` - Storage abstraction
- `api.md` - HTTP API patterns

