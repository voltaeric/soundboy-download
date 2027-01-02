<p align="center">
  <img src="assets/splash/logo-animated.webp" alt="Soundboy logo: headphones with a big grin, glitching" width="280">
</p>

<h1 align="center">Soundboy</h1>

<p align="center"><b>The audio first player that your collection has been waiting for.</b><br>
For audiophiles, diggers, sound collectors and musicologists with a theoretical bent.</p>

<p align="center">A cross-platform audio player built with Rust for <b>Mac, Windows, Linux, Android &amp; iOS</b>.<br>
<sub>Phones play from the library on your computer: <a href="#soundboy-on-your-phone">see how to pair one</a>.</sub></p>

<p align="center"><a href="https://github.com/voltaeric/soundboy-download/releases/latest/download/Soundboy.dmg"><b>⬇ Download Soundboy for Mac</b></a> &nbsp;·&nbsp; <a href="https://github.com/voltaeric/soundboy-download/releases/latest/download/Soundboy-Setup.exe"><b>⬇ Download Soundboy for Windows</b></a> &nbsp;·&nbsp; <a href="https://github.com/voltaeric/soundboy-download/releases/download/v0.4.0/Soundboy.deb"><b>⬇ Download Soundboy for Linux</b></a></p>

---

I've spent years collecting music in both physical and digital forms. Sampling, field recording, recording in my studio, mixing and producing music and over the years, I have built up a colossal library of sounds. Soundboy is my solution to helping me better know my immense music collection. With automated organisational tools that help me explore who wrote it, who mixed it, where it was mastered, and which records on my shelves are quietly related.
And working across different operating systems Soundboy is also my solution to being able to access & manage my collection seamlessly.

Soundboy is mainly a local first player. It does not stream from Spotify, Tidal & most other services.

<p align="center"><img src="docs/screenshots/home.webp" alt="Home page with recently played and recently added music" width="100%"></p>
<p align="center"><sub><b>Home.</b> A customizable homepage to show you at a glance what you played lately, what just landed in your library and what artists you follow on SoundCloud/Bandcamp have posted.</sub></p>

## Know your collection

Two records can sit years and genres apart and still share a writer, a mixing engineer or a mastering studio. Once you know the names, you start to hear why certain records sound the way they do, and where to dig next.

**Graphs** draws your library as a web you can move around, built from Discogs and MusicBrainz credits:

- **Who wrote it, who produced it, who recorded, mixed and mastered it**
- **The studios** where it was recorded, mixed and mastered, and the labels that released it
- **Musicians, remixers, groups and other names** an artist goes by
- **Switch each kind of link on or off**, search a name for a close-up, and hover to follow the threads
- **Explore** outwards from an artist to their releases, their labels' other artists, and the other work of their writers, producers and engineers, whether you own it or not

<p align="center"><img src="docs/screenshots/graphs.webp" alt="Graph of credits around Aphex Twin, linked to labels, writers and engineers" width="100%"></p>
<p align="center"><sub><b>Aphex Twin, up close.</b> See connections both on & off your disk with Writers, producers, engineers and labels, and the other artists they lead to.</sub></p>

Credits come with a free Discogs token, and are only as complete as what Discogs and MusicBrainz know about a record.

## Wiki at a touch, notes that last

Quick access to Wikipedia, Discogs, Deezer, Last.fm & Musicbrainz sits beside whatever is playing, with the artists, albums and songs from your own library picked out to click. Find similar artists & recommendations fast, play previews and get linked quickly to Soundcloud, Bandcamp, Boomkat & Bleep.

- **Built in Obsidian integration** Clip a whole article to your Obsidian vault
- **Or just the good parts:** drag across text, hold ⌘ (Ctrl on Windows and Linux) to keep each highlight, then press **Clip highlights**
- **Lyric lines** and news stories clip the same way
- Notes are plain Markdown & saved locally.

<p align="center"><img src="docs/screenshots/clip-to-obsidian.webp" alt="Highlighted passages in a Wikipedia article with a Clip highlights button" width="100%"></p>
<p align="center"><sub><b>Highlight, then clip.</b> Several passages go to Obsidian in one press.</sub></p>

## Sound first

- **Automatic sample rate and bit depth**, so your output device follows the music
- **Hog mode** for exclusive use of your DAC, and a choice of output device
- **Gapless playback** and **ReplayGain** by track or by album
- **VST3 plug-ins** in their own windows, with a chain you reorder by dragging
- **Built in EQ** up to 31 bands, with presets and a bypass
- **Scope, rolling view, waveform, spectrum, spectrogram, meters and vectorscope**, open together and dragged into the order you like
- **A–B looping** on the waveform, with zoom, and export of any selection to a new file
- **Record what's playing** with one button

<p align="center"><img src="docs/screenshots/analyzers.webp" alt="Meters, scope, waveform, spectrum, spectrogram and vectorscope running together" width="100%"></p>
<p align="center"><sub><b>Every analyzer at once.</b> Meters, scope, rolling view, waveform, spectrum and spectrogram, with a vectorscope showing the stereo image.</sub></p>

<p align="center"><img src="docs/screenshots/vst-plugin.webp" alt="A VST3 limiter open over the analyzers" width="100%"></p>
<p align="center"><sub><b>Your plug-ins, in the player.</b> Ozone 12 Unlimiter open in its own window while the meters follow the track.</sub></p>

<p align="center"><img src="docs/screenshots/sample-loop.webp" alt="An A to B loop selected on the waveform above a folder of samples" width="100%"></p>
<p align="center"><sub><b>Loop to the millisecond.</b> Drag an A–B selection on the waveform, above a sample folder kept apart from your music.</sub></p>

<p align="center"><img src="docs/screenshots/recording.webp" alt="Recording while the loop plays" width="60%"></p>
<p align="center"><sub><b>Catch it.</b> One red button records what is playing, loop and all.</sub></p>

## For DJs

Nobody enjoys just listening to music in DJ software. 
So, organise your tracks in Soundboy instead: listen, build set lists and set cue points as you go, without opening Traktor or rekordbox and without their pop-ups and ads. 
When it is time to play, your playlists are ready for them.

- **Prep view:** a needle over a sliding wave, eight cue pads, loops and a beat grid with snapping. You hear the song while you drag it
- **Cue points rekordbox can read:** the cues, loops and beat grids you set here go into the library file Soundboy keeps for rekordbox, along with your playlists and folders
- **Into rekordbox:** reload **rekordbox xml** in its tree, then choose **Import Playlist**. For new cue points on songs you already imported, choose **Import To Collection**. The final export to USB is still done in rekordbox
- **Into Traktor:** your playlists show under iTunes in its browser. Soundboy can also add your cue points and loops to songs Traktor already has, on free buttons only. Traktor must be closed, you see a list first, and a dated copy of its collection is kept. You still play your set in Traktor
- **Bring cues with you:** see Traktor's cue points, loops and grids in Soundboy, and read cue points from a rekordbox export
- **Export** any marked part or loop to its own file

To start, switch on the library file for either program under **Preferences → DJ software**; one button sets the program up to read it. This is in the Mac and Windows versions. Traktor and rekordbox don't run on Linux.

<p align="center"><img src="docs/screenshots/prep-cues.webp" alt="Prep view with cue points and loops on the eight pads, under the waveform" width="100%"></p>
<p align="center"><sub>Set cue points that snap to grid, cue loop points that can be read in Rekordbox &amp; Traktor. Serato coming soon.</sub></p>

## Soundboy on your phone

Scan a QR code and your phone plays from the library on your computer. There is no app store involved: Soundboy serves its own web app, which you can add to your home screen.

- **Your library on the go:** playlists, artists, albums, search, favourites, radio, podcasts and audiobooks
- **Offline:** save playlists and podcast episodes to the phone, and they play without a connection
- **Hearts, ratings and plays go both ways.** Changes made while the computer is out of reach are sent later
- **Lyrics, waveform tools, TubeDigger, SoundCloud and Bandcamp** work there too, using the sign-ins on your computer
- **Search from any page**, and pick an accent colour in the phone's settings

<table><tr>
<td width="33%" valign="top"><img src="docs/screenshots/phone-pairing.webp" alt="Soundboy's Devices settings with a pairing code and a QR code" width="100%"><br><sub><b>Pair.</b> Scan the code in Soundboy's settings. (The one pictured is an example.)</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/phone-playlists.webp" alt="Playlists shown as covers on a phone" width="100%"><br><sub><b>Browse.</b> Your playlists, with covers from the songs in them.</sub></td>
<td width="33%" valign="top"><img src="docs/screenshots/phone-player.webp" alt="The phone player with meters, scope, rolling view and spectrum" width="100%"><br><sub><b>Play.</b> Meters, scope and spectrum, in your pocket.</sub></td>
</tr></table>

**To pair a phone**

1. Install [Tailscale](https://tailscale.com/download) on your computer and your phone, and sign in to the same account on both. It is a private network between your own devices.
2. In Soundboy, open **Preferences → Devices** and tick **Let my phone play from this library**.
3. The first time, Soundboy shows a one-line command. Copy it into Terminal (or PowerShell on Windows) and run it once. A QR code then appears.
4. Scan the code with your phone's camera and tap **Pair this phone**.

Your computer has to be on, with Soundboy open, for the phone to stream from it. What you saved to the phone plays either way. Only paired phones can connect, and a pairing code stops working three minutes after it leaves the screen, so don't share a picture of one while it is showing. So far this has been used on Android; iPhones are untested.

## A library built for collectors

- A fast song table with the columns you choose, a Genre / Artist / Album browser and an album art grid
- **Smart playlists** with rules on tags, plays, rating, country, dates, favourites and folder; playlist folders, pins, colours and icons
- **Tag tools:** edit one song or many, find and replace with a preview, repair and complete tags
- **Find Duplicates:** the same file listed twice, identical files, or the same song in different files. You choose what stays; playlists, plays, ratings and hearts move with it, and no file is deleted or moved
- **Your files stay put.** Songs are added where they are, and you can tell Soundboy never to write to them
- **Watched folders** and a **monthly intake** that files new music into dated folders, with undo
- **Locate File** finds moved music, and fixes the rest of the list with it
- **Check Library Files** finds missing songs, searches a folder for them and relinks them after showing you what it found. It can be undone
- **Gather Files** copies a playlist's songs into one folder with a playlist file, or moves them if you ask
- Compilations show as one album, and capitals or stray spaces no longer split one
- Import from Swinsian, iTunes, Music or playlist files; export your library and playlists
- **BPM and key:** Soundboy listens to your songs and fills in what the tags don't say, with a slower, more careful BPM check for the ones that matter. Nothing is written to your files unless you ask
- **Columns you can drag** into any order and width, in every list
- Convert audio to other formats
- **Automatic backups** of your library data and settings while Soundboy is open, and one before each new version first opens your library

<p align="center"><img src="docs/screenshots/bpm-key.webp" alt="BPM and Key window over a song list with BPM and Key columns" width="100%"></p>
<p align="center"><sub><b>BPM and key.</b> Listen to a few songs or the whole library, check a guess by ear, or tap the tempo yourself.</sub></p>

<p align="center"><img src="docs/screenshots/library-meters.webp" alt="Library with album art grid, level meters and the Wikipedia panel" width="100%"></p>
<p align="center"><sub><b>The library.</b> Album art grid and song table, level meters on top, and the artist’s Wikipedia page with mentions from your own collection.</sub></p>

## More than one kind of favourite

One heart doesn't help much when songs are favourites in different ways: the one that fills a floor, the one that closes the night, the one you want to sample. So a favourite in Soundboy can say more, and you can set it on the go: **stars** for how much you like a song, a **symbol** for why you kept it and a **colour** for when you would play it.

- **23 symbols** in four groups (energy and flow, collecting, recording and sound, personal) and **eight colours**. A song can carry several symbols
- **Right-click the heart** to choose, or press **1** to **8** on a chosen song for the first eight symbols
- **Make them yours:** rename symbols and colours, and hide the ones you don't use
- **Find them again:** save a colour and symbol as a smart playlist, or filter the Favourites page by source, colour and symbol. It includes Bandcamp tracks, podcast episodes and sounds

<p align="center"><img src="docs/screenshots/favourite-menu.webp" alt="The favourites menu with a row of eight heart colours and symbols in four groups" width="70%"></p>
<p align="center"><sub><b>Right-click the heart.</b> Pick a colour, then as many symbols as fit the song.</sub></p>

<p align="center"><img src="docs/screenshots/favourites.webp" alt="Favourites page with rows of switches for source, colour and symbol above the song list" width="100%"></p>
<p align="center"><sub><b>Favourites.</b> Narrow them by where they came from, by colour or by symbol.</sub></p>

## Shelves for everything else

- **Audiobooks** as a shelf of covers that remembers where you stopped
- **Sample folders** kept apart from your music, with a waveform for every file
- **Your own recordings**, sorted into groups and stages from sketch to release, with a spreadsheet template for import and export

<p align="center"><img src="docs/screenshots/studio.webp" alt="Recordings page sorted into productions, reworks and sets by stage" width="100%"></p>
<p align="center"><sub><b>Your studio shelf.</b> Thousands of your own tracks sorted by stage, under whatever name you give the page.</sub></p>

<p align="center"><img src="docs/screenshots/audiobooks.webp" alt="Audiobooks as a shelf of covers" width="75%"></p>
<p align="center"><sub><b>Audiobooks.</b> Covers, part counts and running time, as a shelf or a list.</sub></p>

<p align="center"><img src="docs/screenshots/my-sounds.webp" alt="My Sounds page with a folder tree beside a grid of waveforms" width="100%"></p>
<p align="center"><sub><b>My Sounds.</b> A sample collection by folder, with a waveform on every file.</sub></p>

## Liner notes, everywhere

- **Discogs:** members, profile, label, catalogue number, format and track list beside the song
- **Similar artists** from Deezer, ListenBrainz, Last.fm or Discogs, starting with the ones in your own collection
- **Lyrics** from your files or lrclib.net, lit line by line when timings exist

<table><tr>
<td width="50%" valign="top"><img src="docs/screenshots/discogs.webp" alt="Discogs panel for The Durutti Column" width="100%"><br><sub><b>Discogs.</b> The artist and the exact release.</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/similar-artists.webp" alt="Similar artists panel" width="100%"><br><sub><b>Similar.</b> What you own first, then new names to play.</sub></td>
</tr></table>

<p align="center"><img src="docs/screenshots/lyrics.webp" alt="Lyrics panel beside the song list" width="100%"></p>
<p align="center"><sub><b>Lyrics.</b> A panel that slides out beside your library; ⌘-click (Ctrl-click on Windows and Linux) a line to keep it.</sub></p>

## Dig deeper

- **TubeDigger:** pull up a random, obscure record by genre, style, year and country
- **Bandcamp:** play your purchases, streamed or from the files you already have
- **SoundCloud:** likes, playlists, search and what's new from people you follow
- **Wantlist:** releases you're hunting, with release days, shops and the artists and labels you follow
- **News:** coming releases from your artists and stories from music feeds

<p align="center"><img src="docs/screenshots/tubedigger.webp" alt="TubeDigger playing an obscure 1977 record with genre, style, year and view filters" width="100%"></p>
<p align="center"><sub><b>TubeDigger.</b> A very cool way to dig through YouTube - find rare obscure records & recordings.</sub></p>

<p align="center"><img src="docs/screenshots/bandcamp.webp" alt="Bandcamp purchases with the Discogs panel" width="100%"></p>
<p align="center"><sub><b>Bandcamp Integration.</b> Get News, Listen to your collection & your wishlist.</sub></p>

<p align="center"><img src="docs/screenshots/soundcloud.webp" alt="SoundCloud tracks from followed accounts with a Wikipedia panel" width="100%"></p>
<p align="center"><sub><b>SoundCloud.</b> Your likes, Playlists, New music from people you follow, with the label’s story alongside.</sub></p>

<p align="center"><img src="docs/screenshots/wantlist.webp" alt="Wantlist with release dates and Bandcamp wishlist items" width="100%"></p>
<p align="center"><sub><b>Wantlist.</b> Coming, out now, or still to find.</sub></p>

<p align="center"><img src="docs/screenshots/home-news.webp" alt="New releases from your artists and music news" width="100%"></p>
<p align="center"><sub><b>News that knows your shelves.</b> Coming releases from your artists, then stories marked when they touch your wantlist, hearts or ratings.</sub></p>

## See the shape of it

- **Stats:** hours, genres and countries, what you've never played, forgotten favourites, and the hours of the day you listen
- **Genre map:** every genre as a bubble, bright if you've played it; click one to filter your library
- **World map and globe:** where your music comes from; click a country to list it

<p align="center"><img src="docs/screenshots/stats.webp" alt="Library statistics with time to hear it all, never played and a listening clock" width="100%"></p>
<p align="center"><sub><b>Honest numbers.</b> How long it would take to hear everything, and what is still waiting.</sub></p>

<p align="center"><img src="docs/screenshots/genre-map.webp" alt="Genre bubble map with top genres and countries" width="100%"></p>
<p align="center"><sub><b>Genre map.</b> The whole library at a glance.</sub></p>

<table><tr>
<td width="50%" valign="top"><img src="docs/screenshots/world-map.webp" alt="Flat world map shaded by music per country" width="100%"><br><sub><b>Flat map.</b></sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/globe.webp" alt="Globe shaded by music per country" width="100%"><br><sub><b>Globe.</b></sub></td>
</tr></table>

## Always something on

- **Internet radio** through the same player and effects, with a station finder and similar stations
- **Podcasts:** subscribe, discover, download, and track what you've heard
- **Internet Archive:** live recordings, 78s, netlabels and old-time radio
- **Freesound:** search millions of sounds, see the licence, preview and download

<p align="center"><img src="docs/screenshots/radio.webp" alt="Internet radio with similar stations listed" width="100%"></p>
<p align="center"><sub><b>Radio.</b> Easy to discover online Radio stations.</sub></p>

<p align="center"><img src="docs/screenshots/podcasts.webp" alt="Grid of podcast subscriptions" width="75%"></p>
<p align="center"><sub><b>Podcasts.</b> All of your subscribed podcasts, and discover more.</sub></p>

<table><tr>
<td width="50%" valign="top"><img src="docs/screenshots/internet-archive.webp" alt="Internet Archive collections" width="100%"><br><sub><b>Internet Archive.</b> Millions of public and freely shared recordings.</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/freesound.webp" alt="Freesound search results" width="100%"><br><sub><b>Freesound.</b> Samples and field recordings, licence on every row.</sub></td>
</tr></table>

## Made for the keyboard

Space plays and pauses, ⌘F finds, ⌘D favourites, ⌘1 to ⌘9 jump between pages (on Windows and Linux, use Ctrl in place of ⌘). Every menu shortcut can be changed, and play, skip and volume work from any app, along with your media keys.

Some online features need your own account, key or token: see [Keys and sign-ins](#keys-and-sign-ins).

## Keys and sign-ins

Playing your own files needs none of these. Add the ones you want in **Preferences → Services**, or one page at a time in the welcome wizard (**Help → Onboarding Wizard**). API keys, tokens and passwords are kept in the macOS Keychain, in Windows Credential Manager on a PC, or in KDE Wallet or GNOME Keyring on Linux.

| Service | What it unlocks | What you need | Where to get it | Cost |
|---|---|---|---|---|
| **Discogs** | Credit graphs, the Discogs panel, TubeDigger | Personal access token | [Discogs → Settings → Developers](https://www.discogs.com/settings/developers) → **Generate new token** | Free |
| **MusicBrainz** | More credits: who mixed, mastered and recorded | No key, only a contact e-mail or web address | Type it into Preferences | Free |
| **Obsidian** | Clipping articles, highlights and lyrics | No key, only your vault folder | [obsidian.md](https://obsidian.md) | Free |
| **Last.fm** | Similar artists, scrobbling | API key, plus the shared secret for scrobbling | [Create API account](https://www.last.fm/api/account/create) | Needs Last.fm Pro for a new key (since 1 December 2026) |
| **YouTube** | Views and channel details in TubeDigger, playlist import | API key with **YouTube Data API v3** switched on | [Google Cloud console](https://console.cloud.google.com/apis/library/youtube.googleapis.com) | Free within Google's quota |
| **Freesound** | Searching and previewing sounds | API key | [Apply for an API key](https://freesound.org/apiv2/apply/) | Free |
| | Saving original files | Also the Client ID, with the callback URL below | Same page | Free |
| **SoundCloud** | Likes, playlists, follows and search | Client ID and Client Secret, with the redirect URI below | [Your apps](https://soundcloud.com/you/apps) | Needs an [Artist Pro](https://developers.soundcloud.com/docs/api/register-app) subscription |
| **Bandcamp** | Playing your purchases | Subsonic user name and password (not your normal login) | bandcamp.com → **Fan Settings → Subsonic** | Free account |
| **slskd** | Sending a TubeDigger find to your own Soulseek search | Address of your slskd and a `readwrite` API key | `web.authentication.api_keys` in [slskd](https://github.com/slskd/slskd)'s config | Free |

For **Freesound** and **SoundCloud**, enter this as the callback or redirect address, exactly:

```
http://127.0.0.1:8919/callback
```

**No key needed:** Wikipedia and Wikidata, ListenBrainz, Deezer, Apple's podcast directory, Radio Browser, Internet Archive and LRCLIB lyrics.

Last.fm scrobbling, YouTube playlist import and slskd have not yet been checked against the real services.

## Download

This is version 0.4.3 for Mac and Windows; Linux is still 0.4.0. A new install opens on a welcome wizard that asks where Soundboy should save things (Music, Documents or a folder you pick), brings in your library or music folders, then walks through the services above, all of them optional.

### Updating from 0.4.0 (Mac and Windows)

0.4.2 keeps your library and listening history in a new file, `soundboy.db`. The first time it opens, it backs up your library and then copies it across. Your old `library.json` and `history.json` stay where they are, but nothing updates them any more, and 0.4.0 can't read the new file. To go back and keep what you changed since: in 0.4.2, open **Preferences → General**, press **Write library.json now**, quit, and then install 0.4.0.

### Mac

[Download `Soundboy.dmg`](https://github.com/voltaeric/soundboy-download/releases/latest/download/Soundboy.dmg), open it and drag Soundboy to Applications. One download works on both kinds of Mac: **Apple Silicon** (M1 or later) with macOS 11 or later, and **Intel** with macOS 10.12 Sierra or later.

The app isn't notarised by Apple yet, so macOS blocks it the first time. Try to open it, then go to **System Settings → Privacy & Security** and choose **Open Anyway**. On older versions of macOS this is **System Preferences → Security & Privacy**.

On older Macs some things are off: TubeDigger needs macOS 10.15 or later, and media keys need 10.12.2 or later.

### Windows

[Download `Soundboy-Setup.exe`](https://github.com/voltaeric/soundboy-download/releases/latest/download/Soundboy-Setup.exe) and run it. You need a **64-bit Windows 10 or 11 PC** (Arm PCs are untested). It installs for your own account, so no administrator password is needed.

The installer isn't signed yet, so Windows may warn you the first time. Choose **More info**, then **Run anyway**.

TubeDigger's video player uses Microsoft's WebView2 runtime, which Windows 11 normally has already. Exporting to AAC or Apple Lossless also needs [ffmpeg](https://ffmpeg.org): tick it in the installer, or skip it if you don't use those formats.

### Linux

This is an early Linux version. [Download `Soundboy.deb`](https://github.com/voltaeric/soundboy-download/releases/download/v0.4.0/Soundboy.deb) for **Ubuntu 24.04 or later** and systems built on it, such as KDE neon, on a 64-bit Intel or AMD computer. Open a terminal in the folder you saved it to and run:

```
sudo apt install ./Soundboy.deb
```

Soundboy then appears in your app menu. `sudo apt remove soundboy` takes it off again and leaves your library and settings in place.

What to know before you try it:

- It has been tried on Linux under Windows (WSL), not yet on a full Linux desktop. Media keys and shortcuts from other apps are untested.
- TubeDigger's video player doesn't work, and VST3 plug-ins can't show their own windows yet.
- Screen readers aren't supported yet.
- Without KDE Wallet or GNOME Keyring, keys and sign-ins are forgotten when you close Soundboy.
- Exporting to AAC or Apple Lossless needs ffmpeg: `sudo apt install ffmpeg`.

This is an early build. Expect rough edges, and keep a backup of your music and library.

## Licence

All rights reserved. Third-party libraries keep their own licences.

Product names and logos belong to their owners. Soundboy is not affiliated with or endorsed by any of them.
