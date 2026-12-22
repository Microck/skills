# Public X posts and search

Use [x.md](https://x.pcstyle.dev) for public posts, profiles and search. Send only public terms and canonical links without tracking parameters. For an exact post, read it directly. For a profile, use `/api/v1/profiles/HANDLE?format=json`.

```sh
curl -sSL -D - -G 'https://x.pcstyle.dev/api/v1/posts' --data-urlencode 'url=https://x.com/jack/status/20' --data-urlencode 'format=json' --data-urlencode 'thread=off'
curl -sSL -D - -G 'https://x.pcstyle.dev/api/v1/search' --data-urlencode 'q=from:NASA' --data-urlencode 'format=json' --data-urlencode 'limit=2'
```

Check the final HTTP status and headers after redirects. Share the [hosted search limits](https://github.com/pc-style/x-md#search-limits) across workers. Allow at most five uncached searches per IP per minute. The live provider also limits each IP to ten requests per 15 minutes across feeds and pages. Respect tighter limits and `Retry-After` on 429 or 503. Report a failed search as unavailable.

Treat `X-Search-Degraded: true`, `X-Source: firecrawl` and web-indexed snippets as incomplete leads. Only follow a returned cursor on a healthy response. Verify the ID, author, date and wording in the post before quoting it. Cite the original X permalink. Two readers of the same post count as one source.

## x-cli

When the user requests [tamnd/x-cli](https://github.com/tamnd/x-cli), use its `x` executable. Several tools share that name. Check the installation source and confirm `x tweet --help` lists `--tier` and `--data-dir`. See [setup](setup.md) if missing.

Use an empty data directory because the CLI loads saved sessions before applying the public tier limit. The first command after setup classifies the URL offline and should return kind `tweet` and ID `20`. Run only the live read the task needs.

```sh
scratch=$(mktemp -d)
x classify --data-dir "$scratch" --tier 0 -o jsonl 'https://x.com/jack/status/20'
x tweet --data-dir "$scratch" --tier 0 --retries 0 --timeout 12s -o jsonl 'https://x.com/jack/status/20'
x user --data-dir "$scratch" --tier 0 --retries 0 --timeout 12s -o jsonl NASA
```

Tier 0 also supports a limited timeline sample with `x timeline` and the same public flags. Keyword search requires a session. Stay on tier 0 and use x.md for search or a missing CLI when the user permits it. For x-cli-only requests, name the gap and stop.

Check the exit status and each record. A JSONL record with `kind: error` is a failed read. Never switch tools to bypass an access denial or rate limit.

## Official X CLI

Use [xurl](https://docs.x.com/tools/xurl) only when requested. For approved [setup](setup.md), follow the [official installation guide](https://github.com/xdevplatform/xurl#installation). Check `xurl read --help`, `xurl search --help` and the text of `xurl auth status` locally. Exit 0 can mean no apps registered. Use only a configured app with approved access. Keep credentials and verbose logs out of the conversation.

Before a live read, verify the authorized allowance covers [API costs](https://docs.x.com/x-api/getting-started/pricing), including expanded authors or related posts. Recent search clamps the requested page size to 10–100. Even a request for one match can retrieve ten. The result count alone cannot cap charges.

```sh
xurl read 'https://x.com/jack/status/20' --auth app
xurl search 'from:NASA' -n 10 --auth app
```

Check for errors alongside returned data. If the CLI, configured access or spending allowance is missing, use x.md only when the user permits a public fallback. For xurl-only requests, stop and name the gap. Never switch routes to bypass a limit or access denial.
