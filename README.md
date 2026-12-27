# CineSync 🍿

**Host a watch party for a movie on your computer.** CineSync prepares the video for browser playback, opens a shared room, and gives you a link to invite friends. Watch together with synchronized controls, chat, reactions, and optional subtitles.

The movie stays on the host computer; CineSync serves prepared media through a Cloudflare Quick Tunnel. Guests join in a browser without creating an account or setting up port forwarding.

## Quick start

You need **Node.js 20.19+ or 22.12+**, **FFmpeg**, and **FFprobe** available on your `PATH`. The app has been developed and tested on Linux. Core playback on macOS and Windows has not been tested; GPU conversion currently uses Linux VA-API.

```bash
git clone https://github.com/gillarik4-commits/CineSync.git
cd CineSync
npm install
npm start
```

On the computer running CineSync:

1. Open `http://localhost:3000`.
2. Choose a movie using the file browser or paste its local path.
3. Select an audio track, optional subtitles, and guest permissions. Choose **Play everywhere** if the video's codec needs H.264 conversion for your guests' browsers.
4. Start the watch party. When the room opens, use **Invite** to copy the link for your friends.

The terminal prints `CLOUDFLARE SHARE LINK: …` when the tunnel is ready. If no link appears, check that `cloudflared` installed successfully or install its executable separately and restart. Depending on your npm setup, you may need `npm install-scripts approve cloudflared` to allow the package's install script.

## What you can do

| Feature | In the room |
| --- | --- |
| Start watching while media prepares | FFmpeg writes a growing HLS playlist of short fMP4 segments. CineSync opens the room after the first segments are ready and limits seeking to the prepared portion until processing finishes. |
| Handle different video codecs | By default, the video stream is copied. **Play everywhere** converts video to H.264 using a detected VA-API encoder on Linux, or CPU encoding when one is unavailable. Browser and device support still depends on the source and playback environment. |
| Stay in sync | Play, pause, and seek travel over WebSockets. People joining later receive the current room state. |
| Control guest access | The host can allow or disallow guest playback controls, seeking, chat, and reactions during setup or while watching. The server checks these permissions. |
| Talk while watching | Chat includes typing indicators and movie-time stamps. Reactions appear over the video; fullscreen offers ambient chat bubbles, a compact panel, or no chat overlay. |
| Add subtitles | Select a supported text subtitle track from the movie or an external `.srt` or `.vtt` file. Subtitles are converted to WebVTT when needed. |

The player also has an ambient glow, a pause overlay, and layouts for desktop and touch screens. Actual startup time and playback smoothness depend on the movie, hardware, and connection.

## How it works

1. The host picks a local file. FFprobe reads its tracks, and FFmpeg prepares a stream in the git-ignored `media/` directory. Video is copied unless H.264 conversion is selected; audio is copied when it is compatible stereo AAC, or converted otherwise.
2. The watch page plays the HLS stream with hls.js where supported, or native HLS where available. Subtitle processing can continue after the room opens.
3. An Express server serves the prepared media and a WebSocket server shares playback state, presence, chat, reactions, and permissions. A Cloudflare Quick Tunnel exposes the room to guests.

### Sharing and access

- Anyone with the tunnel link can join the room and access its prepared stream. Share the link only with people you intend to invite.
- File browsing, movie inspection and preparation, permission changes, and resetting the party require a request from the host computer. Guest playback, chat, and reaction permissions are checked on the server.
- CineSync serves its prepared files from `media/`, not the original movie or other folders. Prepared files occupy disk space on the host computer.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` or `K` | Play or pause |
| `←` / `J`, `→` / `L` | Back or forward 10 seconds |
| `M` | Mute |
| `C` | Toggle subtitles when available |
| `F` | Toggle fullscreen |
| `T` | Open chat, or the chat style menu in fullscreen |
| `Enter` | Reply when ambient chat bubbles are shown |

## Development

```bash
npm run dev
```

This runs the Express server on port `3000` with restart on server changes and the Vite dev server at `http://localhost:5173`. Vite proxies API, media, and WebSocket requests to Express.

| Command | Purpose |
| --- | --- |
| `npm start` | Build the frontend and start the server |
| `npm run dev` | Run the server and Vite dev server |
| `npm run build` | Build the frontend into `dist/` |
| `npm test` | Run Jest server tests and Vitest client tests |

### Project layout

```text
server.js               Express app, page routing, tunnel startup
server/                 Media preparation, host checks, permissions, WebSocket room
client/src/setup/       Movie selection, track selection, room setup
client/src/watch/       Player, chat, reactions, synchronization
client/src/shared/      Shared UI components, hooks, utilities
tests/                  Jest server tests; Vitest tests live beside client code
media/                  Prepared movie files at runtime (git-ignored)
```

**Stack:** Node.js, Express, `ws`, FFmpeg, Cloudflare Quick Tunnels, React 19, Vite, hls.js, and Motion.

## License

CineSync is [MIT licensed](LICENSE). The React Bits components in `client/src/shared/components/reactbits/` are credited to [React Bits](https://reactbits.dev/) and carry their own MIT + Commons Clause terms.
