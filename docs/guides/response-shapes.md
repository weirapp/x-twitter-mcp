# Response shapes

> Part of the Weir docs for public X (Twitter) data. Copied from https://docs.weirapp.io/response-shapes on 31 December 2026. That page is always the current version.

Weir answers in X's own fields, under X's own names. This page shows what a post carries and how
fresh each kind of data is. The [reference pages](https://docs.weirapp.io/reference/x/searchX) list the fields of everything
else.

## An X post

```json
{
  "id": "1948372615540293",
  "text": "Three of our customers hit the same checkout failure today.",
  "url": "https://x.com/example_dev/status/1948372615540293",
  "lang": "en",
  "conversationId": "1948372615540293",
  "inReplyToId": null,
  "author": {
    "id": "1593274519387648000",
    "username": "example_dev",
    "name": "Example Developer",
    "verified": true,
    "followersCount": 12840
  },
  "likeCount": 1876,
  "retweetCount": 233,
  "replyCount": 134,
  "viewCount": 91204,
  "createdAt": "2026-07-30T11:44:51.000Z"
}
```

- `id` is a string because it exceeds 2^53. Parsing it as a number corrupts it.
- Counts are nullable. `null` means X did not report it, not zero.
- A quoted or reposted post comes whole, in `quotedPost` or `retweetedPost`, one level deep.

### Photos, videos and captions

```json
"media": [
  {
    "id": "2138296919491219456",
    "type": "video",
    "url": "https://video.twimg.com/amplify_video/2138296919491219456/vid/avc1/1920x1080/Bl71tgNabyJHaVy5.mp4?tag=16",
    "previewImageUrl": "https://pbs.twimg.com/media/HazBymEWcAAnxqi.png",
    "durationMs": 91724,
    "streamUrl": "https://video.twimg.com/amplify_video/2138296919491219456/pl/DpayLgX1vUvL8vgc.m3u8?tag=16"
  }
]
```

- `url` is the original of a photo, or the best MP4 of a video or GIF. `durationMs` and `streamUrl` are
  set for videos only.
- Captions, where X has them, are a `TYPE=SUBTITLES` track in the playlist at `streamUrl`.
- **A `403` from `video.twimg.com`?** X refuses its video files to a request whose `Referer` is another
  website. On a web page, link them with `rel="noreferrer"`.

### Polls

```json
"poll": {
  "options": [
    { "label": "Yes", "votes": 1204 },
    { "label": "No", "votes": 41 }
  ],
  "totalVotes": 1245,
  "endsAt": "2026-12-31T18:00:00.000Z",
  "final": false
}
```

`poll` is `null` on a post without one. The votes are there while the poll is still open, and `final`
turns `true` once X has closed it.

## How fresh the data is

Weir keeps a short-lived copy of each answer, shared by every account, so the same request made
twice in a row costs X only one read. A repeat inside the window returns that copy, still billed,
so counts can trail the live site by up to the window:

| Data                                  | Fresh within |
| ------------------------------------- | ------------ |
| X search, quotes                      | 3 minutes    |
| X timelines, replies, threads         | 10 minutes   |
| X profiles (follower and post counts) | 30 minutes   |
| X followers and following lists       | 30 minutes   |
| A single X post and its counts        | 1 hour       |

To track a count over time, read it once a day or once an hour: a tighter loop sees the same
number until the window ends.

Docs: https://docs.weirapp.io · Pricing: https://weirapp.io/pricing · Not affiliated with X Corp.
