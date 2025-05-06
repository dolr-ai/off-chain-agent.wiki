
# Analytics Event Documentation

This document outlines the analytics events tracked by the application.

## video_viewed

Triggered when a video has been watched for at least 3 seconds. This event is sent only once per video view session reaching the 3-second mark.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "feed_type": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_loggedIn": true,
  "is_NSFW": true,
  "like_count": 1073741824,
  "nsfw_probability": 0.1,
  "post_id": 9007199254740991,
  "publisher_canister_id": "string",
  "publisher_user_id": "string",
  "share_count": 0,
  "user_id": "string",
  "video_category": "string",
  "video_id": "string",
  "view_count": 1073741824,
  "event": "video_viewed"
}
```

## video_duration_watched

Triggered in two scenarios:
1. When a video is paused after being watched for at least 0.1 seconds.
2. When a video reaches 95% completion during playback (sent once per full watch).

```json
{
  "absolute_watched": 0.1,
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "feed_type": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_loggedIn": true,
  "is_NSFW": true,
  "like_count": 1073741824,
  "nsfw_probability": 0.1,
  "percentage_watched": 95.0,
  "post_id": 9007199254740991,
  "publisher_canister_id": "string",
  "publisher_user_id": "string",
  "share_count": 0,
  "user_id": "string",
  "video_category": "string",
  "video_duration": 10.0,
  "video_id": "string",
  "view_count": 1073741824,
  "event": "video_duration_watched"
}
```

## like_video

Triggered when a user likes a video.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "feed_type": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_loggedIn": true,
  "is_NSFW": true,
  "like_count": 1073741824,
  "nsfw_probability": 0.1,
  "post_id": 9007199254740991,
  "publisher_canister_id": "string",
  "publisher_user_id": "string",
  "share_count": 0,
  "user_id": "string",
  "video_category": "string",
  "video_id": "string",
  "view_count": 1073741824,
  "event": "like_video"
}
```

## share_video

Triggered when a user shares a video.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "feed_type": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_loggedIn": true,
  "is_NSFW": true,
  "like_count": 1073741824,
  "nsfw_probability": 0.1,
  "publisher_user_id": "string",
  "share_count": 0,
  "user_id": "string",
  "video_category": "string",
  "video_id": "string",
  "view_count": 1073741824,
  "event": "share_video"
}
```

## video_upload_initiated

Triggered when the video upload process is started by the user (e.g., navigating to the upload page or clicking an initial upload button).

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "user_id": "string",
  "event": "video_upload_initiated"
}
```

## video_upload_upload_button_clicked

Triggered when the user clicks the final "Upload" button after filling in video details (hashtags, NSFW flag, etc.).

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_NSFW": true,
  "user_id": "string",
  "event": "video_upload_upload_button_clicked"
}
```

## video_upload_video_selected

Triggered when the user selects a video file from their device for upload.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "user_id": "string",
  "event": "video_upload_video_selected"
}
```

## video_upload_unsuccessful

Triggered when a video upload attempt fails.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "fail_reason": "string",
  "hashtag_count": 1073741824,
  "is_hotorNot": true,
  "is_NSFW": true,
  "user_id": "string",
  "event": "video_upload_unsuccessful"
}
```

## video_upload_successful

Triggered when a video upload completes successfully.

```json
{
  "canister_id": "string",
  "creator_category": "string",
  "display_name": "string",
  "hashtag_count": 1073741824,
  "is_filter_used": false,
  "is_hotorNot": true,
  "is_NSFW": true,
  "post_id": 9007199254740991,
  "publisher_user_id": "string",
  "user_id": "string",
  "video_id": "string",
  "event": "video_upload_successful"
}
```

## refer

Triggered when a user visits the referral page/section.

```json
{
  "canister_id": "string",
  "display_name": "string",
  "is_loggedIn": true,
  "refer_location": "string",
  "user_id": "string",
  "event": "refer"
}
```

## refer_share_link

Triggered when a user clicks the button to copy/share their referral link.

```json
{
  "canister_id": "string",
  "display_name": "string",
  "is_loggedIn": true,
  "refer_location": "string",
  "user_id": "string",
  "event": "refer_share_link"
}
```

## login_successful

Triggered immediately after a user successfully logs in.

```json
{
  "canister_id": "string",
  "is_new_user": false,
  "login_method": "google",
  "user_id": "string",
  "event": "login_successful"
}
```

## login_method_selected

Triggered when a user selects a specific method to log in (e.g., clicks the "Login with Google" button).

```json
{
  "attempt_count": 1,
  "login_method": "google",
  "event": "login_method_selected"
}
```

## login_join_overlay_viewed

Triggered when the login/join overlay (popup or modal) becomes visible to the user.

```json
{
  "previous_event": "string",
  "user_id_viewer": "string",
  "event": "login_join_overlay_viewed"
}
```

## login_cta

Triggered when a user clicks a specific Call To Action (CTA) button related to logging in or joining.

```json
{
  "cta_location": "string",
  "previous_event": "string",
  "event": "login_cta"
}
```

## logout_clicked

Triggered when a user clicks the initial "Logout" button.

```json
{
  "canister_id": "string",
  "display_name": "string",
  "user_id_viewer": "string",
  "event": "logout_clicked"
}
```

## logout_confirmation

Triggered when a user confirms their intention to log out (e.g., clicks "Confirm" in a confirmation dialog).

```json
{
  "canister_id": "string",
  "display_name": "string",
  "user_id_viewer": "string",
  "event": "logout_confirmation"
}
```

## error_event

Triggered when a tracked error occurs within the application.

```json
{
  "canister_id": "string",
  "description": "string",
  "previous_event": "string",
  "user_id": "string",
  "event": "error_event"
}
```

## profile_view_video

Triggered when a user clicks on a video thumbnail specifically within a user's profile page.

```json
{
  "canister_id": "string",
  "display_name": "string",
  "is_loggedIn": true,
  "profile_feed": "main",
  "publisher_user_id": "string",
  "user_id": "string",
  "video_id": "string",
  "event": "profile_view_video"
}
```

## token_creation_started

Triggered when the process of creating a new SNS token is initiated.

```json
{
  "canister_id": "string",
  "name": "string",
  "token_name": "string",
  "token_symbol": "string",
  "user_id": "string",
  "event": "token_creation_started"
}
```

## token_creation_completed

Triggered when a new SNS token has been successfully created. (Note: This event is sent server-side).

```json
{
  "canister_id": "string",
  "csam_detected": false,
  "description": "string",
  "is_nsfw": false,
  "link": "string",
  "logo": "string",
  "name": "string",
  "nsfw_ec": false,
  "nsfw_gore": false,
  "token_name": "string",
  "token_symbol": "string",
  "user_id": "string",
  "event": "token_creation_completed"
}
```

## token_creation_failed

Triggered when the process of creating a new SNS token fails. (Note: This event is sent server-side).

```json
{
  "canister_id": "string",
  "description": "string",
  "error": "string",
  "name": "string",
  "token_name": "string",
  "token_symbol": "string",
  "user_id": "string",
  "event": "token_creation_failed"
}
```

## tokens_claimed_from_neuron

Triggered when a user successfully claims liquid tokens from a neuron.

```json
{
  "amount": 1073741824,
  "canister_id": "string",
  "user_id": "string",
  "event": "tokens_claimed_from_neuron"
}
```

## tokens_transferred

Triggered when a user successfully transfers tokens to another principal.

```json
{
  "amount": "string",
  "canister_id": "string",
  "to": "string",
  "user_id": "string",
  "event": "tokens_transferred"
}
```

## yral_page_visit

Triggered 10 seconds after a user lands on any page within the application.

```json
{
  "is_loggedIn": true,
  "pathname": "string",
  "user_id": "string",
  "event": "yral_page_visit"
}
```

## cents_added

Triggered when a user successfully adds cents (funds) to their account.

```json
{
  "amount_added": 1073741824,
  "canister_id": "string",
  "is_loggedin": true,
  "payment_source": "string",
  "user_id": "string",
  "event": "cents_added"
}
```

## cents_withdrawn

Triggered when a user successfully withdraws cents (funds) from their account.

```json
{
  "amount_withdrawn": 0.1,
  "canister_id": "string",
  "is_loggedin": true,
  "user_id": "string",
  "event": "cents_withdrawn"
}
```

## token_pumped_dumped

Triggered when a user "pumps" or "dumps" a specific token (e.g., interacts with buy/sell or upvote/downvote actions on a token's page).

```json
{
  "canister_id": "string",
  "count": 1073741824,
  "direction": "string",
  "is_loggedin": true,
  "token_name": "string",
  "token_root": "string",
  "user_id": "string",
  "event": "token_pumped_dumped"
}
```
