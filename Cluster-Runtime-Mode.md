To operate a [processing node]() in cluster mode, the configuration must modified accordingly:

(local/standalone)
```yaml
resourceManager:
  mode: LOCAL
```

(remote resource manager)
```yaml
resourceManager:
  mode: REMOTE
  protocol: "http"
  host: "localhost"
  port: 9090    
```

Running
