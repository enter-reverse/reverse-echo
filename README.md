# Echo

Reverse's own comment auto-responder for Instagram (@enter.reverse), in place of ManyChat.

When someone comments a keyword on a post or reel, Echo:

1. sends them the set DM for that keyword, and
2. replies under their comment ("Sent you a DM!").

Today there is one keyword, **TRIAL**, which sends the trial pass message with the `/gift` link.

## Change or add a reply

Everything it says lives in [`rules.json`](rules.json). Each rule is one keyword set and its replies:

```json
{
  "name": "trial",
  "keywords": ["trial"],
  "dm": "The message they get in their DMs.",
  "publicReplies": ["Sent you a DM!", "Check your DMs!"],
  "fallbackReply": "Posted instead when Instagram won't let us DM them."
}
```

- `keywords` match only when the comment is the keyword and nothing else, in any case, with any punctuation or emoji around it. "TRIAL", "trial", "Trial!!" and "trial 🙏" match. "trial please" and "can I get the trial?" do not, so people using the word in a sentence aren't messaged.
- Add `"match": "contains"` to a rule to match the keyword anywhere in a sentence instead.
- `publicReplies` are rotated so the same line isn't posted under every comment.
- To add a keyword (say, FLOAT), copy the block, change the five fields, and commit. Rules are checked in order and the first match wins.
- `npm run check` validates the file. A broken edit stops the run before anything is sent.

## How it works

Every minute Echo reads the comments on the 20 most recent posts and answers any that match a rule. There is no database. Two checks stop anyone being messaged twice:

1. **Our reply under the comment.** A comment that already has a reply from @enter.reverse is done. Instagram lists replies alongside comments and marks the ones the account wrote itself (a `user` field instead of `from`), so Echo knows which replies are ours. If a reply's author can't be resolved at all, it counts as ours and nothing is sent.
2. **The DM thread.** Before any DM, Echo reads the recent messages with that person. If we have already sent them this rule's message, whether by Echo, by hand or by the CX auto-reply, they get nothing more: no DM and no public reply. "This rule's message" means a message containing the first link in the rule's `dm` (or the rule's `sentMarker`, if set).

If either check can't be answered for certain, Echo sends nothing and tries again on the next run.

| Case | What happens |
|---|---|
| New TRIAL comment, never messaged | DM, then a public reply from `publicReplies` |
| Comment already has our reply | Skipped |
| Person already got this DM | Skipped: no DM, no public reply |
| Instagram won't deliver the DM (e.g. the person blocks message requests) | `fallbackReply` is posted instead |
| Rate limit, Instagram outage, or DM history unreadable | Nothing is sent; the next run tries again |
| Same person comments twice in one run | One DM, a public reply on each |
| Comment older than 7 days | Skipped (Instagram's limit for a DM to a commenter) |
| Comment older than `IGNORE_BEFORE` (optional) | Skipped |
| Access token rejected | The run stops and fails loudly |

Logs are public because the repo is public, so usernames are masked (`@ab…`) and message text is never logged.

## Run it

```sh
npm test                                   # 36 tests, no network
IG_ACCESS_TOKEN=... npm run dry-run        # shows what it would send, sends nothing
IG_ACCESS_TOKEN=... npm start              # sends
```

Settings (environment): `IG_ACCESS_TOKEN` (required), `DRY_RUN`, `DIAGNOSE`, `HISTORY_CHECK`, `IGNORE_BEFORE` (ISO time), `MEDIA_LIMIT` (25), `MAX_ACTIONS` (40 per run), `IG_API_VERSION` (v25.0).

## Set-up (done 21 Nov 2026)

- **Meta app:** "Reverse Marketing" (app ID 2021787335883788), use case "Manage messaging & content on Instagram", API setup with Instagram login, with `instagram_business_basic`, `instagram_business_manage_comments` and `instagram_business_manage_messages`. @enter.reverse is added as an Instagram Tester.
- **Token:** generated on that page for @enter.reverse and stored as the `IG_ACCESS_TOKEN` Actions secret in this repo.

**The token lasts 60 days (until about 20 Jan 2027).** Before then, generate a new one on the same Meta page and update the secret; automatic refresh is not built. Meta now labels Instagram login "legacy" and recommends "Unified login", whose system-user token does not expire. Moving Echo to it is the planned fix.

## Where it runs

On Cloudflare Workers (`worker/`), started every minute by Cloudflare's timer, so a DM goes out within about a minute of the comment. `deploy-worker.yml` deploys it whenever the Worker or the code it uses changes on main, and copies `IG_ACCESS_TOKEN` from this repo's Actions secrets into the Worker. The only Cloudflare secret here is `CLOUDFLARE_API_TOKEN`; the account id is in `worker/wrangler.toml`.

- **See what it is doing:** Actions → worker-logs → Run workflow, or the Worker's Logs tab in the Cloudflare dashboard.
- **Pause it:** set `DRY_RUN = "1"` in `worker/wrangler.toml` and merge; it keeps running but sends nothing.
- **Run a pass by hand:** Actions → reply → Run workflow (dry-run tick box, diagnose option). GitHub's own schedule was removed: it never fired on this repo, and two timers must never both send.

The free Cloudflare plan allows 50 outgoing calls per run, so each pass is capped (20 posts, 6 DM-thread reads, 5 sends); anything over that is handled a minute later.

## The CX watcher (`cx-worker/`)

**Since 2 Dec 2026 it writes to no customer** (Elijah: Zoey replies to everything in Chatwoot; Cloudflare only DMs people who comment TRIAL, which is Echo above). `AUTO_REPLY`, `ALERTS` and the pass counter (`PASS_ALERT_CONV`) are off in `cx-worker/wrangler.toml`. What still runs: the Shopify `paid` labels, lead forms into Loops, the token reminder and the staff Telegram bot. The sections below describe each part as built.

A second Worker that does the two things in customer chats that are pure templates, around the clock. It is a port of the watcher that ran inside the CX chat (`cx-watch/`), and its tests check every template against that script's own output.

- **Auto-replies (live).** A message that is just "TRIAL", or a claim from the website's WhatsApp button (HBOT, Red Light, Contrast, Dry Float, Duo), gets its reply within about a minute, but only in a conversation we have never written in, and only if the message is under 15 minutes old. This Worker is the only sender of these replies: the watcher in the CX chat stopped sending them on 22 Nov 2026, so the two automations don't overlap. It still looks once more right before sending, in case a person replied in that minute.
- **Day-1 follow-up** (`FOLLOWUPS = "on"`, switched on 22 Nov 2026 after a real Shopify order was seen labelled `paid`). A WhatsApp claimer who has gone quiet gets the approved line about 20 hours in, before WhatsApp's 24-hour window closes. It only sends between 9am and 9pm Singapore time: someone who claimed in the small hours gets it that evening instead of in the night. Skipped if they wrote last, if we already followed up, or if the conversation is labelled `paid`, `no-followup` or `duo`.

- **Days 3 and 5** (off until `FOLLOWUP_DAY3` / `FOLLOWUP_DAY5` are `"on"`). After 24 hours WhatsApp only delivers Meta-approved templates, so these are two templates on the CX number: `claim_followup_day3` (an invite to come and see the space) and `claim_followup_day5` (a last note). Each goes once, in the day after it falls due, between 10am and 8pm Singapore time, to a WhatsApp claimer who has been quiet for a day. Skipped if they wrote last, if we wrote in the last 20 hours, if the chat is labelled `paid` or `no-followup`, or if there is no usable first name; Duo claimers get day 3 only. Meta charges for each template sent.

- **Alerts** (`ALERTS = "on"`). It WhatsApps the owner, in his own chat with the CX line (`ALERT_CONVERSATION`), when a customer is still unanswered at 20 minutes (a safety net: the CX chat answers within minutes, so there is no 10-minute ping since 22 Nov 2026; a sign-off like "thank you" never starts the clock), and when a TRIAL or claim message got no auto-reply within 5 minutes. Each alert quotes the customer and links to the chat, and goes once. WhatsApp only delivers it if the owner messaged that number in the last 24 hours; otherwise the Worker's log shows `ALERT NOT DELIVERED`. It does not check whether the same person was answered on another channel.

- **Reminders.** From 10 days before Echo's Instagram token runs out (`IG_TOKEN_EXPIRES`), it WhatsApps the team (`REMINDER_CONVERSATIONS`) every day at 10:00am until the date is moved on. If a person's 24-hour WhatsApp window is closed, the reminder is left as a private note in their chat and the log shows a warning.

It keeps no database. Chatwoot labels are the record: `claim`, `trial`, `duo` say what a conversation is, `fu1`, `fu3` and `fu5` that each follow-up went, and a person can add `paid` or `no-followup` to stop it. Everything that needs judgment (drafting replies, the CX Board) stays with the CX chat.

- **Paid labels from Shopify.** Shopify's "Order payment" webhook posts to this Worker at `/shopify`. The Worker checks the signature against `SHOPIFY_WEBHOOK_SECRET`, finds the buyer's Chatwoot contacts by exact email or by the last 8 digits of their phone, and labels their conversations `paid`. A buyer who paid with a different phone and email from the one they chatted on is not matched; label those by hand.

- **Pass counter.** On the same Shopify notification, a paid pass order (sku 100116) WhatsApps Elijah from Zoey's number with the new total and a short journey: where they claimed, where they came to checkout from, their chat (messages, first question, our follow-ups) and how long from first contact to paying, saying plainly what couldn't be traced. All-Access counts 1, Duo 2; Red Light monthly and team tests count nothing. There is no database: the total is read back from the last "Total: N" in his chat (`PASS_ALERT_CONV`), starting from `PASS_BASE_TOTAL` (61 on 22 Nov 2026). WhatsApp only lets us write within 24 hours of his last message there; outside that, the message is left as a private note in that chat instead (it still carries the total). Studio sales rung up in Mindbody don't reach Shopify, so the CX chat adds those. Set `PASS_ALERT_CONV = ""` to switch it off.

It uses the `CHATWOOT_TOKEN` and `CHATWOOT_ACCOUNT_ID` Actions secrets, copied into the Worker on every deploy. To pause it, set `DRY_RUN = "1"` in `cx-worker/wrangler.toml` and merge. Turn `FOLLOWUPS` on only once paying customers are reliably being labelled `paid`.

## What would stop it

| Cause | What you'd see | Fix |
|---|---|---|
| Token expired (about 20 Jan 2027) or revoked | Every run fails with "Instagram rejected the access token" | Generate a new token on the Meta page, update the `IG_ACCESS_TOKEN` secret |
| Cloudflare token revoked or account closed | deploy-worker fails; the Worker stops updating or running | Create a new token (Edit Cloudflare Workers), update `CLOUDFLARE_API_TOKEN` |
| @enter.reverse removed as Instagram Tester, or a permission removed from the Meta app | Runs fail or warn on every comment | Restore the role or permission, generate a new token |
| Meta retires "Instagram login" (it is already labelled legacy) | Runs start failing | Move Echo to Unified login |
| A broken edit to `rules.json` | Run fails at "Check rules.json", nothing is sent | Fix the file; `npm run check` validates it |

Nothing alerts anyone when runs fail. Check the Actions tab, or set up a daily check.

## Limits

- **About a minute, not instant.** Instagram only pushes comments to apps that have passed App Review (Advanced Access). Until then Echo checks every minute.
- **Instagram only.** TikTok has no API for replying to comments.
- **Replies inside threads.** A "TRIAL" written as a reply under someone else's comment should also get the DM, since Instagram lists replies alongside comments, but this has not been seen on the live account yet.
- **One-word comments only.** "trial please" or "TRIAL @friend" gets nothing. That is deliberate (see `match` above), but it does mean near-misses are left for a person to answer.
- **DM history goes back 20 messages.** Instagram only lets Echo read the 20 most recent messages in a thread. Someone who got the link, then exchanged more than 20 messages with us, then commented TRIAL again would be sent it again.
- **Big reels.** Echo reads up to 1,000 comments per post per run, newest first, stopping at the 7-day mark.
- **Organic posts only.** Comments on ads that aren't also on the profile grid are not in the list Echo reads.
- **Reading is proven on the live account; sending is not yet.** Dry runs on 21 Nov 2026 read comments, replies and DM threads correctly. The first real DM and public reply will be the test of the two sending calls.
