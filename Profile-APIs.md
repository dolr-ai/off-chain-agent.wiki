Canister APIs : https://github.com/dolr-ai/hot-or-not-backend-canister/blob/main/src/canister/user_info_service/can.did

```
  unfollow_user : (principal) -> (Result);
  get_followers : (principal, opt principal, nat64, opt bool) -> (
      Result_1,
    ) query;
  get_following : (principal, opt principal, nat64, opt bool) -> (
      Result_2,
    ) query;
  get_profile_details_v4 : (principal) -> (Result_3) query;
  update_profile_details : (ProfileUpdateDetails) -> (Result);
```


follow user (with notification to followee) : https://pr-293-dolr-ai-off-chain-agent.fly.dev/swagger-ui/#/user/handle_follow_user


update profile image - https://pr-293-dolr-ai-off-chain-agent.fly.dev/swagger-ui/#/user/handle_upload_profile_image
image_data is base64 string . needs to be cropped so that center of image if ni circle center. check https://github.com/dolr-ai/hot-or-not-web-leptos-ssr/blob/cbcdedacebdc0b496a0ca5c0a07fe6d272c36868/ssr/src/page/src/profile/edit/mod.rs#L571 for reference. 



try out : https://pr-1121-dolr-ai-hot-or-not-web-leptos-ssr.fly.dev/
