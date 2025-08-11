

Link - https://icp-off-chain-agent.fly.dev/swagger-ui/#/VideoGen/generate_video_with_identity

- Schema with values of different moddels can be checked above. Although allowed values need to be checked using VideoModel below. 

```
{
  "delegated_identity": {},
  "request": {
    "data": {
      "aspect_ratio": "16:9",
      "duration_seconds": 1073741824,
      "generate_audio": true,
      "image": null,
      "negative_prompt": "string",
      "prompt": "string"
    },
    "provider": "Veo3",
    "token_type": "Sats",
    "user_id": "xkbqi-2qaaa-aaaah-qbpqq-cai"
  }
}
```

Rust client bindings if required for FFI - https://github.com/dolr-ai/yral-common/blob/master/videogen-common/src/client.rs

video model rust which shows model inputs - https://github.com/dolr-ai/yral-common/blob/master/videogen-common/src/video_model.rs

==========

Response

```
{
  "operation_id": "string",
  "provider": "string",
  "request_key": {
    "counter": 9007199254740991,
    "principal": "xkbqi-2qaaa-aaaah-qbpqq-cai"
  }
}
```

============

Hit rate limit canister for status - h2jgv-ayaaa-aaaas-qbh4a-cai

This needs to be polled every few secs for the status. mweb does it every 15 secs for now.

https://github.com/dolr-ai/yral-common/blob/712bb43671cab28df4171f049197ebc9a66e28b7/canisters-client/did/rate_limits.did#L92

Request
```
pub struct VideoGenRequestKey {
    pub principal: Principal,
    pub counter: u64,
}

```

Response
```
pub enum VideoGenRequestStatus {
    Pending,
    Processing,
    Complete(String), // Contains result URL
    Failed(String),   // Contains error message
}
```

======================


SATS balance endpoint - https://github.com/dolr-ai/yral-backend-cloudflare-workers/wiki/HON-worker-APIs#balance-info-v2

DOLR balance endpoint (icrc api) - check https://github.com/dolr-ai/hot-or-not-web-leptos-ssr/blob/db11e4171b24c5a9a204f4d5e1e2792791311c5a/ssr/src/page/src/upload/ai/token_balance.rs#L21













