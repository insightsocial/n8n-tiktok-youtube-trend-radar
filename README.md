# TikTok + YouTube Trend Radar (n8n + InsightSocial)

Every weekday at 8am this workflow finds the most-viewed TikToks and YouTube Shorts in your
niche from the past week. It reads what the top video actually says, then emails you a brief:
why each video spread, the angle for **your** business, and a 30-second script you can shoot
today. Every pick is also logged to a Google Sheet, so you build up a swipe file over time.

One run costs **about 100 to 170 credits** with one transcript, or **70** without. We measured
170 on a cold run on 2026-12-14 (TikTok 10, Shorts 60, one TikTok transcript 100); the breakdown is
under [Cost](#cost).

## What you get

A real brief from an earlier run is in
[`samples/brief-budget-travel.md`](samples/brief-budget-travel.md). The picks it was written from
are in [`samples/picks-budget-travel.json`](samples/picks-budget-travel.json). That run searched
TikTok and a second platform the radar no longer uses; the picks from that platform were removed
from both files, and everything else is unedited. An excerpt:

> **1. @brooke_volpe - How to travel the world without going broke**
>
> **Why it spread:** This video spread because it offered a highly practical, step-by-step
> tutorial for a common pain point: expensive flights. The hook, "here's a full tutorial on how to
> travel the world without going broke especially if you've been saving thousands and it's just
> going to a plane ticket," directly addressed the desire for affordable global travel, and its
> high save count confirms its utility as a valuable resource.

That hook line came from the video's spoken transcript, not its caption.

The picks from a run of this exact workflow on 2026-12-14 (niche `meal prep`, hashtag `mealprep`,
the default settings) are in
[`samples/picks-meal-prep-2026-12-14.json`](samples/picks-meal-prep-2026-12-14.json), unedited.

## How it works

1. **Your niche.** You set it once in the `Your niche` node: what you sell, the phrase people
   search on TikTok, the YouTube hashtag, your markets and your language.
2. **This week's top videos.** It makes two calls with one InsightSocial key. One gets TikTok's
   Top tab for your phrase, kept to your markets and sorted by views. The other gets the YouTube
   Shorts on your hashtag, sorted by views; the radar keeps the ones from the last 7 days.
3. **Rank and flag.** It keeps the top 5 TikToks and top 3 Shorts, drops the ones the API marks as
   another language, and flags comment-for-link funnels and paid ads (more on both below).
4. **Read what they said.** For the most-viewed picks it pulls the spoken transcript, so the brief
   can quote the real hook. The number of transcripts is set by `transcripts` (0 to 3).
5. **Brief + deliver.** A model writes the brief. It gets emailed to you as HTML, and each pick
   is added as a row in Google Sheets.

## What changed the picks (measured on TikTok)

The obvious version just sorts everything by views. We built that first, and on TikTok it picked
the wrong videos for two reasons:

**1. TikTok's Top tab is global.** We pulled the Top tab for four niches. In three of them (`ai
automation`, `home workout`, `skincare routine`), only 13 to 15 of the roughly 30 videos came
from the US, UK, Canada, Australia, Ireland or New Zealand. The #1 video by views came from
Portugal, Turkey and Nigeria. If you sell in the US, those are other people's trends. The
`markets` setting keeps only videos registered to the countries you list. The filter runs on
our side, so it doesn't change the price.

**2. Some comment counts are manufactured.** Captions like *Comment "PREP" for the recipes* set
off an auto-DM that sends the link, so the comments measure a funnel, not interest. The radar
flags these funnels and tells the model not to read their comment counts as demand.

The YouTube hashtag feed has no country filter, so the radar filters Shorts by language instead:
it drops a pick whose `post.language` is not your `language`. A pick with no language is kept, so
expect the occasional Short in another language.

## Cost

Credits are per call and per endpoint. Failed calls and empty results cost nothing.

| Call | Credits |
|---|---|
| TikTok Top tab for your phrase (`/v1/tiktok/search/top`) | 10 |
| YouTube Shorts on your hashtag (`/v1/youtube/search/hashtag`, `include=engagement`) | 10 to 60 |
| Each TikTok transcript (`/v1/tiktok/post/transcript`) | 100 |
| Each YouTube transcript (`/v1/youtube/video/transcript`) | 30 |
| **One run, 1 transcript (the default)** | **about 50 to 170** |
| One run, no transcripts | 20 to 70 |

The Shorts call is 10 credits for the page, plus up to 50 for `include=engagement`, which fills
likes and comments on every row (unfilled rows are refunded). The transcript goes to the
most-viewed pick, so a run costs 100 more when that pick is a TikTok and 30 more when it is a
Short. Remove `include` from `YouTube: top Shorts` to save the engagement credits; Shorts then
rank by views alone, with likes and comments blank.

A weekday schedule is about 22 runs a month: at most about 3,740 credits with one transcript, or
1,540 without. Pro includes 10,000 API credits a month. The free plan's 500 covers at least seven runs
without transcripts. If someone made the same search within the last hour, the shared cache can
answer it for less. Plans are at [insightsocial.app/pricing](https://www.insightsocial.app/pricing).

The model step runs on Gemini 2.5 Flash, and its cost depends on your Google account. In our
runs, the model read 600 to 1,000 words of input plus its instructions, and wrote 1,400 to 1,800
words.

## Setup

1. **Import** [`tiktok-youtube-trend-radar.workflow.json`](tiktok-youtube-trend-radar.workflow.json) into n8n
   (Workflows > Import from File).
2. **InsightSocial key.** Get a key at
   [insightsocial.app/portal/api/keys](https://www.insightsocial.app/portal/api/keys). The free
   plan works. In n8n, create a **Header Auth** credential named `InsightSocial API`: set Name to
   `x-api-key` and Value to your key. Select it on the three HTTP nodes: `TikTok: top this week`,
   `YouTube: top Shorts` and `Transcript`.
3. **Model.** Add a **Google Gemini** credential on `Gemini model`, using a key from
   [Google AI Studio](https://aistudio.google.com/apikey). Any n8n chat model node works in its
   place.
4. **Gmail + Google Sheets.** Connect both. In `Log to Google Sheets`, pick a spreadsheet whose
   first row is `date, rank, platform, author, views, likes, comments, saves, comment_funnel, ad,
   url, caption`.
5. **Your niche.** Edit the `Your niche` node and click **Execute workflow**. Once the brief looks
   right, activate the workflow.

| Setting | Example | What it does |
|---|---|---|
| `business` | A meal-prep delivery service for busy families | Gives the brief an angle for you |
| `niche` | meal prep | The phrase searched on TikTok |
| `hashtag` | mealprep | The YouTube hashtag, without # |
| `markets` | US,GB,CA,AU | Keeps TikToks from these countries |
| `language` | en | Keeps picks in this language when the API reports one; blank keeps all |
| `top_tiktok` / `top_shorts` | 5 / 3 | How many picks per platform |
| `transcripts` | 1 | How many top picks to transcribe, 0 to 3 |
| `email_to` | you@example.com | Who gets the brief |

## Swap in anything

The HTTP nodes call plain REST endpoints that all return the same JSON envelope. To try another
source, change the path in a node, for example:

- `/v1/youtube/shorts/trending`
- `/v1/tiktok/search`
- `/v1/tiktok/search/hashtag`

The full list is at
[`api.insightsocial.app/v1/endpoints`](https://api.insightsocial.app/v1/endpoints), which is free
and needs no key. It shows every path, parameter and price. Docs:
[insightsocial.app/docs](https://www.insightsocial.app/docs).

## Honest caveats

- A run takes about a minute. Most of that is the model.
- Videos with little speech (music over B-roll) come back with transcripts that read as noise.
  The model is told to ignore them, but the transcript is still charged. Lower `transcripts` if
  your niche is mostly visual. A YouTube video with no captions returns no transcript and is not
  charged.
- YouTube reports no save or share counts, so Shorts rank by views alone. TikTok picks carry saves
  too.
- A Short's author may show as the channel's display name rather than its @handle.
- The flags come from simple caption patterns: `Comment "WORD"`, `#ad`, `paid partnership`. A
  funnel phrased another way won't be flagged.
- The model writes ideas, not facts. Every number in the brief comes from the data, and the
  prompt forbids inventing others. Still read the brief before you shoot.

## More workflows

- [n8n-tiktok-youtube-creator-list](https://github.com/insightsocial/n8n-tiktok-youtube-creator-list): TikTok and YouTube creators in your niche, with the public business email from their bio or channel, in Google Sheets.
- [n8n-nodes-insightsocial](https://github.com/insightsocial/n8n-nodes-insightsocial): the InsightSocial community node.

## License

MIT
