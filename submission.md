# Mixtape Bug Hunt — Submission

## Codebase Map

**Main files:**

- `app.py` — Flask app factory (`create_app`). Sets up the SQLAlchemy `db` object, registers 4 blueprints (`songs`, `playlists`, `users`, `feed`), and creates tables on startup.
- `models.py` — All SQLAlchemy models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus 3 association tables (`friendships`, `song_tags`, `playlist_entries`). `playlist_entries` is notable — it's not a plain many-to-many table, it carries extra columns (`position`, `added_by`, `added_at`), which is why playlist ordering matters later.
- `routes/` — one blueprint per resource (`songs.py`, `playlists.py`, `users.py`, `feed.py`). Every route does request parsing + a try/except around a service call + response formatting. No business logic lives here.
- `services/` — all business logic lives here, one file per feature area:
  - `streak_service.py` — listening streak increment/reset logic
  - `feed_service.py` — "friends listening now" and general activity feed
  - `search_service.py` — song search by title/artist
  - `notification_service.py` — creating/reading notifications, plus (a little oddly) `rate_song`
  - `playlist_service.py` — playlist creation and retrieval
- `seed_data.py` — populates the DB with 5 users, 25 songs (split into 0-tag / 1-tag / 3+-tag groups), 3 playlists, and listening events at specific ages.

**Data flow — a friend rates a song and the sharer gets notified:**

`POST /songs/<song_id>/rate` (`routes/songs.py::rate`) reads `user_id` and `score` from the JSON body, then calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score, looks up the `Song` and the rating `User`, upserts a `Rating` row (one rating per user per song, enforced by a unique constraint on `(user_id, song_id)`), and commits.

Compare to `POST /playlists/<id>/songs` (`routes/playlists.py::add_song`) → `notification_service.add_to_playlist()`, which does the same lookup/validate/commit pattern but also calls `create_notification()` for the song's original sharer afterward.

**Pattern I noticed:** every route function is a thin wrapper — parse input, call one service function, catch `ValueError`, format response. All the actual logic lives in `services/`.

---

## Bug Reproduction Notes

Read all 5 issue descriptions before starting. Attempted to reproduce all 5 before changing any code.

**Issue #1 — Listening streak keeps resetting.** Ran `pytest tests/ -v`. `test_streak_increments_on_sunday` failed: `assert 1 == 2`. The test simulates a user listening on Saturday, then Sunday (consecutive days) — the streak should increment from 1 to 2, but it stayed at 1. Confirmed reproduced.

**Issue #2 — Friends Listening Now shows people from yesterday.** Got kenji's user ID via `flask shell` (`858fc55f-913d-4402-80d9-296ee561d11e`), then ran `curl http://127.0.0.1:5000/feed/858fc55f-913d-4402-80d9-296ee561d11e/listening-now`. Response showed nova's `listened_at` as `2026-07-05T01:49:14`, roughly 2 hours before the request was made, still returned as part of "listening now." Confirmed reproduced.

**Issue #3 — Same song shows up twice in search.** Checked "Crown Heights Anthem" in `flask shell` — confirmed it has 3 tags (`['hip-hop', 'rap', 'boom bap']`). Ran `curl "http://127.0.0.1:5000/songs/search?q=Crown"` expecting duplicate rows — got `count: 1` instead. Attempted a genuine reproduction using the exact conditions the seed data sets up for this issue (a multi-tag song), but could not reproduce it in my environment despite the search query code containing an unused join on `song_tags` that would typically cause this kind of row duplication. Not fixing this one — documenting as attempted but not reproduced.

**Issue #4 — No notification for song ratings.** Checked simone's notifications: `curl http://127.0.0.1:5000/users/f86bb8df-de73-4c7d-998e-a2ab406ec953/notifications` → `count: 0`. Rated her song "Crown Heights Anthem" as nova: `curl -X POST http://127.0.0.1:5000/songs/cd82e02c-2be1-4a7f-a961-6b89267d3b76/rate -d '{"user_id": "0dc9d246-0627-4d36-bf54-6191b0bd3514", "score": 5}'` — got a successful 201 response with the new rating. Checked notifications again — still `count: 0`. Confirmed reproduced: rating succeeds but no notification is created for the song's sharer.

**Issue #5 — Last song in playlist never shows up.** Ran `pytest tests/ -v`. `test_playlist_returns_all_songs` failed: `assert 4 == 5`. `test_playlist_returns_songs_in_order` showed the same playlist missing "Track 5" specifically, from the end of the list. Confirmed reproduced.

**Bugs chosen to fix:** #1, #2, #4, #5 (four of the five — Issue #3 could not be reproduced despite a genuine attempt, per the assignment's guidance to try a different issue if reproduction fails).