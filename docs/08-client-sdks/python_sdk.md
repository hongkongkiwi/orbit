# Python SDK

**Status:** Specified  
**Priority:** MEDIUM  
**Target:** v0.2  
**Dependencies:** Runtime, HTTP API

The Python SDK enables Python developers to interact with Icing backends. It supports both client-side usage (server-to-server calls) and backend function development (background jobs, data processing, ML pipelines).

## Overview

### Use Cases

| Use Case | Description |
|----------|-------------|
| **Data Science** | Process data with pandas, numpy, scikit-learn |
| **ML/AI** | Run inference, generate embeddings, train models |
| **Backend Jobs** | Background processing, ETL pipelines |
| **Automation** | Scripts, cron jobs, data migrations |
| **Server Integration** | Django/Flask/FastAPI integration |

### Runtime Options

| Mode | Runtime | Use Case | Limitations |
|------|---------|----------|-------------|
| **Native** | CPython | Background jobs, server-side | Server-only |
| **Pyodide** | WASM (browser) | Edge functions | Large bundle, limited C extensions |

## Installation

```bash
# Client SDK
pip install icing-client

# Server-side SDK with full features
pip install icing-server[ml]  # Includes pandas, numpy, scikit-learn

# Development tools
pip install icing-client[dev]
```

## Client SDK

### Initialization

```python
from icing import Client

# Basic client
client = Client("https://api.example.com")

# With authentication
client = Client(
    "https://api.example.com",
    token="your-jwt-token"
)

# With auto-refreshing token
async def get_token():
    # Fetch fresh token
    return await refresh_auth_token()

client = Client(
    "https://api.example.com",
    token_provider=get_token
)

# With custom options
client = Client(
    "https://api.example.com",
    token="your-token",
    timeout=30.0,
    retries=3,
    verify_ssl=True
)
```

### Queries

```python
import asyncio
from icing import Client

async def fetch_data():
    client = Client("https://api.example.com")
    
    # Simple query
    todos = await client.query("todos:list", {"limit": 10})
    
    for todo in todos:
        print(f"{todo['id']}: {todo['title']}")
    
    # Query with arguments
    user = await client.query("users:get", {"id": "user_123"})
    
    # Aggregations
    stats = await client.query("todos:stats", {
        "groupBy": "status"
    })
    
    await client.close()

asyncio.run(fetch_data())
```

### Mutations

```python
# Create
new_todo = await client.mutation("todos:create", {
    "title": "Learn Python SDK",
    "completed": False
})
print(f"Created: {new_todo['id']}")

# Update
await client.mutation("todos:update", {
    "id": new_todo['id'],
    "completed": True
})

# Delete
await client.mutation("todos:delete", {
    "id": new_todo['id']
})
```

### Actions

```python
# Action with side effects
result = await client.action("reports:generate", {
    "format": "pdf",
    "dateRange": {"start": "2024-01-01", "end": "2024-12-31"}
})

# Download result
if result['status'] == 'ready':
    download_url = result['downloadUrl']
```

### Pagination

```python
from icing import Page

# Paginated query
page: Page = await client.query("todos:list", {
    "limit": 50
})

while page:
    for todo in page.items:
        process(todo)
    
    # Get next page
    if page.has_next:
        page = await page.next()
    else:
        page = None

# Or use async iterator
async for todo in client.iterate("todos:list", {"limit": 50}):
    process(todo)
```

### Subscriptions (Async)

```python
# Real-time subscriptions
async for update in client.subscribe("todos:list", {"completed": False}):
    print(f"Update type: {update.type}")  # 'add', 'update', 'remove'
    print(f"Data: {update.data}")
```

### Context Manager

```python
async with Client("https://api.example.com") as client:
    todos = await client.query("todos:list", {})
    # Client automatically closed
```

## Server-Side Development

### Background Jobs

```python
from icing import job, Context
import pandas as pd
from sklearn import preprocessing

@job()
async def process_user_data(ctx: Context, args: dict):
    """
    Process raw user data with pandas and scikit-learn.
    Runs as a background job.
    """
    # Query raw data
    raw_data = await ctx.db.query("raw_data").filter({
        "batch_id": args["batch_id"]
    }).collect()
    
    # Convert to DataFrame
    df = pd.DataFrame(raw_data)
    
    # Process with pandas
    df['processed_at'] = pd.Timestamp.now()
    df['value_normalized'] = preprocessing.normalize(
        df[['value']].values
    )
    
    # Aggregate
    summary = df.groupby('category').agg({
        'value': ['mean', 'std', 'count']
    })
    
    # Store results
    await ctx.db.table("processed_data").insert({
        "batch_id": args["batch_id"],
        "summary": summary.to_dict(),
        "record_count": len(df),
        "processed_at": pd.Timestamp.now().isoformat()
    })
    
    # Schedule follow-up job
    await ctx.scheduler.run_after(
        delay=3600,  # 1 hour
        function="jobs:notify_completion",
        args={"batch_id": args["batch_id"]}
    )
    
    return {
        "records_processed": len(df),
        "categories": summary.index.tolist()
    }
```

### ML Inference Job

```python
from icing import job, Context
import numpy as np
from transformers import pipeline

# Load model once at module level for reuse
_classifier = None

def get_classifier():
    global _classifier
    if _classifier is None:
        _classifier = pipeline(
            "sentiment-analysis",
            model="distilbert-base-uncased-finetuned-sst-2-english"
        )
    return _classifier

@job(
    memory="2Gi",  # Request 2GB RAM
    timeout=300,    # 5 minute timeout
    retries=2
)
async def analyze_sentiment(ctx: Context, args: dict):
    """
    Analyze sentiment of user reviews using Hugging Face transformers.
    """
    reviews = await ctx.db.query("reviews").filter({
        "analyzed": False
    }).limit(100).collect()
    
    classifier = get_classifier()
    
    for review in reviews:
        result = classifier(review["text"])[0]
        
        await ctx.db.table("reviews").update(review["id"], {
            "sentiment": result["label"],
            "confidence": result["score"],
            "analyzed": True,
            "analyzed_at": ctx.time.now()
        })
    
    return {"analyzed": len(reviews)}
```

### HTTP Actions

```python
from icing import http_action, HttpRequest, HttpResponse
import json

@http_action(
    path="/webhooks/stripe",
    method="POST",
    auth="public"  # Or "user", "admin"
)
async def stripe_webhook(request: HttpRequest) -> HttpResponse:
    """
    Handle Stripe webhook events.
    """
    # Verify webhook signature
    signature = request.headers.get("Stripe-Signature")
    payload = request.body
    
    if not verify_stripe_signature(payload, signature):
        return HttpResponse(status=401, body="Invalid signature")
    
    event = json.loads(payload)
    
    # Handle event
    if event["type"] == "invoice.paid":
        await handle_invoice_paid(event["data"]["object"])
    elif event["type"] == "customer.subscription.deleted":
        await handle_subscription_cancelled(event["data"]["object"])
    
    return HttpResponse(status=200, body="OK")

@http_action(
    path="/api/export",
    method="GET",
    auth="user"
)
async def export_data(request: HttpRequest) -> HttpResponse:
    """
    Export data as CSV.
    """
    format = request.query_params.get("format", "csv")
    
    # Query data (respecting user permissions)
    data = await request.ctx.db.query("user_data").filter({
        "user_id": request.ctx.auth.user_id
    }).collect()
    
    if format == "csv":
        import csv
        import io
        
        output = io.StringIO()
        writer = csv.DictWriter(output, fieldnames=data[0].keys())
        writer.writeheader()
        writer.writerows(data)
        
        return HttpResponse(
            status=200,
            body=output.getvalue(),
            headers={
                "Content-Type": "text/csv",
                "Content-Disposition": "attachment; filename=export.csv"
            }
        )
    
    return HttpResponse(status=400, body="Unsupported format")
```

### Database Access

```python
from icing import job, Context

@job()
async def database_operations_example(ctx: Context, args: dict):
    """
    Examples of database operations from Python.
    """
    # Get single record
    user = await ctx.db.get("users", args["user_id"])
    
    # Query with filters
    todos = await ctx.db.query("todos")\
        .filter({"user_id": args["user_id"]})\
        .order_by("created_at", "desc")\
        .limit(10)\
        .collect()
    
    # Insert
    new_todo = await ctx.db.table("todos").insert({
        "title": "New task",
        "user_id": args["user_id"],
        "completed": False
    })
    
    # Update
    await ctx.db.table("todos").update(new_todo["id"], {
        "completed": True
    })
    
    # Partial update (patch)
    await ctx.db.table("todos").patch(new_todo["id"], {
        "priority": "high"
    })
    
    # Delete
    await ctx.db.table("todos").delete(new_todo["id"])
    
    # Aggregate
    stats = await ctx.db.query("todos")\
        .filter({"user_id": args["user_id"]})\
        .aggregate({
            "count": {"$count": "*"},
            "completed": {"$sum": {"$cond": ["$completed", 1, 0]}}
        })
```

### Calling Other Functions

```python
from icing import action, Context

@action()
async def complex_workflow(ctx: Context, args: dict):
    """
    Actions can call queries and mutations.
    """
    # Run query
    user = await ctx.run_query("users:get", {"id": args["user_id"]})
    
    # Call external API
    response = await ctx.http.get(
        f"https://api.github.com/users/{user['github_username']}"
    )
    github_data = response.json()
    
    # Run mutation
    await ctx.run_mutation("users:update", {
        "id": args["user_id"],
        "github_followers": github_data["followers"]
    })
    
    # Schedule follow-up
    await ctx.scheduler.run_after(
        delay=86400,  # 24 hours
        function="actions:sync_github",
        args={"user_id": args["user_id"]}
    )
    
    return {"synced": True}
```

## Integration with Web Frameworks

### FastAPI

```python
from fastapi import FastAPI, Depends
from icing import Client

app = FastAPI()

async def get_icing_client():
    async with Client("https://api.example.com") as client:
        yield client

@app.get("/api/todos")
async def list_todos(client: Client = Depends(get_icing_client)):
    todos = await client.query("todos:list", {"limit": 50})
    return {"todos": todos}

@app.post("/api/todos")
async def create_todo(
    title: str,
    client: Client = Depends(get_icing_client)
):
    todo = await client.mutation("todos:create", {"title": title})
    return {"todo": todo}
```

### Django

```python
# views.py
from django.http import JsonResponse
from icing import Client

async def todo_list(request):
    async with Client("https://api.example.com") as client:
        todos = await client.query("todos:list", {
            "user_id": request.user.id
        })
        return JsonResponse({"todos": todos})
```

### Flask

```python
from flask import Flask, jsonify
from icing import Client

app = Flask(__name__)

@app.route('/api/todos')
async def list_todos():
    async with Client("https://api.example.com") as client:
        todos = await client.query("todos:list", {})
        return jsonify({"todos": todos})
```

## Data Science Integration

### Pandas Export

```python
import pandas as pd
from icing import Client

async def export_to_dataframe():
    client = Client("https://api.example.com")
    
    # Fetch data
    data = await client.query("sales:report", {
        "start_date": "2024-01-01",
        "end_date": "2024-12-31"
    })
    
    # Convert to DataFrame
    df = pd.DataFrame(data)
    
    # Analyze
    summary = df.groupby('product').agg({
        'revenue': 'sum',
        'quantity': 'sum'
    }).sort_values('revenue', ascending=False)
    
    print(summary)
    
    # Upload results back
    await client.mutation("reports:save", {
        "name": "Sales Summary 2024",
        "data": summary.to_dict()
    })
```

### NumPy Integration

```python
import numpy as np
from icing import job, Context

@job()
async def numerical_analysis(ctx: Context, args: dict):
    # Fetch vectors from database
    vectors = await ctx.db.query("embeddings").collect()
    
    # Convert to numpy array
    matrix = np.array([v["vector"] for v in vectors])
    
    # Perform operations
    mean_vector = np.mean(matrix, axis=0)
    std_vector = np.std(matrix, axis=0)
    
    # Store results
    await ctx.db.table("statistics").insert({
        "mean": mean_vector.tolist(),
        "std": std_vector.tolist(),
        "count": len(vectors)
    })
```

## Type Safety

### Pydantic Models

```python
from pydantic import BaseModel
from icing import Client
from typing import List, Optional

class Todo(BaseModel):
    id: str
    title: str
    completed: bool
    created_at: str
    priority: Optional[str] = None

class CreateTodoInput(BaseModel):
    title: str
    priority: Optional[str] = None

# Type-safe queries
async def get_todos(client: Client) -> List[Todo]:
    data = await client.query("todos:list", {})
    return [Todo(**item) for item in data]

# Type-safe mutations
async def create_todo(
    client: Client,
    input: CreateTodoInput
) -> Todo:
    data = await client.mutation("todos:create", input.dict())
    return Todo(**data)
```

## Testing

### Mock Client

```python
import pytest
from icing.testing import MockClient

@pytest.fixture
def mock_client():
    client = MockClient()
    
    # Mock query responses
    client.mock_query("todos:list", {
        "limit": 10
    }, [
        {"id": "1", "title": "Todo 1", "completed": False},
        {"id": "2", "title": "Todo 2", "completed": True}
    ])
    
    # Mock mutations
    client.mock_mutation("todos:create", lambda args: {
        "id": "new-id",
        "title": args["title"],
        "completed": False
    })
    
    return client

async def test_list_todos(mock_client):
    todos = await mock_client.query("todos:list", {"limit": 10})
    assert len(todos) == 2
    assert todos[0]["title"] == "Todo 1"

async def test_create_todo(mock_client):
    new_todo = await mock_client.mutation("todos:create", {
        "title": "New todo"
    })
    assert new_todo["id"] == "new-id"
    assert new_todo["title"] == "New todo"
```

### Integration Testing

```python
import pytest
from icing import Client

@pytest.fixture
async def client():
    async with Client("http://localhost:8080") as c:
        yield c

@pytest.mark.integration
async def test_todo_workflow(client):
    # Create
    todo = await client.mutation("todos:create", {
        "title": "Integration test"
    })
    
    # Read
    fetched = await client.query("todos:get", {"id": todo["id"]})
    assert fetched["title"] == "Integration test"
    
    # Update
    await client.mutation("todos:update", {
        "id": todo["id"],
        "completed": True
    })
    
    # Verify
    updated = await client.query("todos:get", {"id": todo["id"]})
    assert updated["completed"] is True
    
    # Delete
    await client.mutation("todos:delete", {"id": todo["id"]})
```

## Error Handling

```python
from icing import Client, IcingError, AuthenticationError, NotFoundError

async def error_handling():
    client = Client("https://api.example.com")
    
    try:
        todo = await client.query("todos:get", {"id": "invalid"})
    except NotFoundError:
        print("Todo not found")
    except AuthenticationError:
        print("Authentication failed - refresh token")
    except IcingError as e:
        print(f"Icing error: {e.code} - {e.message}")
    except Exception as e:
        print(f"Unexpected error: {e}")
```

## Configuration

### Environment Variables

```bash
# .env
ICING_API_URL=https://api.example.com
ICING_API_TOKEN=your-token
ICING_TIMEOUT=30
ICING_RETRIES=3
```

```python
from icing import Client
import os

client = Client.from_env()
# Reads from environment variables automatically
```

## Competitor Comparison

| Feature | Icing Python | Supabase Python | Firebase Python | Appwrite Python |
|---------|--------------|-----------------|-----------------|-----------------|
| Client SDK | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| Server functions | ✅ Jobs | ❌ | ✅ Cloud Functions | ✅ Functions |
| Data science libs | ✅ Integrated | ⚠️ Manual | ⚠️ Manual | ⚠️ Manual |
| ML/AI runtime | ✅ Native | ❌ | ✅ Vertex AI | ❌ |
| Type hints | ✅ Full | ✅ Full | ⚠️ Limited | ⚠️ Limited |
| Async/await | ✅ Native | ✅ Yes | ✅ Yes | ⚠️ Limited |

## Future Enhancements

- **Jupyter integration** - Magic commands for notebooks
- **Polars support** - Fast DataFrame library
- **Streaming** - Real-time data streams
- **Celery integration** - Distributed task queues
