**Tales From Eorzea: Live** is the site's page of livestreams,
aetherandallure.com/live, named **Live** in the navigation. Everything on it
comes from your YouTube channel. You stream, schedule and upload on YouTube
as usual, and the page follows by itself.

The tales service reads the channel from YouTube (see
[The tales service][the tales service]), and the page asks the service, never
YouTube itself.

## What the page shows

- **The stream.** The one that's live leads the page, under "Live now". When
  nothing is live, it's the next one you've scheduled, under "Next stream",
  with its start in the visitor's own time and how long is left. When nothing
  is scheduled either, it's the newest one that has ended, under "Latest
  stream".
- **Playlists.** Every public playlist of your own videos, newest first.
  Choosing one opens it in a player above the cards.
- **Shorts.** Your 12 newest, each playing where it is. On phones they sit in
  one row that swipes sideways.

Each video is its picture and a play button until the visitor presses play,
so nothing loads from YouTube's player before then. Only one plays at a time.
Each has a **Watch on YouTube** link, and the page's top window links to the
whole channel.

Only what's public shows. Private and unlisted streams, videos, Shorts and
playlists stay on YouTube.

## Only your own videos

A public playlist can hold anyone's videos, such as a playlist of favourite
songs, and the site shouldn't play other people's work. So a playlist only
shows when every video in it was uploaded by your own channel:

- one video from another channel, and the whole playlist is left out;
- videos that are private or deleted count neither way, as nobody can play
  them;
- a playlist with nothing of yours to play is left out, and so is one with
  more than 500 videos, which is too long to check.

The playlists that are left out stay public on YouTube. To show one, take the
other channels' videos out of it there.

## Going live

Schedule a public stream on YouTube and it leads the page within a couple of
minutes, as "Next stream". Pressing play before it starts shows YouTube's own
waiting screen, with its countdown. When you go live, the page changes to
"Live now" within about two minutes, without the visitor reloading it, and a
visitor already on the waiting screen keeps the same player.

The stream is found among the channel's 50 newest uploads, so one scheduled
long ago, with more than 50 videos uploaded since, won't lead the page.

A stream still marked as coming 12 hours after its start was never held, so
it stops leading the page. Delete it on YouTube to tidy up.

## Setting it up

The page needs two settings in `.env` on the server (see
[Settings and secrets][live settings]):

```dotenv
YOUTUBE_CHANNEL=@yourchannel
YOUTUBE_API_KEY=your-api-key
```

`YOUTUBE_CHANNEL` is the channel's handle, as YouTube shows it. The key is a
Google API key, which is free:

1. Open the [Google Cloud console][Google Cloud console] and sign in. Any
   Google account will do, as the key only reads what's public.
2. Make a project, with any name.
3. Under **APIs & Services → Library**, find **YouTube Data API v3** and
   choose **Enable**.
4. Under **APIs & Services → Credentials**, choose **Create credentials →
   API key**.
5. Restrict the key: under **API restrictions**, allow only
   **YouTube Data API v3**. If your server has an address that never changes,
   you can also allow only that address, under **Application restrictions →
   IP addresses**.

Put both in `.env`, then start the service again:

```sh
docker compose up -d
docker compose logs tales
```

The key is a secret: only the tales service's container is given it, and it
never reaches the page.

## Changing the channel

Change `YOUTUBE_CHANNEL` in `.env` on the server and run
`docker compose up -d`. Nothing is built again, and no release is needed. The
page shows the new channel straight away.

## Sample content

Until both settings are there, the page shows sample content under a "Sample
content" notice: a made-up stream two days away, four playlists and six
Shorts. Nothing in it plays or links to YouTube. It's there so the page's
layout can be seen first. The service's log says so when it starts:

```text
The Live page shows sample content until YOUTUBE_API_KEY and YOUTUBE_CHANNEL are both set in .env.
```

## How often it asks YouTube

YouTube allows 10,000 units of requests a day, and every request the service
makes costs one. It never uses YouTube's search, which costs far more.

- The stream is kept for a minute: two requests each time.
- The channel, its playlists and its Shorts are kept for a quarter of an
  hour: three requests each time, and one more for every 50 videos in each
  playlist, to see whose they are.
- It only asks while someone has the page open.

So a page open all day uses about a third of the allowance, and a little
more with many playlists. If YouTube can't
be reached, or turns the key down, the service keeps showing what it last
read, for up to a day. With nothing to show, the page says "The livestreams
cannot be loaded right now. Please try again later.", and
`docker compose logs tales` says why, such as a key that isn't allowed to use
the API.

## Trying it on your computer

The `tales service` task answers the Live page too (see
[Developing in the dev container][trying the live page]). With the two
settings in your own `.env` it shows your channel, and without them the
sample.

## How it's built

- [`core/src/live.rs`][core/src/live.rs], in shop-core: the page's name,
  line and addresses, what the service sends the page, and the only YouTube
  addresses the page may use.
- [`tales/src/youtube.rs`][tales/src/youtube.rs]: reads YouTube's Data API,
  chooses the stream that leads, and holds the sample.
- [`src/pages/live.rs`][src/pages/live.rs] and
  [`assets/scss/pages/_live.scss`][assets/scss/pages/_live.scss]: the page
  and its styles.

Whose the livestreams are, and what is YouTube's, is on
[License and credits][the livestreams].

[the tales service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-tales-service
[live settings]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#tales-from-eorzea-live
[trying the live page]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-the-live-page
[the livestreams]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits#the-livestreams

[core/src/live.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/live.rs
[tales/src/youtube.rs]: https://github.com/jaygtel/ffxivshop/blob/main/tales/src/youtube.rs
[src/pages/live.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/pages/live.rs
[assets/scss/pages/_live.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/pages/_live.scss

[Google Cloud console]: https://console.cloud.google.com
