# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with the vLLM Semantic Router.

## Table of Contents

1. [Common Issues](#common-issues)
2. [Diagnostic Tools](#diagnostic-tools)
3. [Error Messages](#error-messages)
4. [Performance Issues](#performance-issues)
5. [Security Issues](#security-issues)

## Common Issues

### Service Won't Start

1. **Check Prerequisites**
   ```bash
   # Verify Python version
   python --version  # Should be 3.8+
   
   # Verify Go version
   go version  # Should be 1.24.1+
   
   # Check Rust installation
   rustc --version
   ```

2. **Verify Configuration**
   - Check if config files exist
   - Validate YAML syntax
   - Confirm environment variables

3. **Check Port Availability**
   ```bash
   # Windows
   netstat -ano | findstr :8080
   
   # Linux/Mac
   lsof -i :8080
   ```

### Classification Issues

1. **Model Download Problems**
   - Check HuggingFace credentials
   - Verify network connectivity
   - Check disk space

2. **Low Confidence Scores**
   - Review training data
   - Check model compatibility
   - Validate input format

### Cache Problems

1. **Redis Connection**
   ```bash
   # Test Redis connection
   redis-cli ping
   
   # Check Redis logs
   redis-cli monitor
   ```

2. **Cache Miss Rate High**
   - Verify cache configuration
   - Check TTL settings
   - Monitor memory usage

## Diagnostic Tools

### Health Checks

```bash
# Check service health
curl http://localhost:8080/health

# Check individual components
curl http://localhost:8080/health/classifier
curl http://localhost:8080/health/cache
```

### Logs

1. **View Logs**
   ```bash
   # Router logs
   tail -f /var/log/semantic-router.log
   
   # Envoy logs
   tail -f /var/log/envoy.log
   ```

2. **Log Levels**
   ```bash
   # Set debug logging
   export SR_LOG_LEVEL=debug
   ```

### Metrics

1. **Prometheus Metrics**
   ```bash
   # View metrics
   curl http://localhost:9090/metrics
   ```

2. **Key Metrics to Monitor**
   - Request latency
   - Classification accuracy
   - Cache hit rate
   - Error rate

## Error Messages

### Common Error Codes

| Code | Description | Solution |
|------|-------------|----------|
| E001 | Configuration Error | Check config files |
| E002 | Model Load Failed | Verify model files |
| E003 | Cache Connection Error | Check Redis |
| E004 | Classification Failed | Check input format |

### Detailed Solutions

1. **E001: Configuration Error**
   - Validate YAML syntax
   - Check file permissions
   - Verify environment variables

2. **E002: Model Load Failed**
   ```bash
   # Redownload models
   make download-models
   
   # Check model files
   ls -l ~/.cache/huggingface/
   ```

3. **E003: Cache Connection**
   ```bash
   # Check Redis status
   systemctl status redis
   
   # Verify connection settings
   redis-cli -h $REDIS_HOST -p $REDIS_PORT ping
   ```

## Performance Issues

### Slow Response Times

1. **Check System Resources**
   ```bash
   # CPU usage
   top
   
   # Memory usage
   free -m
   
   # Disk I/O
   iostat
   ```

2. **Profile the Application**
   ```bash
   # Enable profiling
   export SR_ENABLE_PPROF=true
   
   # View profiles
   go tool pprof http://localhost:8080/debug/pprof/profile
   ```

### High Memory Usage

1. **Check Memory Limits**
   ```bash
   # View container limits
   docker stats
   
   # Check system memory
   vmstat
   ```

2. **Optimize Settings**
   - Adjust cache size
   - Review model loading
   - Check concurrent requests

## Security Issues

### PII Detection False Positives

1. **Adjust Confidence Threshold**
   ```yaml
   security:
     pii_detection:
       confidence_threshold: 0.85
   ```

2. **Review Detection Rules**
   - Check patterns
   - Update rules
   - Monitor results

### Jailbreak Detection Issues

1. **Update Rules**
   ```yaml
   security:
     jailbreak_detection:
       custom_rules:
         - pattern: "new_pattern"
           action: "block"
   ```

2. **Monitor Attempts**
   - Review logs
   - Update patterns
   - Adjust thresholds

## Getting Help

1. **Community Support**
   - Join Slack channel
   - Check GitHub issues
   - Review documentation

2. **Commercial Support**
   - Contact support team
   - Open support ticket
   - Schedule consultation