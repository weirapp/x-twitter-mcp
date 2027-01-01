# Response shapes

> Part of the Weir docs for public X (Twitter) data. Copied from https://docs.weirapp.io/response-shapes on 1 January 2027. That page is always the current version.

Weir answers in X's own fields, under X's own names. This page shows what a post and a profile
carry, and how fresh each kind of data is. The [reference pages](https://docs.weirapp.io/reference/x/searchX) list the fields of everything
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

## An X profile

A lookup, `GET /v1/x/users/{user}` or `GET /v1/x/users?ids=`, returns the whole profile. An excerpt:

```json
{
  "id": "1593274519387648000",
  "username": "example_dev",
  "name": "Example Developer",
  "description": "Building developer tools. Blog: https://t.co/8Kq2vXnJb1",
  "website": "https://example.dev/",
  "descriptionUrls": ["https://example.dev/blog"],
  "followersCount": 12840,
  "listedCount": 148,
  "mediaCount": 365,
  "verified": true,
  "verifiedType": "blue",
  "verifiedSince": "2023-05-10T12:00:00.000Z",
  "organization": {
    "name": "Example Cloud",
    "username": "examplecloud",
    "imageUrl": "https://pbs.twimg.com/profile_images/1610000000000000000/badge_bigger.jpg"
  },
  "professional": { "type": "Creator", "categories": ["Science & Technology"] },
  "automated": false,
  "parodyLabel": null,
  "createdAt": "2022-11-17T15:04:05.000Z"
}
```

The [reference](https://docs.weirapp.io/reference/x/getXUser) lists all 43 fields.

- `website` and `descriptionUrls` are the full links, not X's `t.co` forms.
- `verifiedType` is `blue`, `business` (the gold check) or `government` (the grey one). `verificationReason`
  says why, in X's own words.
- `automated` is true when an account says that a program writes its posts. `automatedBy` names who runs it.
- **Pages of accounts are shorter.** Followers, search results and List members carry the first 16 fields, without
  the website. Add [`details=true`](#everything-x-says) for the rest.
- Whether an account takes messages is not there. X answers that for the account that asks, which is ours.

## Everything X says

Add `details=true` to any read of posts, or `"details": true` to the body of a search, and each post brings the rest
of what X says about it. The price stays the same. An excerpt of `details`:

```json
"details": {
  "author": { "username": "example_dev", "website": "https://example.dev/", "listedCount": 148 },
  "inReplyToUsername": "someone",
  "possiblySensitive": false,
  "hasCommunityNote": false,
  "mentions": [{ "id": "55", "username": "someone", "name": "Some One", "start": 0, "end": 8 }],
  "urls": [{ "url": "https://t.co/8Kq2vXnJb1", "expandedUrl": "https://example.dev/log", "start": 23, "end": 46 }],
  "media": [
    {
      "id": "2138296919491219456",
      "type": "video",
      "width": 1920,
      "height": 1080,
      "altText": null,
      "files": [{ "url": "https://video.twimg.com/…/1920x1080/…mp4", "contentType": "video/mp4", "bitrate": 10368000 }]
    }
  ],
  "edits": { "ids": ["1948372615540293"], "editableUntil": "2026-07-30T12:44:51.000Z", "remaining": 5 }
}
```

| Field                                      | What it holds                                                          |
| ------------------------------------------ | ---------------------------------------------------------------------- |
| `author`                                   | The author's [whole profile](#an-x-profile), 43 fields                 |
| `inReplyToUserId`, `inReplyToUsername`     | Whom the post answers                                                  |
| `source`                                   | The app it was written with, where X still says so                     |
| `shownText`                                | The part of `text` that X shows, without the names a reply starts with |
| `hashtags`, `cashtags`, `mentions`, `urls` | Each with `start` and `end` in the text, in characters                 |
| `media`                                    | Size, alternative text, and every file of a video with its bit rate    |
| `edits`                                    | The ids of its versions, and until when it can still be changed        |

- On followers, search results and other pages of accounts, `details=true` gives each account its whole profile.
- Posts that Weir has kept from before can lack single fields for a day.
- The AI tools have no such switch, because it makes a page of posts three times as long.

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
| X posts looked up by id, with counts  | 50 minutes   |

To track a count over time, read it once a day or once an hour: a tighter loop sees the same
number until the window ends. The bulk lookup, `GET /v1/x/posts`, reads 100 posts in one call.

Docs: https://docs.weirapp.io · Pricing: https://weirapp.io/pricing · Not affiliated with X Corp.
