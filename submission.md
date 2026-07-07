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

---

## Root Cause Analysis

### Issue #1: My listening streak keeps resetting

**How you reproduced it:**
I hardcoded the day of the week in the streak logic so I could control what "today" was, then
stepped a user through consecutive listens. On non-Sundays the streak incremented as expected, but
when I forced "today" to be a Sunday, a user who had listened the day before had their streak reset
to 1 instead of incrementing. That confirmed the reset only happens on Sundays.

**How you found the root cause:**
I followed the call stack top-down. I started in `app.py` to see how the app and blueprints are
wired, followed the routes down to the services layer, and traced the streak feature to
`streak_service.py`. In `update_listening_streak` I read the branch that handles the "listened
yesterday" case and immediately saw the extra day-of-week check that didn't belong.

**The root cause:**
In `update_listening_streak`, the increment branch was:
`elif days_since_last == 1 and today.weekday() != 6:`. Python's `datetime.weekday()` returns 6 for
Sunday. So when a user listened one day ago (`days_since_last == 1`) *and today was Sunday*, the
condition was False, execution fell through to the `else` branch, and the streak was reset to 1.
A consecutive-day streak has nothing to do with which day of the week it is, so this check was
wrong — it silently broke every streak that carried over into a Sunday.

**Your fix and side-effect check:**
I removed the `and today.weekday() != 6` clause so the branch is simply `elif days_since_last == 1:`,
which increments the streak whenever exactly one day has passed, regardless of weekday. I checked
the other branches still behave correctly: `days_since_last == 0` still returns without change,
`days_since_last == 1` now always increments, and `> 1` still resets to 1. I also confirmed the
first-listen case (`last_listened_at is None`) was untouched.
