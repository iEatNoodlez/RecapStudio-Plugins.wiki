**Post to YouTube** (a plugin from Recap Studio's plugin list) posts a project's video and its Shorts to your YouTube channel. Google only lets a program upload to a channel through an *OAuth client* of its own, so you make one, once. It's free and takes about 15 minutes.

**You need:**
- a Google account with a YouTube channel
- Recap Studio with **Post to YouTube** installed (Settings → Plugins)

> Google's console changes now and then. If a button has moved, look for the name in **bold**; the steps stay the same.

## 1. Make a Google Cloud project

1. Open [console.cloud.google.com](https://console.cloud.google.com) and sign in with the Google account that has your channel. The first time, Google asks you to accept its terms.
2. Open the project picker at the top and choose **New project**, or press **Create project** on [Manage resources](https://console.cloud.google.com/cloud-resource-manager). Name it (for example *Recap Studio*; only you see it) and **Create**.
3. Make sure the new project is the one selected at the top.

![Manage resources, with Create project at the top](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/01-create-project.png)

## 2. Turn on the YouTube Data API v3

1. Menu (☰, top left) → **APIs & Services** → **Library**.

   ![The menu, with APIs & Services open](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/02-apis-and-services.png)

2. Search for **YouTube Data API v3** and open it.

   ![The API Library's search, with YouTube Data API v3 as the result](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/03-search-the-api.png)

3. Press **Enable**.

   ![YouTube Data API v3's page, with its Enable button](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/04-enable.png)

## 3. Set up its sign-in

1. Menu → **APIs & Services** → **OAuth consent screen**. It opens **Google Auth Platform**: press **Get started**. (Some consoles also list Google Auth Platform in the menu itself.)

   ![Google Auth Platform's overview, not configured yet, with Get started](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/05-get-started.png)

2. **App information:** an app name and your email as the support email. The name is what Google's sign-in page shows you later, for example *Recap Studio (mine)*.
3. **Audience:** choose **External**.
   - **Why not Internal?** Internal is only for accounts in an organization (a company's or school's Google Workspace). A personal Google account has none, so Google doesn't offer it.
   - **External doesn't make it public.** Only someone with your client file (step 5) can use the app, and that file stays on your PC.
   - **If your channel's account is in a Workspace organization,** Internal works too, and step 4 isn't needed.

   ![Audience: Internal and External, with External chosen](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/06-audience-external.png)
4. **Contact information:** your email.
5. Agree to Google's user data policy and press **Create**.

## 4. Publish it

Google only publishes an app whose **Branding** page has a home page, a privacy policy and the domain they're on. Until then, **Publish app** is greyed out: *"To publish your app, you must complete your configuration on the Branding page."*

![Audience in Testing, with Publish app greyed out](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/07-publish-needs-branding.png)

1. Google Auth Platform → **Branding**. Under **App domain**:
   - **Application home page:** `https://github.com/iEatNoodlez/RecapStudio-Plugins`
   - **Application privacy policy link:** `https://github.com/iEatNoodlez/RecapStudio-Plugins/wiki/Post-to-YouTube-privacy` (the plugin's [privacy policy](Post-to-YouTube-privacy), true for everyone who uses it)
   - **Application terms of service link:** leave it empty.
2. **Authorized domains** → **Add domain** → `github.com`.
3. Leave **App logo** empty: a logo means Google has to verify the app first.
4. Press **Save**. Google says *Branding changes saved!*

   ![The Branding page filled in: the app's name, the home page and privacy policy links, and github.com as the authorized domain](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/08-branding.png)

5. **Audience** → **Publish app** → **Confirm**. Its status becomes **In production**.

   ![Audience, with the publishing status In production](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/09-in-production.png)

**Why:** an app left in **Testing** is signed out by Google every 7 days, and posting stops until you connect again.

You don't need Google to verify the app for your own use. When you sign in (step 7), Google warns that the app isn't verified; it's your own, so you go on.

## 5. Make the OAuth client

1. Google Auth Platform → **Clients** → **Create client**.

   ![Clients, with no OAuth clients yet and Create client at the top](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/10-clients.png)

2. **Application type:** **Desktop app**. Give it any name, leave **Use this client for an AI-powered agent** unticked, then **Create**.

   ![Create OAuth client ID: Desktop app, named Recap Studio](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/11-create-client.png)

3. Press **Download JSON**.

The full client secret is only shown now. If you miss it, add a new secret to the client, or make a new client.

The file is your app's key, not your Google password, but keep it to yourself.

## 6. Add it to Recap Studio

1. Open **Settings → YouTube** and press **Add the client's JSON file…**. Pick the file you downloaded.
   - Or paste the **Client ID** and **Client secret** and press **Save**.
2. Settings then shows *OAuth client: 1234…*.

**Playlists and subtitles?** Tick **Also allow playlists and subtitles** before you connect. Recap Studio then asks Google for permission to manage your videos, playlists and captions.

## 7. Connect your channel

1. Press **Connect your channel**. Your browser opens on Google's sign-in page.
2. Choose the Google account your channel is on. A channel on a Brand Account: choose the Brand Account, not your own account.
3. When Google says **"Google hasn't verified this app"**, press **Advanced**, then **Go to *your app's name* (unsafe)**. It's the app you made in step 3.

   ![Google hasn't verified this app, with Advanced open and Go to Recap Studio (unsafe) at the bottom](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/12-not-verified.png)

4. Tick every permission it asks for, then **Continue**:
   - **Manage your YouTube videos** (uploading);
   - **View your YouTube account** (which channel it is);
   - with playlists and subtitles, one more: editing your videos, playlists and captions.

   ![Recap Studio wants access to your Google Account, with both permissions ticked](https://raw.githubusercontent.com/wiki/iEatNoodlez/RecapStudio-Plugins/images/youtube/13-permissions.png)

5. The page says *Connected to …: you can close this tab*, and Settings shows *Connected: your channel*.

Recap Studio never sees your password. Google sends the answer to a one-time address on your own PC (`127.0.0.1`).

## 8. Making videos public: YouTube's audit

**Until your Google project passes YouTube's API compliance audit, YouTube keeps every video uploaded through it private ("locked as private"), whatever privacy you choose.** That applies to every project made since July 2020 ([Google's documentation](https://developers.google.com/youtube/v3/docs/videos/insert)).

To lift it, apply once with the **YouTube API Services – Audit and Quota Extension Form**: [support.google.com/youtube/contact/yt_api_form](https://support.google.com/youtube/contact/yt_api_form).
- **What it asks:** about you, your API client, and how it uses YouTube's API. Answer for what this is: Recap Studio, used to post your own recaps to your own channel.
- **More quota:** the same form is where you ask for more daily uploads.
- **Who decides:** Google reviews it, and it can take a while.

Until then, posting still works for private videos.

## Limits to know

- **Daily quota:** a Google project gets 10,000 units a day.
  - An upload takes most of that: about **6 uploads a day**.
  - Subtitles take 400 units, and adding to a playlist 50.
  - When it runs out, Post to YouTube stops with a note and carries on by itself after the reset (midnight Pacific time), while Recap Studio is open. A recap with many Shorts can take a few days.
- **Custom thumbnails** only work for a verified channel ([youtube.com/verify](https://www.youtube.com/verify), with a phone number). Otherwise the video is posted without one and the job says so.
- **Shorts** are posted only for portrait projects. A landscape video's Shorts would be ordinary videos to YouTube.
- **Age restriction** can't be set through YouTube's API. For a YouTube-safe project: post it as Private, set the age restriction in YouTube Studio, then publish.

## When something goes wrong

| What you see | What to do |
|---|---|
| **Error 400: redirect_uri_mismatch** | The client isn't a **Desktop app** client. Make one (step 5) and add it again. |
| **Error 403: access_denied**, or *"has not completed the Google verification process"* | The app is still in Testing and your account isn't a test user. Publish it (step 4), then connect again. |
| *Connect the channel again* after about a week | It was in Testing when you connected. Publish it (step 4), then connect again. |
| *YouTube said: Unauthorized*, or *That Google account has no YouTube channel* | The account you picked has no channel. Connect again and pick the account the channel is on (a Brand Account, if that's where it is), or make the channel on youtube.com first. (Post to YouTube 1.0.0 said only *Unauthorized*.) |
| *Turn on the YouTube Data API v3* | Step 2 wasn't finished: press **Enable** on the API's page, then connect again. |
| Videos stay private | That's the audit (step 8). |
| *YouTube's daily limit is used up* | Wait for the reset; Post to YouTube carries on by itself while Recap Studio is open. |
| *Subtitles and playlists need the wider permission* | Tick **Also allow playlists and subtitles** in Settings → YouTube, then **Connect your channel** again. |
| *Thumbnail not set* | Verify your channel (see Limits). |

## What Recap Studio keeps

It keeps two things, only on your PC, in `data\plugin-data\youtube-post\`, and never your Google password:
- your client ID and secret, in `client.json`
- the sign-in's refresh token, in `token.json`

**Disconnect** (Settings → YouTube) deletes the token and asks Google to revoke it. You can also take the access back in your Google Account → **Security** → **Your connections to third-party apps & services**.
