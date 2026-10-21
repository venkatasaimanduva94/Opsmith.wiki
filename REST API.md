# REST API

Create a token under *My account → API tokens*. Tokens have your role.

```bash
curl -H "Authorization: Bearer ans_xxxxxxxx" http://SERVER:8080/api/v1/network/devices
```

The full list of endpoints (hosts, runs, network devices and more) is in the app under **API reference**, with an OpenAPI document you can import into tools such as Postman.

Network endpoints:
- `GET /api/v1/network/devices`
- `POST /api/v1/network/<name>/backup`
- `GET /api/v1/network/<name>/config`
