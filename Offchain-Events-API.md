
**URL** - https://icp-off-chain-agent.fly.dev/swagger-ui/

## VideoDurationWatched


if video is scrolled and seen atleast >= 0.1 secs
if video is watched fully one (so 3 watches will send 3 events)

```
    {
      "absolute_watched": 0.1,
      "canister_id": "string",
      "creator_category": "string",
      "display_name": "string",
      "feed_type": "string",
      "hashtag_count": 1073741824,
      "is_hot_or_not": true,
      "is_logged_in": true,
      "is_nsfw": true,
      "like_count": 1073741824,
      "nsfw_probability": 0.1,
      "percentage_watched": 0.1,
      "post_id": 9007199254740991,
      "publisher_canister_id": "string",
      "publisher_user_id": "string",
      "share_count": 1073741824,
      "user_id": "string",
      "video_category": "string",
      "video_duration": 0.1,
      "video_id": "string",
      "view_count": 1073741824,
      "event": "VideoDurationWatched"
    }
```

## LikeVideo

```
    {
      "canister_id": "string",
      "creator_category": "string",
      "display_name": "string",
      "feed_type": "string",
      "hashtag_count": 1073741824,
      "is_hot_or_not": true,
      "is_logged_in": true,
      "is_nsfw": true,
      "like_count": 1073741824,
      "post_id": 9007199254740991,
      "publisher_canister_id": "string",
      "publisher_user_id": "string",
      "share_count": 1073741824,
      "user_id": "string",
      "video_category": "string",
      "video_id": "string",
      "view_count": 1073741824,
      "event": "LikeVideo"
    }
```


