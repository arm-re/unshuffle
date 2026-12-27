<div align="center">
  <img src="public/icon-512.png" width="160"/>
  <h1>UNSHUFFLE</h1>
</div>

<br>

> A music party game for the browser. Each round cuts a song into pieces and shuffles them: put it back together before everyone else.
>
> 1 to 10 players, each on their own phone or computer. **[Play it](https://unshuffle.arm.re)**

![A round in progress: eight colored tiles, each with its waveform](.github/play.webp)

## Overview

One player creates a room and picks a Deezer playlist, the others join with a code, a link or a QR code. Tap a tile to hear it, drag it into place and lock in. The first to lock in starts the final countdown for everyone.

There is no backend. Browsers connect to each other over WebRTC and the host's browser runs the game: it keeps the score and decides when a round ends. If the host closes the tab, the game is over.

The cuts are computed in the browser too. The audio analysis finds the beat and the bars and avoids splitting held notes, so that in the right order the pieces play back with no gaps.

## Development

```sh
npm install
npm run dev      # http://localhost:5173
npm test         # needs bun
npm run build    # dist/
```

Every push to `main` is published by Cloudflare.

## Connections

Browsers find each other through the public PeerJS server. On mobile data and on strict networks they also need a TURN relay, which is set with the build variables described in [`src/net/peer.ts`](src/net/peer.ts).

## Credits

Songs and covers come from Deezer's public previews and belong to their rights holders. This project is not affiliated with Deezer.
