# Project 5: Mixtape Bug Hunt — Submission

## Codebase Map

### Main files

- **`app.py`** — Flask app factory. Sets up the SQLite DB and registers the four route blueprints (`/songs`, `/playlists`, `/users`, `/feed`).
- **`models.py`** — SQLAlchemy models: User, Song, ListeningEvent, Rating, Playlist, Notification, plus join tables for friendships, song tags, and playlist entries. All IDs are UUID strings.
- **`routes/`** — One file per feature area. Routes just parse the request, call a service, and return JSON. No logic here.
- **`services/`** — All the business logic (streaks, feed, search, notifications, playlists). The bugs live here.
- **`seed_data.py`** — Fills the DB with test data (users, songs, playlists, listening events).
- **`tests/`** — pytest tests for streaks, search, and playlists.

### Data flow (adding a song to a playlist → notification)

`POST /playlists/<id>/songs` → `routes/playlists.py` → `notification_service.add_to_playlist()`.
That function adds the song to the playlist, then, if the person adding it isn't the one who
originally shared the song, calls `create_notification()` to notify the original sharer.

### Patterns

- Routes never contain logic — they always delegate to a service function.
- Services raise `ValueError` for "not found" / bad input, and routes turn that into a 404 or 400.
- Every model has a `to_dict()` used to build JSON responses.
