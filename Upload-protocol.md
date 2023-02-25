Uploading a sample is a multi-step process:

1. Getting a quote
2. Paying a lightning invoice (if present)
3. Uploading the sample

This document describes each step of the protocol.

### 1. Get a quote

Endpoint
```
GET /upload/quote
```

Query Params

| key | description | required |
| --- | ----------- | -------- |
| `pk` | nostr pubkey in hex format | yes |
| `size` | size in bytes of upload file | yes |
| `sum` | sha256 sum of upload file | yes |

Response (application/json)

| key | description |
| --- | ----------- |
| `event` | nostr event to sign |
| `invoice` | lightning invoice to pay |

```json
{
  "event": {
    "id": "",
    "pubkey": "000005f8bc46b589ace6db0c6f7cf8b1b88dc55595886976e53bbd91423e267e",
    "created_at": 1677345343,
    "kind": 10666,
    "tags": [],
    "content": "{\"stream_url\":\"http://localhost:9001/stream/3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687.m3u8\",\"download_url\":\"http://localhost:9001/3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687\"}",
    "sig": ""
  },
  "invoice": ""
}
```

Example curl

```
pk="000005f8bc46b589ace6db0c6f7cf8b1b88dc55595886976e53bbd91423e267e"
size="790532"
sum="3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687"

curl "${HOST}/upload/quote?pk=${pk}&size=${size}&sum=${sum}"
```

### 3. Upload the sample

Endpoint

```
POST /upload
```

multipart/form-data

| key | description | required |
| --- | ----------- | -------- |
| `pk` | nostr pubkey in hex format | yes |
| `size` | size in bytes of upload file | yes |
| `sum` | sha256 sum of upload file | yes |
| `event` | signed nostr event, with both `id` and `sig` fields set, encoded in base64 | yes |
| `file` | audio file | yes |

Response: `201 Created`

Example curl

```
pk="000005f8bc46b589ace6db0c6f7cf8b1b88dc55595886976e53bbd91423e267e"
size="790532"
sum="3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687"
base64SignedEvent="eyJpZCI6ImE4OTI4ZjI3ZjJkNjk2ZThmO...E5OTQ5YiJ9Cg=="
file=/path/to/audio.mp3

curl \
  -F "pk=$pk" \
  -F "size=$size" \
  -F "sum=$sum" \
  -F "event=$base64SignedEvent" \
  -F "file=@$file" \
  "${HOST}/upload"
```