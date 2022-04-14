# REST API

## List known nodes

```
GET /:role
```

```typescript
type Role = "provider" | "requestor"
```

```
$ curl http://reputation.dev.golem.network/provider

["0x03713ff71def97bce801ee8916adbd6fbd277e8b","0x0b82b38b2533684022df721c45a21b80bb6a0565",...]
```

### Report status

```
POST /:role/:node_id/:agreement_id/:peer_id
```
```json
{
   "requested": 100,
   "accepted": 0,
   "confirmed": 0,
   "ts": "2022-04-14T07:34:56.145Z"
}
```

# New API

## Report Agreement

```
POST /:role/:node_id/agreement/:agreement_id
```

```rust
struct Agreement {
   peer_id: String,
   created_ts : DateTime<Utc>,
   valid_to : Optional<DateTime<Utc>>,
   runtime : Optional<String>,
   payment_platform: String,
   subnet: Optional<String>
   image_url : Optional<String>
}
```

## Report Status

```
POST /:role/:node_id/agreement/:agreement_id/status
```
```json
{
   "requested": 100,
   "accepted": 0,
   "confirmed": 0,
   "ts": "2022-04-14T07:34:56.145Z",
   "status": "closed"
}
```




   


