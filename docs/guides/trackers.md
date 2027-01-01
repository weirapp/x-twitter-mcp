# Campaign trackers

> Part of the Weir docs for public X (Twitter) data. Copied from https://docs.weirapp.io/trackers on 1 January 2027. That page is always the current version.

A tracker reads the numbers of the same X posts again and again and keeps every reading: views, likes, reposts,
replies, quotes and bookmarks. Use it to follow a campaign or a launch, and to show the result to a client.

Trackers live in the [dashboard](https://weirapp.io/dashboard/trackers). There is no API for them yet. A program that keeps its own
history reads the same numbers with [`GET /v1/x/posts`](https://docs.weirapp.io/reference/x/getXPosts), up to 100 posts a call.

## Make one

1. Open **Trackers** in the dashboard and choose **New tracker**.
2. Paste the links of the posts, one a line, or cells copied from a spreadsheet. Post ids work too.
3. Choose how often the numbers are read: every hour, every six hours or once a day.
4. Choose for how long, up to 90 days.

The first reading is made at once. The page then shows the totals, their curve over time, each account's share and
every post with its own numbers. `Engagement` is likes, reposts, replies, quotes and bookmarks divided by views.

You can add posts later, and take posts out. A post that is added counts from then on. One that is taken out leaves every
reading, so the totals are always those of the list you see.

## Share the report

**Make a link** opens the report to whoever has its address. They need no account and see nothing else of your
workspace. The page follows the tracker with about a minute's delay. **Stop sharing** closes the address
within a minute, and sharing again makes a new one.

Both CSV files open in Excel and Google Sheets: the posts as they are now, or every post at every reading.

## Pay by views

Under the posts, **Pay by views** lists what each account earns at your price for 1,000 views. You can set a minimum
of views for a post to count, and the most that one post earns. The amounts are never on the shared report, and
**Copy for a spreadsheet** takes them out. Agree beforehand on the day whose numbers count.

## What it costs

A reading costs what the same lookup costs through the API: 1 credit for each 100 posts begun, and 1 credit for each post
found. A post that X no longer shows costs nothing.

| Posts | Read       | For     | Credits |
| ----- | ---------- | ------- | ------- |
| 25    | Once a day | 30 days | 806     |
| 100   | Once a day | 30 days | 3,131   |
| 100   | Every hour | 7 days  | 17,069  |
| 100   | Every hour | 30 days | 72,821  |

The form shows the sum before you start. When there are not enough credits for a whole reading, the tracker waits and goes on
by itself within ten minutes once there are.

## Limits

| Tier   | Trackers at once | Posts in each | Read       |
| ------ | ---------------- | ------------- | ---------- |
| Free   | 1                | 25            | Once a day |
| Tier 1 | 10               | 500           | Every hour |
| Tier 2 | 50               | 500           | Every hour |
| Tier 3 | 200              | 500           | Every hour |

A tracker that has ended no longer counts and keeps its numbers until you delete it. [Tiers](https://docs.weirapp.io/billing#tiers) follow
what a workspace has bought.

## Good to know

- **Deleted posts stay in the totals.** A post that is deleted, private or withheld is marked, and its last numbers are kept.
- **No numbers from before.** X shows only the count of the moment, so the history begins with the first reading.
- **Old posts can lack views.** X counts them since December 2022.
- **A busy hour can be late.** When X is busy, a reading is tried again until it works. Nothing is charged for a try that failed.
- **Clicks, profile visits and sales** are not public on X. For these, give each account a link of its own.

Docs: https://docs.weirapp.io · Pricing: https://weirapp.io/pricing · Not affiliated with X Corp.
