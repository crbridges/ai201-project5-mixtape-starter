# Project 5: Mixtape Bug Hunt — Submission

## AI Usage

I used an AI assistant (Claude Code) throughout this project, mostly for navigation, explanation, and
verification rather than for finding the bugs. Specifically:

- **Codebase map:** I had the AI summarize each service and route file, then I checked those
  summaries against the source before writing the map. This sped up orientation but I confirmed the
  responsibilities and data flows myself.
- **Bug #1 (streak):** I found this one on my own by reading `update_listening_streak` and spotting
  the `today.weekday() != 6` clause. The AI applied the one-line edit and drafted the RCA wording.
- **Bug #2 (feed):** I suspected the 24h `RECENT_THRESHOLD` but wasn't sure it counted as a bug since
  it was behaving as written. The AI helped by pointing me to the comments in `seed_data.py` that
  document the intended behavior ("should appear" vs. "should NOT appear after fix"), which confirmed
  the window was wrong. I chose the replacement value.
- **Bug #3 (search):** I couldn't reproduce the reported duplicates and noticed the search doesn't
  even query by tags. The AI ran the query against the seeded DB and showed that the `outerjoin`
  produces duplicate rows internally, but SQLAlchemy 2.0's entity de-duplication collapses them — so
  the bug doesn't surface. It also showed that the assignment's hint describes a two-query design that
  isn't in this starter. Based on that I decided to skip #3 rather than force it, and did #5 instead.
- **Bug #4 (rating notification):** I diagnosed this myself by comparing `add_to_playlist` (which
  notifies) to `rate_song` (which didn't). The AI adapted the notification block to the right variable
  names, added the guard, and ran a check confirming a notification is now created.
- **Bug #5 (playlist):** I found the `songs[:-1]` slice myself. The AI removed it, verified all
  playlists return the full song count, and helped me write the regression test — including proving it
  fails against the bug and passes after the fix.

**Where I verified or overrode the AI:** I checked every code summary against the actual files, and I
made the calls the AI couldn't — which threshold value to use for #2 and whether to pursue or skip #3.
The most useful lesson was that the AI was reliable for *explaining and testing* code I'd already
found, but the assignment text and starter code didn't fully agree (Issue #3), so I couldn't take the
brief at face value.

---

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

---

### Issue #2: Friends Listening Now shows people from yesterday

**How you reproduced it:**
I hit `GET /feed/<user_id>/listening-now` for a user whose friends have a mix of recent and older
listening events. The feed returned listens from hours ago (2h, 10h, 18h old) alongside the truly
recent ones, so "listening now" was showing people who hadn't listened in a long time. I confirmed
the intended behavior against the seed fixtures in `seed_data.py`, which explicitly plant recent
events (10–20 min ago) labeled "should appear" and older events (2h+) labeled "should NOT appear
after fix."

**How you found the root cause:**
I traced the feed feature from `routes/feed.py` into `feed_service.py::get_friends_listening_now`.
The query itself was correct — it filters `listened_at >= cutoff` and orders newest first. The
suspicious part was the cutoff value, which is built from the module-level constant
`RECENT_THRESHOLD`. Seeing that it was set to `timedelta(hours=24)` — a full day — for a feature
called "listening *now*" is what made me confident this was the cause, not the query.

**The root cause:**
`RECENT_THRESHOLD` was defined as `timedelta(hours=24)`. The feed includes any listening event
within that window (`listened_at >= now - 24h`), so anyone who listened at any point in the previous
day still counted as "listening now." The window was simply too wide for the feature's meaning —
"listening now" should be a short, live window (minutes), not a 24-hour lookback. This is a boundary
value bug: the comparison logic is fine, the threshold constant is wrong.

**Your fix and side-effect check:**
I changed `RECENT_THRESHOLD` from `timedelta(hours=24)` to `timedelta(minutes=30)`, which matches the
"within the past 30 minutes" intent documented in the seed data. This includes the recent seed events
(10–20 min ago) and excludes the older ones (2h+), correctly splitting the two groups. I checked that
`get_activity_feed` in the same file was unaffected — it deliberately does *not* use the threshold
(it returns the most recent N events regardless of age), so tightening the window only changes
"listening now," which is the intended scope.

---

### Issue #4: I got notified when a friend added my song to a playlist but not when they rated it

**How you reproduced it:**
I had one user rate a song shared by a different user (via `rate_song` / `POST /songs/<id>/rate`),
then checked the sharer's notifications. A `song_added_to_playlist` notification is created when a
friend adds your song to a playlist, but rating a song produced no notification at all — the sharer's
notification list stayed empty after the rating.

**How you found the root cause:**
I compared the two interaction handlers in `notification_service.py` side by side. `add_to_playlist`
ends with an `if song.shared_by != added_by_user_id:` block that calls `create_notification`.
`rate_song` does all the rating work — validates the score, upserts the `Rating`, commits — and then
just returns the rating. There was no `create_notification` call anywhere in it. The missing block,
not a broken one, was the root cause.

**The root cause:**
`rate_song` never notified the song's original sharer. The notification pattern used everywhere else
(load the actor, check `song.shared_by != actor_id`, call `create_notification`) was simply absent
from the rating path. So ratings were saved correctly but silently — the sharer was never told. This
is a missing-step / architectural bug, not a typo: the rating logic itself worked fine.

**Your fix and side-effect check:**
I added the same notification block to `rate_song`, adapted to its variable names (`user_id` and
`rater` instead of `added_by_user_id` and `adder`), with `notification_type="song_rated"` and a body
naming the rater, song, and score. I placed it after the commit so a notification is only sent once
the rating is persisted, and guarded it with `if song.shared_by != user_id:` so you don't get
notified for rating your own song — matching how `add_to_playlist` behaves. I verified a rating by a
different user now creates exactly one `song_rated` notification for the sharer, and confirmed the
existing rating behavior (score validation, updating an existing rating) was unchanged.

---

### Issue #5: The last song in a playlist never shows up

**How you reproduced it:**
I called `get_playlist_songs` (`GET /playlists/<id>/songs`) for playlists that have several songs and
compared the returned count to the number of rows in `playlist_entries` for that playlist. Every
playlist returned exactly one fewer song than it actually had, and the missing one was always the
last in position order.

**How you found the root cause:**
I opened `playlist_service.py::get_playlist_songs`. The query was correct — it joins
`playlist_entries`, filters by playlist, and orders by `position` ascending. The problem was on the
return line: `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice jumped out
immediately, and the function's own docstring ("returns all songs in the playlist") contradicted it.

**The root cause:**
The return statement sliced the ordered song list with `songs[:-1]`, which returns every element
*except the last one*. Because the list was ordered by `position` ascending, the dropped element was
always the song in the highest position — the last song in the playlist. The query fetched all songs
correctly; the slice threw one away right before returning.

**Your fix and side-effect check:**
I removed the `[:-1]` slice so the return is `[song.to_dict() for song in songs]`, returning every
song the query found. I verified against all three seeded playlists that the returned count now
matches the number of `playlist_entries` rows exactly (7 = 7 for each), and confirmed ordering is
still ascending by position since the query's `order_by` was untouched. An empty playlist correctly
returns `[]` (slicing was the only thing removed).

**Regression test:**
I added `test_playlist_includes_last_positioned_song` in `tests/test_playlists.py`. It builds a
playlist with songs at positions 1–5 and asserts that the last-positioned song (`Track 5`) is present
and is last in the returned list. I confirmed it fails against the original `songs[:-1]` slice
(`assert 'Track 5' in [...]` fails because only Tracks 1–4 come back) and passes once the slice is
removed — so it would have caught this bug before it shipped.
