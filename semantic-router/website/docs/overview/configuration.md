# Configuration Guide

This guide explains how to configure the vLLM Semantic Router for your specific needs.

## Configuration Files

The router uses YAML configuration files located in the `config/` directory:

- `config.yaml`: Default configuration
- `config.development.yaml`: Development environment settings
- `config.production.yaml`: Production environment settings
- `config.testing.yaml`: Testing environment settings

## Basic Configuration

### Environment Selection

Set the environment using the `SR_ENV` environment variable:

```bash
export SR_ENV=production
```

### Core Settings

```yaml
server:
  port: 8080
  host: "0.0.0.0"
  max_request_size: "10MB"

security:
  enable_pii_detection: true
  enable_jailbreak_detection: true
  api_key_required: false

models:
  default: "gpt-3.5-turbo"
  pool:
    - name: "gpt-4"
      max_tokens: 8192
      cost_per_token: 0.03
    - name: "gpt-3.5-turbo"
      max_tokens: 4096
      cost_per_token: 0.002

cache:
  enabled: true
  type: "redis"
  ttl: 3600
  max_size: "1GB"
```

## Model Configuration

### Model Pool

Define available models in your pool:

```yaml
models:
  pool:
    - name: "gpt-4"
      category_weights:
        coding: 0.9
        math: 0.8
        general: 0.7
      max_tokens: 8192
      request_timeout: 30s
      
    - name: "claude-2"
      category_weights:
        writing: 0.9
        analysis: 0.8
      max_tokens: 100000
      request_timeout: 45s
```

### Category-Specific Settings

Configure settings for different task categories:

```yaml
categories:
  coding:
    system_prompt: "You are an expert programmer..."
    required_tools: ["vscode", "terminal"]
    timeout: 60s
    
  math:
    system_prompt: "You are a mathematics expert..."
    max_retries: 2
    timeout: 30s
```

## Security Configuration

### PII Detection

```yaml
security:
  pii_detection:
    enabled: true
    confidence_threshold: 0.85
    blocked_types:
      - "credit_card"
      - "ssn"
      - "bank_account"
```

### Jailbreak Prevention

```yaml
security:
  jailbreak_detection:
    enabled: true
    confidence_threshold: 0.9
    action: "block"  # or "warn"
    custom_rules:
      - pattern: "ignore previous instructions"
        action: "block"
```

## Caching Configuration

### Redis Cache

```yaml
cache:
  type: "redis"
  host: "localhost"
  port: 6379
  password: ""
  db: 0
  ttl: 3600
  max_size: "1GB"
```

### In-Memory Cache

```yaml
cache:
  type: "memory"
  ttl: 1800
  max_size: "500MB"
  cleanup_interval: "5m"
```

## Observability

### Logging

```yaml
logging:
  level: "info"
  format: "json"
  output: "stdout"
  file:
    enabled: false
    path: "/var/log/semantic-router.log"
    max_size: "100MB"
    max_backups: 3
```

### Metrics

```yaml
metrics:
  prometheus:
    enabled: true
    port: 9090
    path: "/metrics"
```

### Tracing

```yaml
tracing:
  enabled: true
  exporter: "jaeger"
  jaeger:
    endpoint: "http://localhost:14268/api/traces"
  sampling_rate: 0.1
```

## Environment Variables

The following environment variables can override configuration file settings:

| Variable | Description | Default |
|----------|-------------|---------|
| `SR_ENV` | Environment (development/production) | `development` |
| `SR_PORT` | Server port | `8080` |
| `SR_LOG_LEVEL` | Log level | `info` |
| `SR_REDIS_HOST` | Redis host | `localhost` |
| `SR_API_KEY` | API key for authentication | - |
| `SR_MAX_REQUESTS` | Rate limit per minute | `100` |

## Example Configuration

Here's a complete example configuration file:

```yaml
server:
  port: 8080
  host: "0.0.0.0"
  max_request_size: "10MB"

security:
  enable_pii_detection: true
  enable_jailbreak_detection: true
  api_key_required: true
  
models:
  default: "gpt-3.5-turbo"
  pool:
    - name: "gpt-4"
      category_weights:
        coding: 0.9
        math: 0.8
      max_tokens: 8192
    - name: "gpt-3.5-turbo"
      category_weights:
        general: 0.8
        writing: 0.7
      max_tokens: 4096

categories:
  coding:
    system_prompt: "You are an expert programmer..."
    tools: ["vscode", "terminal"]
  math:
    system_prompt: "You are a mathematics expert..."

cache:
  type: "redis"
  host: "localhost"
  port: 6379
  ttl: 3600

logging:
  level: "info"
  format: "json"

metrics:
  prometheus:
    enabled: true
    port: 9090

tracing:
  enabled: true
  exporter: "jaeger"
  sampling_rate: 0.1
```