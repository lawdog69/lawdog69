# Home Speed Test

A single-page internet speed test for checking Wi-Fi coverage room by room.

It measures ping, jitter, download, and upload against Cloudflare's public speed
test servers (`speed.cloudflare.com`), labels each result with the room you ran it
in, and shows an average-by-room table so weak spots stand out. Results are kept
in the browser's local storage on each device and can be exported to CSV.

## Use it

Open `index.html` in any browser, or turn on GitHub Pages for this repo
(Settings > Pages > Deploy from branch) and open `/speedtest/` on your phone.

For a fair room-by-room comparison, use the same device each time, close other
streaming or downloads, and run two or three tests per room.

## How it measures

- Ping and jitter: 20 tiny requests; ping is the median round trip, jitter is the
  average change between consecutive round trips. The first request is dropped
  because it includes connection setup.
- Download: 4 parallel streams for 10 seconds. The first 2 seconds are dropped so
  connection ramp-up doesn't drag the number down.
- Upload: 4 parallel streams for 10 seconds. Chunk size doubles until each chunk
  takes about a second, so slow and fast connections both get accurate readings.

## Local testing

Add `?server=http://host:port` to point the page at a different server that
implements `GET /__down?bytes=N` and `POST /__up`.
