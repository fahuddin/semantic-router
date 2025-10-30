# Semantic Router API Reference

## Overview

The vLLM Semantic Router provides a REST API for intelligent request routing and model selection. This document details the available endpoints and their usage.

## Base URL

```
http://localhost:8080/v1
```

## Endpoints

### Route Request

Routes an incoming request to the most suitable model based on semantic understanding.

```http
POST /route
```

#### Request Body

```json
{
  "prompt": "string",
  "metadata": {
    "user_id": "string",
    "session_id": "string"
  },
  "options": {
    "force_model": "string",
    "disable_cache": boolean,
    "skip_security_checks": boolean
  }
}
```

#### Response

```json
{
  "model": "string",
  "category": "string",
  "confidence": number,
  "tools": [string],
  "system_prompt": "string",
  "cache_hit": boolean
}
```

### Health Check

Check the health status of the router.

```http
GET /health
```

#### Response

```json
{
  "status": "healthy",
  "components": {
    "classifier": "healthy",
    "cache": "healthy",
    "security": "healthy"
  }
}
```

### Metrics

Get router metrics in Prometheus format.

```http
GET /metrics
```

## Error Handling

The API uses standard HTTP status codes and returns error details in the response body:

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": {}
  }
}
```

Common error codes:
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `429`: Too Many Requests
- `500`: Internal Server Error

## Rate Limiting

The API implements rate limiting based on:
- IP address
- User ID (if provided)
- API key (if enabled)

Default limits:
- 100 requests per minute per IP
- 1000 requests per hour per user
- Configurable via environment variables

## Security

All endpoints support:
- TLS encryption
- API key authentication (optional)
- PII detection
- Jailbreak detection
- Custom security rules per category

## Examples

### Basic Route Request

```bash
curl -X POST http://localhost:8080/v1/route \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "What is the capital of France?",
    "metadata": {
      "user_id": "user123"
    }
  }'
```

### Force Specific Model

```bash
curl -X POST http://localhost:8080/v1/route \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Explain quantum computing",
    "options": {
      "force_model": "gpt-4"
    }
  }'
```

### Disable Cache

```bash
curl -X POST http://localhost:8080/v1/route \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Generate a creative story",
    "options": {
      "disable_cache": true
    }
  }'
```