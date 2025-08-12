
Provider Prod List - https://pr-261-dolr-ai-off-chain-agent.fly.dev/swagger-ui/#/VideoGen%20V2/get_providers

Provider Internal List - https://pr-261-dolr-ai-off-chain-agent.fly.dev/swagger-ui/#/VideoGen%20V2/get_providers_all


Generation Link - https://pr-261-dolr-ai-off-chain-agent.fly.dev/swagger-ui/#/VideoGen%20V2/generate_video_with_identity_v2

- Schema with values of different moddels can be checked above. Although allowed values need to be checked using VideoModel below. 

```
{
  "delegated_identity": {},
  "request": {
    "aspect_ratio": null,
    "duration_seconds": 5,
    "extra_params": {
      "additionalProp1": "string",
      "additionalProp2": "string",
      "additionalProp3": "string"
    },
    "generate_audio": true,
    "image": null,
    "model_id": "veo3",
    "negative_prompt": "blurry, low quality",
    "prompt": "A cat playing piano in a jazz club",
    "resolution": null,
    "seed": 42,
    "token_type": "Sats",
    "user_id": "xkbqi-2qaaa-aaaah-qbpqq-cai"
  }
}
```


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



======================

Balance endpoints : 

SATS balance endpoint - https://github.com/dolr-ai/yral-backend-cloudflare-workers/wiki/HON-worker-APIs#balance-info-v2

DOLR balance endpoint (icrc api) - check https://github.com/dolr-ai/hot-or-not-web-leptos-ssr/blob/db11e4171b24c5a9a204f4d5e1e2792791311c5a/ssr/src/page/src/upload/ai/token_balance.rs#L21


============

# Canister

## Polling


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

## Credits available


Credits available or not: `get_rate_limit_status`



https://github.com/dolr-ai/yral-common/blob/712bb43671cab28df4171f049197ebc9a66e28b7/canisters-client/did/rate_limits.did#L80

Request:
```
get_rate_limit_status(
    principal: Principal,
    property: String,
    is_registered: bool,
```

Response:
```
pub struct RateLimitStatus {
    pub principal: Principal,
    pub request_count: u64,
    pub window_start: u64,
    pub is_limited: bool,
}
```





