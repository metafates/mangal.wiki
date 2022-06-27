## About

This allows you to sync the manga you read and download through Mangal with your Anilist profile. This feature is currently in beta, so there may be bugs and crashes, but in general it works

## How to enable

Synchronization with Anilist can be enabled in the config settings

If you don't have a config file yet run `mangal config init` to create a default one. Then run `mangal config edit` and scroll down to the anilist section. By default, it will look like that

```toml
[anilist]
enabled = false
id = ""
secret = ""
mark_downloaded = false
```

Before you do anything else
you must register your application on Anilist

1. Open [developer settings](https://anilist.co/settings/developer)
2. Press `Create New Client` button 
<img width="174" alt="Screenshot 2022-06-26 at 19 20 07" src="https://user-images.githubusercontent.com/62389790/175823787-93b3bf15-ebe5-41bd-b475-659747ce1c7d.png">

3. Put `https://anilist.co/api/v2/oauth/pin` under `Redirect URL` field. Name doesn't matter
<img width="323" alt="Screenshot 2022-06-26 at 19 21 12" src="https://user-images.githubusercontent.com/62389790/175823834-1269cbd3-6c7d-442f-b75f-2e4ea4a21c96.png">

4. Press `Save`
5. Copy `ID` and `Secret` you got and paste it in the config

```toml
[anilist]
enabled = true
id = "your id here"
secret = "your secret here"
mark_downloaded = false
```

Awesome! Last step left.

6. When you run `mangal` it will prompt you for token. Press enter and copy & paste your token
<img width="500" alt="Screenshot 2022-06-26 at 19 28 04" src="https://user-images.githubusercontent.com/62389790/175824182-b0c885a2-d2ae-42b2-bec6-301b2bad1721.png">

<img width="500" alt="Screenshot 2022-06-26 at 19 27 40" src="https://user-images.githubusercontent.com/62389790/175824242-552d10c2-1fad-4013-8617-c7d24b66477d.png">

 7. Done! 🥳

Now whenever you will read chapter it will by synced with your Anilist profile. You can also enable `mark_downloaded = true` to mark downloaded chapters as read too

## Quick Demo

https://user-images.githubusercontent.com/62389790/175824658-2e52dc9d-e84c-42da-a09d-f39e5dbe0479.mov



