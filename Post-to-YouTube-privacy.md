The privacy policy of **Post to YouTube**, a plugin from Recap Studio's plugin list. Everyone who connects a channel makes a Google OAuth app of their own ([Connecting your YouTube channel](Connecting-your-YouTube-channel)) and can give this page as that app's privacy policy.

*Last changed: 2 November 2026.*

## What it is

Post to YouTube runs on your own PC, inside Recap Studio. It uses **YouTube API Services** to post your own videos to your own channel, when you ask it to.

- By using it, you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms).
- What Google does with your data is covered by the [Google Privacy Policy](https://policies.google.com/privacy).

## What it does on YouTube

Only what you ask, on the channel you connect:
- uploads a project's video and its Shorts, and sets the video's thumbnail;
- reads your channel's name, to show which channel is connected;
- with **Also allow playlists and subtitles** (the wider permission):
  - lists your playlists;
  - makes a playlist;
  - adds videos to a playlist;
  - uploads subtitles.

It doesn't change or delete anything else on your channel, and it reads nothing else from your Google account.

## What it keeps, and where

Only on your PC, in Recap Studio's data folder (`data\plugin-data\youtube-post\`):
- your OAuth client's ID and secret (`client.json`);
- the sign-in's refresh token (`token.json`);
- what it posted and when, so nothing is posted twice: YouTube's IDs for those videos (`posted.json`);
- your choices for each project.

It never sees or keeps your Google password: you sign in on Google's own page, in your browser.

## Who gets your data

Nobody but Google. The plugin talks only to:
- Google's sign-in: `accounts.google.com` and `oauth2.googleapis.com`;
- YouTube's API: `www.googleapis.com`.

There are no analytics, no servers of the plugin's author, and nothing is sent to the author.

## Taking it back

- **Settings → YouTube → Disconnect** deletes the token and asks Google to revoke it.
- Or, in your Google Account: **Security** → **Your connections to third-party apps & services** ([myaccount.google.com/connections](https://myaccount.google.com/connections)).
- To remove everything it kept, delete the `data\plugin-data\youtube-post\` folder.

## Questions

Open an issue on the plugin list: [github.com/iEatNoodlez/RecapStudio-Plugins/issues](https://github.com/iEatNoodlez/RecapStudio-Plugins/issues).
