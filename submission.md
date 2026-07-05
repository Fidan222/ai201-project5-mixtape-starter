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