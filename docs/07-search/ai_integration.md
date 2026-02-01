# AI/LLM Integration

**Status:** Specified  
**Priority:** MEDIUM  
**Target:** v0.2  
**Dependencies:** Vector search, Runtime, Storage

Native AI integration enables applications to generate embeddings, perform semantic search, and interact with large language models (LLMs) directly within the Icing platform. This eliminates the need for external vector databases or separate AI pipelines.

## Overview

### Capabilities

| Feature | Description |
|---------|-------------|
| **Automatic Embeddings** | Generate embeddings on data changes |
| **Vector Search** | Semantic similarity search |
| **LLM Gateway** | Unified API for multiple providers |
| **RAG Pipeline** | Retrieval-Augmented Generation |
| **AI Functions** | LLM-powered backend functions |
| **Usage Tracking** | Monitor and limit AI usage |

### Supported Providers

| Provider | Embeddings | LLM | Image |
|----------|------------|-----|-------|
| **OpenAI** | ✅ text-embedding-3 | ✅ GPT-4, GPT-3.5 | ✅ DALL-E |
| **Anthropic** | ❌ | ✅ Claude | ❌ |
| **Cohere** | ✅ embed | ✅ Command | ❌ |
| **Azure OpenAI** | ✅ | ✅ | ✅ |
| **Local (Ollama)** | ✅ | ✅ Llama, Mistral | ❌ |
| **Self-hosted** | ⚠️ Custom | ⚠️ Custom | ⚠️ Custom |

## Configuration

### icing.toml

```toml
[ai]
enabled = true

# Default provider
default_provider = "openai"

# Provider configurations
[ai.providers.openai]
api_key = "${OPENAI_API_KEY}"
organization = "${OPENAI_ORG_ID}"  # Optional

[ai.providers.anthropic]
api_key = "${ANTHROPIC_API_KEY}"

[ai.providers.cohere]
api_key = "${COHERE_API_KEY}"

[ai.providers.ollama]
base_url = "http://localhost:11434"  # Local Ollama instance

# Rate limiting
[ai.rate_limits]
requests_per_minute = 60
tokens_per_day = 100000
max_concurrent = 10

# Caching
[ai.cache]
enabled = true
ttl_seconds = 3600  # Cache embeddings for 1 hour

# Usage tracking
[ai.usage]
track_requests = true
track_tokens = true
alert_threshold = 0.8  # Alert at 80% of quota
```

## Automatic Embeddings

### Schema Definition

```typescript
// Schema with automatic embeddings
export default defineSchema({
  documents: {
    title: { type: 'string' },
    content: { type: 'string' },
    
    // Automatic embedding field
    embedding: embedding({
      source: 'content',  // Field to embed
      provider: 'openai',
      model: 'text-embedding-3-small',
      dimensions: 1536,
      
      // When to update
      on: ['insert', 'update'],  // Regenerate on changes
      
      // Optional: custom prompt
      prompt: (doc) => `Title: ${doc.title}\n\n${doc.content}`
    })
  }
});
```

### Database Schema

```sql
-- Documents with embeddings
CREATE TABLE documents (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    
    -- Embedding vector (stored as array or use pgvector)
    embedding VECTOR(1536),
    
    -- Metadata
    embedding_model TEXT,
    embedded_at TIMESTAMPTZ,
    
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Vector index for similarity search
CREATE INDEX idx_documents_embedding 
ON documents USING ivfflat (embedding vector_cosine_ops);
```

### Backend Function

```typescript
// functions/semantic_search.ts
import { query } from '@icing/sdk';

export default query({
  args: {
    query: { type: 'string' },
    limit: { type: 'number', default: 10 }
  },
  
  handler: async (ctx, args) => {
    // Generate embedding for query
    const queryEmbedding = await ctx.ai.embed({
      input: args.query,
      provider: 'openai',
      model: 'text-embedding-3-small'
    });
    
    // Semantic search
    const results = await ctx.db.table('documents')
      .vectorSearch('embedding', {
        query: queryEmbedding,
        metric: 'cosine',
        topK: args.limit,
        minScore: 0.7  // Similarity threshold
      });
    
    return results.map(r => ({
      id: r.id,
      title: r.title,
      content: r.content.substring(0, 200),
      score: r._score
    }));
  }
});
```

## LLM Gateway

### Basic Chat Completion

```typescript
// functions/chat.ts
import { action } from '@icing/sdk';

export default action({
  args: {
    message: { type: 'string' },
    conversationId: { type: 'string', optional: true }
  },
  
  handler: async (ctx, args) => {
    // Get conversation history
    const history = args.conversationId 
      ? await ctx.db.table('messages').filter({ 
          conversation_id: args.conversationId 
        }).collect()
      : [];
    
    // Build messages
    const messages = [
      { role: 'system', content: 'You are a helpful assistant.' },
      ...history.map(m => ({ role: m.role, content: m.content })),
      { role: 'user', content: args.message }
    ];
    
    // Call LLM
    const response = await ctx.ai.chat({
      provider: 'openai',
      model: 'gpt-4',
      messages,
      temperature: 0.7,
      max_tokens: 1000
    });
    
    // Store message
    const messageId = await ctx.db.table('messages').insert({
      conversation_id: args.conversationId || generateId(),
      role: 'assistant',
      content: response.content,
      tokens_used: response.usage.total_tokens
    });
    
    return {
      messageId,
      content: response.content,
      tokensUsed: response.usage.total_tokens
    };
  }
});
```

### Streaming Responses

```typescript
// functions/chat_stream.ts
import { httpAction } from '@icing/sdk';

export default httpAction({
  handler: async (ctx, req) => {
    const { message } = await req.json();
    
    const stream = await ctx.ai.chatStream({
      provider: 'openai',
      model: 'gpt-4',
      messages: [{ role: 'user', content: message }]
    });
    
    return new Response(stream, {
      headers: {
        'Content-Type': 'text/event-stream',
        'Cache-Control': 'no-cache'
      }
    });
  }
});
```

### Multi-Provider Fallback

```typescript
// Automatic fallback on failure
const response = await ctx.ai.chat({
  messages: [{ role: 'user', content: 'Hello' }],
  
  // Try providers in order
  providers: [
    { name: 'openai', model: 'gpt-4' },
    { name: 'anthropic', model: 'claude-3-opus-20240229' },
    { name: 'openai', model: 'gpt-3.5-turbo' }  // Fallback
  ],
  
  // Retry configuration
  retry: {
    attempts: 3,
    backoff: 'exponential'
  }
});
```

## RAG (Retrieval-Augmented Generation)

### RAG Pipeline

```typescript
// functions/rag_chat.ts
import { action } from '@icing/sdk';

export default action({
  args: {
    question: { type: 'string' }
  },
  
  handler: async (ctx, args) => {
    // 1. Generate embedding for question
    const questionEmbedding = await ctx.ai.embed({
      input: args.question
    });
    
    // 2. Retrieve relevant documents
    const documents = await ctx.db.table('knowledge_base')
      .vectorSearch('embedding', {
        query: questionEmbedding,
        topK: 5,
        minScore: 0.75
      });
    
    // 3. Build context
    const context = documents
      .map(d => `Source: ${d.title}\n${d.content}`)
      .join('\n\n---\n\n');
    
    // 4. Generate answer with context
    const response = await ctx.ai.chat({
      provider: 'openai',
      model: 'gpt-4',
      messages: [
        {
          role: 'system',
          content: `You are a helpful assistant. Answer based on the provided context. 
                   If the answer is not in the context, say "I don't know".`
        },
        {
          role: 'user',
          content: `Context:\n${context}\n\nQuestion: ${args.question}`
        }
      ]
    });
    
    // 5. Return with sources
    return {
      answer: response.content,
      sources: documents.map(d => ({
        id: d.id,
        title: d.title,
        score: d._score
      })),
      tokensUsed: response.usage.total_tokens
    };
  }
});
```

### Smart Chunking

```typescript
// Automatic document chunking for better retrieval
export default defineSchema({
  documents: {
    title: { type: 'string' },
    content: { type: 'string' },
    
    // Chunked embeddings
    chunks: embeddingChunks({
      source: 'content',
      chunkSize: 512,      // Tokens per chunk
      chunkOverlap: 50,    // Overlap between chunks
      provider: 'openai',
      model: 'text-embedding-3-small'
    })
  }
});

// Query across chunks
const results = await ctx.db.table('documents')
  .vectorSearch('chunks.embedding', {
    query: queryEmbedding,
    topK: 5,
    // Returns parent document with relevant chunks
    includeParent: true
  });
```

## AI-Powered Functions

### Smart Categorization

```typescript
// functions/auto_categorize.ts
import { job } from '@icing/sdk';

export default job({
  args: {
    documentId: { type: 'string' }
  },
  
  handler: async (ctx, args) => {
    const doc = await ctx.db.table('documents').get(args.documentId);
    
    // Get available categories
    const categories = await ctx.db.table('categories')
      .map(c => c.name);
    
    // Ask LLM to categorize
    const response = await ctx.ai.chat({
      provider: 'openai',
      model: 'gpt-3.5-turbo',
      messages: [{
        role: 'user',
        content: `Categorize this document into one of: ${categories.join(', ')}
                 
                 Title: ${doc.title}
                 Content: ${doc.content.substring(0, 1000)}
                 
                 Respond with just the category name.`
      }],
      temperature: 0.3  // Low temperature for consistency
    });
    
    const category = response.content.trim();
    
    // Update document
    await ctx.db.table('documents').update(args.documentId, {
      category,
      ai_categorized: true,
      categorized_at: ctx.time.now()
    });
    
    return { category };
  }
});
```

### Content Generation

```typescript
// functions/generate_description.ts
import { action } from '@icing/sdk';

export default action({
  args: {
    productId: { type: 'string' },
    tone: { type: 'string', default: 'professional' }
  },
  
  handler: async (ctx, args) => {
    const product = await ctx.db.table('products').get(args.productId);
    
    const response = await ctx.ai.chat({
      provider: 'openai',
      model: 'gpt-4',
      messages: [{
        role: 'user',
        content: `Write a ${args.tone} product description (max 100 words):
                 
                 Product: ${product.name}
                 Features: ${product.features.join(', ')}
                 Target audience: ${product.target_audience}`
      }],
      max_tokens: 200
    });
    
    // Update product
    await ctx.db.table('products').update(args.productId, {
      description: response.content,
      description_generated: true
    });
    
    return { description: response.content };
  }
});
```

## Image Generation

```typescript
// functions/generate_image.ts
import { action } from '@icing/sdk';

export default action({
  args: {
    prompt: { type: 'string' },
    size: { type: 'string', default: '1024x1024' }
  },
  
  handler: async (ctx, args) => {
    // Generate image
    const result = await ctx.ai.image.generate({
      provider: 'openai',
      model: 'dall-e-3',
      prompt: args.prompt,
      size: args.size,
      quality: 'standard'
    });
    
    // Download and store
    const imageBlob = await fetch(result.url).then(r => r.blob());
    
    const storagePath = await ctx.storage.upload({
      data: imageBlob,
      path: `generated/${generateId()}.png`,
      contentType: 'image/png'
    });
    
    // Store metadata
    const imageId = await ctx.db.table('generated_images').insert({
      prompt: args.prompt,
      storage_path: storagePath,
      model: 'dall-e-3',
      generated_at: ctx.time.now()
    });
    
    return {
      imageId,
      url: await ctx.storage.getSignedUrl(storagePath, { ttl: 3600 })
    };
  }
});
```

## Usage Tracking & Quotas

### Per-Organization Quotas

```toml
[ai.quotas]
# Default quotas
default_daily_tokens = 100000
default_monthly_cost_usd = 50

# Organization overrides
[[ai.quotas.organizations]]
org_id = "org_premium"
daily_tokens = 1000000
monthly_cost_usd = 500

[[ai.quotas.organizations]]
org_id = "org_enterprise"
unlimited = true
```

### Usage Monitoring

```typescript
// functions/check_usage.ts
import { query } from '@icing/sdk';

export default query({
  handler: async (ctx) => {
    // Get current usage
    const usage = await ctx.ai.getUsage({
      period: 'current_month'
    });
    
    // Check against quota
    const quota = await ctx.ai.getQuota();
    
    return {
      tokensUsed: usage.tokens,
      requestsMade: usage.requests,
      estimatedCost: usage.estimatedCostUsd,
      quotaPercent: (usage.tokens / quota.tokens) * 100,
      remainingTokens: quota.tokens - usage.tokens
    };
  }
});
```

### Rate Limiting

```typescript
// Automatic rate limiting
const response = await ctx.ai.chat({
  messages: [...],
  
  // Per-request rate limit check
  rateLimitKey: ctx.auth.userId,  // Rate limit per user
  rateLimit: {
    requests: 10,
    window: '1m'  // 10 requests per minute
  }
});

// Or use default org limits
```

## Local AI (Ollama)

### Self-Hosted Models

```typescript
// Use local Ollama for cost-effective inference
const response = await ctx.ai.chat({
  provider: 'ollama',
  model: 'llama2:13b',  // Local model
  messages: [{ role: 'user', content: 'Hello' }]
});

// Local embeddings
const embedding = await ctx.ai.embed({
  provider: 'ollama',
  model: 'nomic-embed-text',
  input: 'Text to embed'
});
```

### Fallback Strategy

```typescript
// Use local for simple tasks, cloud for complex
async function smartChat(ctx, messages) {
  // Try local first for simple queries
  if (isSimpleQuery(messages)) {
    try {
      return await ctx.ai.chat({
        provider: 'ollama',
        model: 'mistral:7b',
        messages
      });
    } catch {
      // Fallback to cloud
    }
  }
  
  // Use cloud for complex queries
  return await ctx.ai.chat({
    provider: 'openai',
    model: 'gpt-4',
    messages
  });
}
```

## Caching

### Embedding Cache

```typescript
// Embeddings are automatically cached
const embedding1 = await ctx.ai.embed({
  input: 'Hello world',
  provider: 'openai'
});
// ^ Makes API call

const embedding2 = await ctx.ai.embed({
  input: 'Hello world',
  provider: 'openai'
});
// ^ Returns cached result (no API call)
```

### Response Cache

```typescript
// Cache LLM responses for identical prompts
const response = await ctx.ai.chat({
  messages: [{ role: 'user', content: 'What is 2+2?' }],
  cache: {
    enabled: true,
    ttl: 3600,  // Cache for 1 hour
    key: 'math-questions'  // Custom cache namespace
  }
});
```

## Testing

### Mock AI Responses

```typescript
import { mockAI } from '@icing/testing';

test('categorizes documents', async () => {
  mockAI.chat({
    response: { content: 'Technology' }
  });
  
  const result = await autoCategorize({ documentId: '1' });
  expect(result.category).toBe('Technology');
});

test('generates embeddings', async () => {
  mockAI.embed({
    response: [0.1, 0.2, 0.3, ...]  // 1536 dimensions
  });
  
  const embedding = await ctx.ai.embed({ input: 'Test' });
  expect(embedding).toHaveLength(1536);
});
```

### Cost Estimation

```typescript
// Preview costs before running
const estimate = await ctx.ai.estimateCost({
  operation: 'chat',
  model: 'gpt-4',
  inputTokens: 1000,
  outputTokens: 500
});

console.log(`Estimated cost: $${estimate.costUsd}`);
```

## Security Considerations

### Input Validation

```typescript
// Sanitize inputs to prevent prompt injection
const sanitized = ctx.ai.sanitizeInput(userInput);

// Or use structured prompts
const response = await ctx.ai.chat({
  messages: [{
    role: 'user',
    content: ctx.ai.template`
      Summarize this text: {{text}}
    `,
    variables: {
      text: userInput  // Automatically escaped
    }
  }]
});
```

### Content Filtering

```toml
[ai.safety]
enabled = true

# Block harmful content
[ai.safety.filters]
toxicity = true
hate_speech = true
pii_detection = true

# Custom blocklist
blocked_terms = ['spam', 'scam']
```

## Competitor Comparison

| Feature | Icing | Supabase | Firebase | Appwrite |
|---------|-------|----------|----------|----------|
| Auto embeddings | ✅ Native | ⚠️ pgvector only | ✅ Vertex AI | ❌ |
| Vector search | ✅ Native | ✅ pgvector | ✅ Vector search | ❌ |
| LLM gateway | ✅ Unified | ❌ | ✅ Vertex AI | ❌ |
| Multi-provider | ✅ | ❌ | ❌ Google only | ❌ |
| Local AI | ✅ Ollama | ❌ | ❌ | ❌ |
| RAG pipeline | ✅ Built-in | ❌ Manual | ⚠️ Partial | ❌ |
| Usage tracking | ✅ Built-in | ❌ | ✅ Cloud | ❌ |

## Future Enhancements

- **Fine-tuning** - Custom model training
- **Multi-modal** - Video, audio processing
- **Agent framework** - Autonomous AI agents
- **Prompt management** - Versioned prompt templates
- **A/B testing** - Compare model performance
- **Cost optimization** - Automatic provider selection
