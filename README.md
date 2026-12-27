<div align="center">
  <img src="public/icon-512.png" width="160"/>
  <h1>UNSHUFFLE</h1>
  <a href="https://unshuffle.arm.re"><img src="https://img.shields.io/badge/play-unshuffle.arm.re-7b5cff.svg?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjggMTIgNDggNDAiPjxyZWN0IHg9IjEwIiB5PSIyNCIgd2lkdGg9IjgiIGhlaWdodD0iMTYiIHJ4PSI0IiBmaWxsPSIjZmYzZmQxIi8%2BPHJlY3QgeD0iMjIiIHk9IjE0IiB3aWR0aD0iOCIgaGVpZ2h0PSIzNiIgcng9IjQiIGZpbGw9IiMyZWU2ZmYiLz48cmVjdCB4PSIzNCIgeT0iMjAiIHdpZHRoPSI4IiBoZWlnaHQ9IjI0IiByeD0iNCIgZmlsbD0iI2ZmM2ZkMSIvPjxyZWN0IHg9IjQ2IiB5PSIyOCIgd2lkdGg9IjgiIGhlaWdodD0iOCIgcng9IjQiIGZpbGw9IiNhNmZmM2YiLz48L3N2Zz4%3D"/></a>
</div>

<br>

> A music party game for 1 to 10 players, right in the browser.
>
> Each round cuts a song into pieces and shuffles them. Listen, drag them back into order and lock in before everyone else.

![The UNSHUFFLE wordmark above a row of shuffled song tiles](.github/cover.webp)

## Overview

One player creates a room and picks a Deezer playlist, the others join with a code, a link or a QR code.

There is no backend: browsers connect to each other over WebRTC, and the host's browser runs the game and keeps the score. The cuts are computed in the browser too, on the beat and away from held notes, so the right order plays back with no gaps.

## Building

You will need Node.js and [bun](https://bun.sh) _(only for the tests)_.

```sh
npm install
npm run dev      # http://localhost:5173
npm test
npm run build    # dist/
```

Every push to `main` is published by Cloudflare.

## Limitations

- If the host closes the tab, the game ends.
- Players on mobile data or strict networks may need a TURN relay to connect. None is set by default, the build variables are described in [`src/net/peer.ts`](src/net/peer.ts).

## Credits

Songs and covers come from Deezer's public previews and belong to their rights holders. This project is not affiliated with Deezer.
