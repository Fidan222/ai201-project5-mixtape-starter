# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude a lot on this one, so I want to be honest about how.

For each bug, I'd give Claude what I'd already found — either a failing pytest output or a curl response — and we'd go through the relevant service file together. It would point me at what to look at (like "check what `weekday()` returns for Sunday" or "compare these two functions side by side") but I ran everything myself: the actual pytest commands, the flask shell queries, the curl requests, and I made the file edits by hand.

A couple of specific moments where it actually helped me understand something instead of just handing me the answer:
- For the streak bug, I didn't know off the top of my head that Python's `weekday()` counts Sunday as `6` instead of `0` or `7`. Checking that in a quick shell command is what made the whole bug click.
- For the notification bug, Claude had me literally put `add_to_playlist()` and `rate_song()` side by side, which made it obvious `rate_song()` was just missing a whole block that its sibling function had.

Where I got stuck and had to backtrack: I tried to reproduce the search duplicate bug (Issue #3) and just couldn't, even though the song had 3 tags like it was supposed to and the code has a join that looks like the kind of thing that causes duplicate rows. I didn't force a fix for something I couldn't actually see happen — I documented it as attempted but not reproduced instead.

Also, during the feed bug (Issue #2), I edited the file, ran curl, and got the exact same broken output as before — turned out the Flask dev server doesn't reload on its own unless you run it with `--debug`. I had to restart it manually. Small thing but it threw me for a bit.

I verified everything myself before moving on — ran `pytest tests/ -v` after every fix, used curl to manually check the two bugs that don't have test coverage (#2 and #4), and read every function before trusting a diagnosis of what was wrong with it.

---

## Codebase Map

**Main files:**

- `app.py` — the Flask app factory (`create_app`). Sets up the SQLAlchemy `db` object, registers the 4 blueprints (`songs`, `playlists`, `users`, `feed`), creates the tables on startup.
- `models.py` — all the SQLAlchemy models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus 3 join tables (`friendships`, `song_tags`, `playlist_entries`). `playlist_entries` isn't a plain many-to-many table — it has extra columns (`position`, `added_by`, `added_at`), which ends up mattering a lot for one of the bugs.
- `routes/` — one blueprint per resource (`songs.py`, `playlists.py`, `users.py`, `feed.py`). Every route is basically: parse the request, call one service function, catch `ValueError`, format the response. There's no real logic here.
- `services/` — this is where all the actual logic lives:
  - `streak_service.py` — listening streak increment/reset logic
  - `feed_service.py` — "friends listening now" and the general activity feed
  - `search_service.py` — song search by title/artist
  - `notification_service.py` — creating/reading notifications, and also `rate_song`, which felt a little out of place at first
  - `playlist_service.py` — playlist creation and retrieval
- `seed_data.py` — fills the DB with 5 users, 25 songs (deliberately split into 0-tag / 1-tag / 3+-tag groups), 3 playlists, and listening events at very specific ages. Once I noticed the tag-count split and the different event ages, it was pretty obvious those were built to expose specific bugs.

**Data flow — a friend rates a song and the sharer gets notified:**

`POST /songs/<song_id>/rate` in `routes/songs.py` calls `notification_service.rate_song(user_id, song_id, score)`. That function checks the score is 1-5, looks up the song and the user doing the rating, then either updates an existing `Rating` row or creates a new one (there's a unique constraint on `user_id` + `song_id`, so you can't rate the same song twice — it just overwrites your old rating).

I compared this to `POST /playlists/<id>/songs`, which calls `notification_service.add_to_playlist()`. That function does basically the same lookup/save pattern, but it also calls `create_notification()` at the end to tell the song's original sharer someone added their song. `rate_song()` is doing the same kind of thing (a friend interacting with your song) but doesn't have that last step — which turned out to be Issue #4.

**Pattern I noticed:** routes never contain logic, they just call one service function and format whatever comes back. All the real work — including anything that touches the database — is in `services/`. Once I got that, I stopped even looking at the route files when hunting for root causes.

---

## Bug Reproduction Notes

I read all 5 issues before touching anything and tried to reproduce all of them before writing any fix code.

**Issue #1 — Listening streak keeps resetting.** Ran `pytest tests/ -v`. `test_streak_increments_on_sunday` failed with `assert 1 == 2`. The test simulates listening on Saturday then Sunday (consecutive days) and expects the streak to go 1 → 2, but it stayed at 1. Reproduced.

**Issue #2 — Friends Listening Now shows people from yesterday.** Grabbed kenji's user ID from `flask shell`, hit `curl http://127.0.0.1:5000/feed/858fc55f-913d-4402-80d9-296ee561d11e/listening-now`. The response had nova's `listened_at` at `2026-07-05T01:49:14`, about 2 hours before I made the request, and it was still showing up as "listening now." Reproduced.

**Issue #3 — Same song shows up twice in search.** Confirmed "Crown Heights Anthem" actually has 3 tags via `flask shell` (`['hip-hop', 'rap', 'boom bap']`). Ran `curl "http://127.0.0.1:5000/songs/search?q=Crown"` expecting to see it 3 times — got `count: 1` instead. I genuinely tried to hit this one, using exactly the kind of song the seed data set up to expose it, but it just didn't reproduce for me even though the query code has an unused join that would normally cause exactly this kind of duplication. Not fixing this one — documenting it honestly as attempted but not reproduced, per the assignment's own instructions for this situation.

**Issue #4 — No notification for song ratings.** Checked simone's notifications first (`count: 0`). Rated her song "Crown Heights Anthem" as nova. Got a successful 201 back with the new rating. Checked notifications again — still `count: 0`. Reproduced: the rating clearly worked, but nothing notified her.

**Issue #5 — Last song in playlist never shows up.** Ran `pytest tests/ -v`. `test_playlist_returns_all_songs` failed with `assert 4 == 5`, and `test_playlist_returns_songs_in_order` showed the missing one was specifically Track 5 — the last one in the list, not a random one. Reproduced.

**Bugs I chose to fix:** #1, #2, #4, #5. Couldn't reproduce #3 despite a real attempt, so I left it out rather than "fixing" something I never actually saw break.

---

## Root Cause Analysis

### Issue #1: My listening streak keeps resetting

**How I reproduced it:** Ran `pytest tests/ -v`. `test_streak_increments_on_sunday` failed with `assert 1 == 2` — the test has a user listen Saturday then Sunday (one day apart), expects the streak to go from 1 to 2, but it stayed at 1.

**How I found the root cause:** Went into `services/streak_service.py` and read `update_listening_streak()` line by line since it's the only function touching `listening_streak`. The branches are `if days_since_last == 0`, `elif days_since_last == 1 and today.weekday() != 6`, `else`. That `and today.weekday() != 6` part jumped out — nothing about the streak rules mentions weekdays anywhere, just "consecutive calendar days." Checked in a Python shell that `datetime(2026, 7, 5).weekday()` really does return `6`, confirming it lines up with Sunday.

**The root cause:** Python's `weekday()` returns `6` for Sunday. The increment branch needed both `days_since_last == 1` and `today.weekday() != 6` to be true. On a Sunday, that second condition is always false, so even a perfectly legit consecutive-day listen falls into the `else` branch and resets the streak to 1 instead of bumping it up. There's no reason for that weekday check to exist at all — it just doesn't match the actual streak rule.

**Fix and side-effect check:** Deleted `and today.weekday() != 6`, so it's just `elif days_since_last == 1: user.listening_streak += 1`. Double-checked the other two branches don't touch weekday at all, so they're fine. Ran the full suite — `test_streak_increments_on_sunday` passes now, and the other 4 streak tests still pass too.

---

### Issue #2: Friends Listening Now shows people from yesterday

**How I reproduced it:** Got kenji's user ID from `flask shell`, hit the feed endpoint for him. Nova showed up with a `listened_at` about 2 hours old, still counted as "listening now."

**How I found the root cause:** The query in `get_friends_listening_now()` looked fine on its own — filters by `listened_at >= cutoff`, dedupes per friend, orders by most recent. The actual problem is how `cutoff` gets set: `RECENT_THRESHOLD` was `timedelta(hours=24)`. A whole day counts as "recent" for a feature that's supposed to mean right now.

**The root cause:** `RECENT_THRESHOLD` being 24 hours meant anything from the past full day passed the filter. `seed_data.py`'s comments describe the intended window as "the past 30 minutes," which told me the constant itself — not the query — was wrong.

**Fix and side-effect check:** Changed `RECENT_THRESHOLD` to `timedelta(minutes=30)`. Checked `get_activity_feed()` in the same file — it doesn't use `RECENT_THRESHOLD` at all and its docstring says it's not recency-filtered on purpose, so it's untouched. Had to restart the Flask server since it wasn't hot-reloading, but once I did, curl showed nova's stale entry gone (`count` went from 1 to 0). All 13 tests still pass.

---

### Issue #4: Got notified for playlist adds but not ratings

**How I reproduced it:** Checked simone's notification count (0), rated her song as nova, got a successful response back, checked her notifications again — still 0.

**How I found the root cause:** Put `rate_song()` next to `add_to_playlist()` in `notification_service.py` since they're doing the same kind of thing conceptually. `add_to_playlist()` ends with a check on `shared_by` and a call to `create_notification()`. `rate_song()` just saves the rating and returns — no equivalent block anywhere.

**The root cause:** `rate_song()` never got the notification step that `add_to_playlist()` has. Not a broken condition or a typo — the whole step just isn't there. Two functions doing the same conceptual thing, only one of them actually notifies anybody.

**Fix and side-effect check:** Added the same kind of block to the end of `rate_song()`, after the commit — checks `song.shared_by != user_id`, then calls `create_notification()` with a `song_rated` type. Same guard as the playlist version so you don't get notified about rating your own song. All 13 tests still pass, and I confirmed with curl: rated a song as nova on simone's "Harlem Renaissance," her notification count went from 0 to 1 with the right type and message.

---

### Issue #5: The last song in a playlist never shows up

**How I reproduced it:** Ran `pytest tests/ -v`. `test_playlist_returns_all_songs` failed — got 4 songs back instead of 5. `test_playlist_returns_songs_in_order` showed it was specifically Track 5, the last one, that was missing.

**How I found the root cause:** The query in `get_playlist_songs()` looked completely correct — joins `playlist_entries`, filters by playlist, orders by position. The actual return line was the problem: `return [song.to_dict() for song in songs[:-1]]`. That `[:-1]` slice just chops off the last item of whatever list you give it, no matter what's in it.

**The root cause:** `songs[:-1]` drops the last song every single time, regardless of playlist size or which song happens to be last. That's why the bug is completely consistent instead of random — it's not a timing or data issue, it's a slice that always removes exactly one item from the end.

**Fix and side-effect check:** Changed the return line to just `[song.to_dict() for song in songs]`. Checked the other two functions in the file (`get_playlist()`, `get_user_playlists()`) — neither touches this list, so no impact there. Ran the full suite — both playlist tests pass now, along with the empty-playlist test (makes sense, since `[][:-1]` and `[]` are the same thing, so that edge case was never actually affected by the bug in the first place).


## Commit History

![git log screenshot](./git-log-screenshot.png)