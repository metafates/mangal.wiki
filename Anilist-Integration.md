## About

This allows you to sync the manga you read and download through Mangal with your Anilist profile. This feature is currently in beta, so there may be bugs but usually it works!


## How to enable

Before you do anything else
you must register your application on Anilist

1. Open [developer settings](https://anilist.co/settings/developer)
2. Press Create New Client button 
<img width="174" alt="Screenshot 2022-06-26 at 19 20 07" src="https://user-images.githubusercontent.com/62389790/175823787-93b3bf15-ebe5-41bd-b475-659747ce1c7d.png">

3. Put https://anilist.co/api/v2/oauth/pin under Redirect URL field. Name doesn't matter
<img width="323" alt="Screenshot 2022-06-26 at 19 21 12" src="https://user-images.githubusercontent.com/62389790/175823834-1269cbd3-6c7d-442f-b75f-2e4ea4a21c96.png">

4. Press Save and do not close this window. You will need that secret and id

5. Now synchronization with Anilist can be enabled by running `mangal integration anilist`. Follow the prompts!

6. Done! 🥳

Now whenever you will read chapter it will by synced with your Anilist profile. But only if you have history enabled (it's enabled by default)