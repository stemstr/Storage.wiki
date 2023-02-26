Uploading a sample is a multi-step process:

1. Getting a quote
2. Paying a lightning invoice (if present)
3. Uploading the sample

This document describes each step of the protocol.

### 1. Get a quote

Endpoint
```
POST /upload/quote
```

Request body (application/json)

| key | description | required |
| --- | ----------- | -------- |
| `pk` | nostr pubkey in hex format | yes |
| `size` | size in bytes of upload file | yes |
| `sum` | sha256 sum of upload file | yes |
| `desc` | user defined description | no |
| `tags` | user defined array of tags | no |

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
    "created_at": 1677376043,
    "kind": 1,
    "tags": [
      ["t","hiphop"],
      ["t","funky"],
      ["stream_url","http://localhost:9001/stream/3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687.m3u8"],
      ["download_url","http://localhost:9001/download/3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687"]
    ],
    "content": "and anotha one",
    "sig": ""
  },
  "invoice": ""
}
```

- If an invoice is present the client must pay
- The client must then sign the event, set the `id` and `sig` fields, and finally base64 encoding the event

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
| `fileName` | audio filename | yes |
| `file` | audio file | yes |

Response: `201 Created`

Example curl

```
pk="000005f8bc46b589ace6db0c6f7cf8b1b88dc55595886976e53bbd91423e267e"
size="790532"
sum="3c0c16658daf658505038897d813caf223d88de541736e30524d877c57a6e687"
base64SignedEvent="eyJpZCI6ImE4OTI4ZjI3ZjJkNjk2ZThmO...E5OTQ5YiJ9Cg=="
file=audio.mp3

curl \
  -F "pk=$pk" \
  -F "size=$size" \
  -F "sum=$sum" \
  -F "event=$base64SignedEvent" \
  -F "fileName=$file" \
  -F "file=@$file" \
  "${HOST}/upload"
```