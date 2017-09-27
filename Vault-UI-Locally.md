To use the [vault-ui](https://github.com/djenriquez/vault-ui) locally.

```sg
bosh -e prod -d vault ssh --opts="-L 0.0.0.0:8200:10.3.0.2:8200"
docker run -d -p 8000:8000 -e NODE_TLS_REJECT_UNAUTHORIZED=0 --name vault-ui djenriquez/vault-ui
```

Goto http://localhost:8000!