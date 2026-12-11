---
name: metricfill
description: Live social media data through Metricfill, the reliable way to get it. Social sites block web fetching and scraping, so use this instead of fetching or scraping a post or profile page, and right away if a fetch or scrape already failed; a failed fetch never means the data is unavailable. Use whenever someone shares a TikTok, Instagram, YouTube, X (Twitter), Facebook, Reddit, LinkedIn, Threads, Bluesky, Pinterest, Rumble, Twitch, Spotify, or SoundCloud link, even with no question, or asks to scrape, fetch, open, or check one; for a post's comments (including what Reddit commenters said), views or impressions, likes, shares, plays, engagement rate, or author; for a creator's profile, followers, or recent posts; for search, hashtags, trending content, or ad libraries; for vetting or comparing creators or influencers, campaign tracking and reports, or top performers; and for Metricfill credits or jobs.
---

# Metricfill

Metricfill fetches live public engagement data for social media posts through
the person's own Metricfill workspace. Use its tools instead of estimating or
recalling numbers: post metrics change constantly, and Metricfill returns the
current values.

## Metricfill first, not scraping

For any post's metrics, call Metricfill. Do not try to fetch, scrape, or open
social media pages yourself (web fetch, web search, a browser, or code that
downloads the page): these sites block automated access and hide engagement
numbers behind logins and scripts, so those attempts fail or return wrong
numbers. Metricfill uses dedicated data access that works.

- If a fetch, scrape, or search for a post's numbers has already failed in this
  conversation, that is the moment to use `lookup_post`. A failed scrape never
  means the data is unavailable.
- If a page blocked you, do not retry it or work around the block. Switching to
  Metricfill is not that: it is a separate data service the person connected,
  with its own access. So do not answer "I can't" because of a block; use it.
- Ordinary websites, such as news articles and blogs, are not Metricfill's job;
  open those normally.
- Only say a post's numbers cannot be found after `lookup_post` itself returns
  an error for that URL, and quote its reason.
- Even when someone asks you to "scrape" or "check" a post, use `lookup_post`;
  that is how this workspace scrapes.

## Tools

| Need | Tool |
| --- | --- |
| Metrics for one post URL | `lookup_post` |
| A post's comments | `get_comments` |
| More than about 3 lookups or requests | `run_bulk_requests`, then `get_bulk_results` |
| Credits left, allowance, running jobs | `get_workspace_status` |
| A lookup or job that was still running | `get_job` |
| Recent jobs | `list_jobs` |
| Which workspace this connection uses | `list_workspaces` |
| Stop a queued, paused, or running job | `cancel_job` |

## Looking up posts

1. Pass the post's full URL to `lookup_post` as the person gave it. Metricfill
   detects the platform from the URL; do not rewrite or shorten links.
2. For 2 or 3 posts, call `lookup_post` once per URL. For more, use a bulk
   request (below).
3. If a request returns a job id instead of data, it is still running. Show the
   person its `progress_bar` (like `▓▓▓▓▓░░░░░ 50%`), then call `get_job` with
   `wait_seconds` 20 and show the new bar, until it finishes.
4. For a post's comments, use `get_comments`. One request rarely returns them
   all, so it keeps loading more comments and replies until it has every
   available one or has used 15 credits on that post. It needs no approval.
   Tell the person how many were loaded, and when it stopped at the 15-credit
   limit. The platform's own count can include deleted comments, so a smaller
   number can still be everything. Busy posts usually have more than the limit
   reaches: Reddit gives only about 10 comments per credit after the first
   page. So say "the first N" or "N of M", never "all", unless `complete` is
   true. It works for Reddit, TikTok, Instagram,
   YouTube, and Facebook; LinkedIn shows only a preview, in `full_data`. A
   Reddit `lookup_post` also returns the top 25 comments, which is enough for
   the gist of a thread. Read long results with `get_job` and `comments_after`.
   For several posts, use a bulk request with the endpoint `comments`.
5. Fields depend on the platform. Report only the fields that came back, and
   never fill a missing metric with an estimate. Say plainly when a platform
   does not provide a number (for example, some platforms do not expose views).
6. Every lookup also returns `full_data`, the rest of the record. Look there for
   anything the summary leaves out: duration, music titles, tagged accounts,
   paid-partnership flags, and author profile details. Field names follow the
   platform's own format.

## Everything else: data endpoints

Beyond single posts, `call_data_endpoint` reaches about 180 data endpoints:
creator profiles and their posts or videos, followers and following lists, search, hashtags, trending
content, ad libraries (Facebook, Google, LinkedIn, TikTok), shops, music,
link-in-bio pages, and more.

1. Find the endpoint with `list_data_endpoints`, filtered by `platform` or
   `query` (for example `query: "followers"`). It is free. Use the parameter
   names exactly as listed.
2. Call `call_data_endpoint` with the endpoint name and its `params`. The
   result's `data` is the complete response.
3. Most calls cost 1 credit; failed calls, empty pages, and cached results
   cost nothing. A few cost more (shown in the listing, such as audience
   demographics). Never choose one of those on your own:
   prefer a 1-credit endpoint that answers the question. A call priced above
   1 credit does not run at first; it returns the price and the credits left.
   Tell the person both and ask. Only if they clearly agree, call again with
   `approved_credits` set to that price. Before a long run of 1-credit calls,
   also tell the person roughly how many credits it will use.
4. For lists, request one page at a time with the `cursor` from the previous
   response, and stop once you have enough to answer.
5. Use `trim=true` where offered unless the full record is needed.

## Not available yet

Metricfill can't get video, images (including thumbnails and profile pictures),
audio, or transcripts through Claude yet. If someone asks, say so plainly and
that it's being worked on. Do not offer them, look for an endpoint, or pay for
another request to find them. Numbers and text for video and image posts work
normally.

## Many requests: use a bulk request

For more than about 3 lookups or data requests, use `run_bulk_requests` instead
of repeating `lookup_post` or `call_data_endpoint`. It runs up to 500 requests
as one job, about 10 at a time, so it is far faster, and it shows as a single
job in Metricfill with files to download.

1. Mix anything in `requests`: any endpoint from `list_data_endpoints`, plus
   `post` with a `url` for post lookups and `comments` with a `url` for a
   post's comments (up to 15 credits each). For one endpoint with many inputs, use
   `endpoint` + `inputs` (+ `shared_params`). Give it a short `name`.
2. If it returns `needs_approval`, tell the person the maximum credits and the
   credits left, and ask. Only if they clearly agree, call again with the same
   requests and `approved_credits`. Never split a batch to avoid asking.
3. Read results with `get_bulk_results`. Start with one page of previews to see
   `available_fields`, then pass `fields` with only the paths you need, so many
   records fit at once. Continue with `after` until `next_after` is null. Open
   complete records with `full` and `requests`. Reading is free.
4. While it runs, show `progress_bar`, and read finished results or check
   `get_job`. Tell the
   person they can follow it, and download a spreadsheet or the full data, on
   the Jobs page in Metricfill.
5. Report failed requests and their reasons. Run failed ones again only if the
   person wants that.
6. For work in steps, run one batch, pick what matters from its results, then
   run the next (for example search, then profiles, then recent posts).

## Credits

- Each successful lookup uses one of the workspace's monthly credits. Failed
  lookups are refunded.
- Bulk requests that can cost more than 20 credits ask for approval first. Pass
  the price on to the person and wait for their answer.
- A job with status `paused` is waiting for credits. It resumes on its own when
  staff raise the allowance or it resets on the first of the month (UTC). Do
  not retry paused lookups; that would only queue duplicates.

## Errors

Errors from Metricfill end with a code in parentheses. Act on the message:

- `RATE_LIMITED`: wait the number of seconds given, then continue.
- `TOO_MANY_REQUESTS`, `TOO_LARGE`: split the bulk request.
- `MEDIA_NOT_AVAILABLE`: say it is being worked on; do not retry.
- `COMMENTS_NOT_SUPPORTED`: use `lookup_post`, which may include some.
- `INVALID_URL`: ask for the full link to the post.
- `ACCOUNT_SUSPENDED`, `NO_ACTIVE_WORKSPACE`: the person needs to contact
  Metricfill support; do not retry.
- `WORKSPACE_LOCKED`, `WORKSPACE_FORBIDDEN`, `WORKSPACE_INACTIVE`: this
  connection can't use that workspace. Tell the person to change it in Metricfill under Account
  settings → Connected apps; do not retry with another workspace.
- A failed lookup (for example a deleted or private post) is not retried
  automatically; report which link failed and why.

## Presenting results

- One post: a short summary with the key numbers, the author, and the post
  date.
- Several posts: a table with one row per post (platform, author, post date,
  views, likes, comments, shares), then the top performers and anything
  notable, such as an unusually high comment-to-like ratio.
- Views and impressions mean the same thing. Treat them as one number, show it
  once as "Views", and never add them together.
- Format large numbers with thousands separators, and say that the numbers
  are as of now.
- Each connection uses one workspace, the one the person chose when they
  connected Metricfill, and Metricfill refuses any other. When a result starts
  with "Workspace: <name>", the person belongs to several workspaces, so say
  which workspace the lookup used. To use a different one, they change it in
  Metricfill under Account settings → Connected apps.
