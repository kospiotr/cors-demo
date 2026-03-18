# FastAPI Hello World

A simple FastAPI application with a "Hello, world!" endpoint and Swagger docs.

## Installation

1. Create a virtual environment (optional but recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install FastAPI and Uvicorn:

   ```bash
   pip install fastapi uvicorn
   ```

## Running the Application

You can specify allowed CORS origins with the `ALLOWED_ORIGINS` environment variable (comma-separated):

```bash
export ALLOWED_ORIGINS="http://localhost:8000"
uvicorn main:app --reload --port 8000
```

If not set, all origins (`*`) are allowed by default.

- The API will be available at: [http://127.0.0.1:8000/hello](http://127.0.0.1:8000/hello)
- Swagger docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

## Testing CORS

You can test CORS headers using `curl` by specifying an `Origin` header:

```bash
curl -H "Origin: http://localhost" -v http://127.0.0.1:8000/hello
```

Check the response headers for `Access-Control-Allow-Origin`.  
If your origin is allowed, you will see:

```
Access-Control-Allow-Origin: http://localhost
```

If `ALLOWED_ORIGINS="*"` (default), you will see:

```
Access-Control-Allow-Origin: *
```

You can also test preflight requests:

```bash
curl -X OPTIONS http://127.0.0.1:8000/hello \
  -H "Origin: http://localhost" \
  -H "Access-Control-Request-Method: GET" \
  -v
```

### Negative CORS Scenario

If you set `ALLOWED_ORIGINS="http://localhost"` and test with a different origin:

```bash
export ALLOWED_ORIGINS="http://localhost"
uvicorn main:app --reload --port 8000
curl -H "Origin: http://notallowed.com" -v http://127.0.0.1:8000/hello
```

You should **not** see the `Access-Control-Allow-Origin` header in the response, indicating the origin is not allowed.
