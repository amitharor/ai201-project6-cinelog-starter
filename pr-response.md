# PR Response Doc: CineLog Watchlist Feature

This document records how I worked through the six review comments from `@dev-lead`,
the rebase onto the refactored `main`, and the stretch work I added on top. Each entry
covers what I changed and why, not just the change itself.

## AI Usage

I used an AI assistant in three narrow ways, all verified against the actual code:

1. Orientation. Before reading the review comments I had the assistant summarize
   `models.py`, `services/collection_service.py`, and `tests/test_collection.py` so I
   could see the existing patterns (the `verb_to_noun` naming, the
   check existing then raise deduplication style, the in memory sqlite fixtures). I
   confirmed every summary against the files themselves before trusting it.
2. Commit hygiene. After rewriting the history I had the assistant sanity check my
   `git log --oneline` against the Conventional Commits spec and the project's
   `CONTRIBUTING.md`, looking for bundled changes or non conventional prefixes. I read
   the spec myself and made the final call on each message.
3. Stress testing the two design arguments. For Comment 4 and Comment 5 I wrote my
   position first, then asked the assistant what counterargument a careful reviewer
   would raise. For Comment 5 it pushed the maintainer's line harder ("a watchlist is
   still a feed, recency still wins"), which is exactly the objection I answer below by
   separating a backlog of intent from a history log. The positions and the reasoning
   are mine; the assistant only played devil's advocate so I could tighten the argument.

The design decisions in Comments 4 and 5 are my own. I did not ask AI to make them.

## Comment 1: Rename `save_to_watchlist` to `add_to_watchlist`

**What I did:** Renamed the service function in `services/watchlist_service.py` from
`save_to_watchlist` to `add_to_watchlist` so it matches the `verb_to_noun` convention
the rest of the service layer uses (`add_to_collection`, `remove_from_collection`,
`get_collection`).

**Where I found the call sites and how I confirmed none were missed:** I ran a project
wide search, `grep -rn "save_to_watchlist" --include="*.py" .`, which surfaced exactly
two references: the definition in `services/watchlist_service.py` and one call in
`routes/watchlist/watchlist.py` (both the import and the call expression). I updated the
import and the call, then reran the same grep and it returned nothing, which confirms
there are no stragglers anywhere in the tree, including tests. I also imported the app
(`from app import create_app; create_app()`) to make sure no stale reference broke at
import time.

## Comment 2: Add deduplication to `add_to_watchlist`

**What I did:** I followed the existing `add_to_collection` pattern in
`services/collection_service.py`. Before creating a new entry, `add_to_watchlist` now
queries for an existing `WatchlistEntry` with the same `user_id` and `film_id`:

```python
existing = WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()
if existing:
    raise AlreadyInWatchlistError(
        f"Film '{film_id}' is already on this user's watchlist"
    )
```

If a duplicate is found it raises `AlreadyInWatchlistError` (a new exception modeled on
`AlreadyInCollectionError`) instead of silently writing a second row. The add route
catches it and returns HTTP 409, mirroring how the collection route handles its
duplicate case. I also added a database level `UniqueConstraint` on
`(user_id, film_id)` to `WatchlistEntry`, matching the constraint already on
`CollectionEntry`, so the invariant holds even if a future caller bypasses the service.

**How I verified it and the pattern I copied:** I read `add_to_collection` first to see
how the codebase already solves this. It does the same lookup and raises
`AlreadyInCollectionError`, and `CollectionEntry` carries a matching unique constraint,
so I deliberately reused that shape rather than inventing my own. I verified the
behavior with a test (`test_add_to_watchlist_duplicate_raises`) that adds the same film
twice, asserts the second call raises, and asserts only one row exists afterward.

## Comment 3: Missing test for `add_to_watchlist`

**What I did:** I created `tests/test_watchlist.py` and copied the fixture structure
from `tests/test_collection.py` (the `app`, `sample_user`, and `sample_film` fixtures
over an in memory sqlite database). The required test,
`test_add_to_watchlist_nonexistent_film_raises`, is the watchlist equivalent of
`test_add_to_collection_nonexistent_film_raises`: it calls `add_to_watchlist` with a
`film_id` that does not exist in the database and asserts it raises `FilmNotFoundError`.

**What the test checks and what it is modeled after:** It targets the nonexistent
`film_id` case specifically, so that adding an unknown film fails cleanly with a domain
exception rather than a database integrity error. I modeled it line for line on
`test_add_to_collection_nonexistent_film_raises`, including using a zeroed UUID as the
fake id, since film ids are UUIDs after the `main` refactor. I ran
`pytest tests/test_watchlist.py -v` and then the full suite; all tests pass.

## Comment 4: Default visibility (`public=True`)

**My position:** Keep the default `public=True`.

**Reasoning:** CineLog is a community film tracking app, and a watchlist is the most
social surface it has. A watchlist is a statement of intent ("films I want to watch"),
not a record of behavior. That is low sensitivity information, and it is exactly the
signal the community is built to share: it feeds discovery, lets people find others with
overlapping taste, and gives the platform something to recommend against. Defaulting to
public means a new user gets that community value the moment they save their first film,
without having to find and flip a setting they may not know exists. The whole reason the
app stores a `public` flag at all is to participate in a shared space; defaulting it off
would quietly opt every user out of the feature's main purpose.

**Tradeoff acknowledged:** A private default optimizes for privacy by default and least
surprise, which is the right call when the data is sensitive or when broadcasting it
could embarrass or expose someone. I take that seriously, and it is why the collection
(which carries personal ratings, closer to viewing history) is the surface where I would
default to private. For a want to watch list, though, the sensitivity is low and the
community payoff is high, so I land on public. Crucially, this is not an all or nothing
choice: the visibility toggle I added (see the stretch section) lets any caller pass
`public=False` to keep a specific entry private, so the privacy conscious user is one
field away from opting out, while the common case stays frictionless.

## Comment 5: Sort order (alphabetical vs date added)

**My position:** Keep the watchlist sorted alphabetically by title. I am pushing back on
the maintainer's preference for newest first.

**Engagement with the reviewer's point:** The maintainer's argument is "most users want
to see what they added recently," and for the collection that is plainly correct, which
is why `get_collection` already sorts `date_added` descending. My disagreement is that a
watchlist and a collection are different kinds of list, so the same ordering does not
follow. The collection is a history log: it answers "what did I just watch," where the
most recent entry is the most relevant and recency equals relevance. The watchlist is a
backlog of intent: it answers "what do I want to watch," and for a backlog recency is
not relevance. The film I added five minutes ago is the one I least need help finding,
because it is already top of mind. The films that need to be surfaced are the older ones
I saved and have not gotten to yet, and a newest first order does the opposite: it
pushes them to the bottom and buries them deeper every time I add something new, so they
quietly fall out of view and never get watched. That is the failure mode a watchlist
exists to prevent.

**The user behavior I am optimizing for:** People use a CineLog watchlist in two moments.
At capture time they hear about a film and save it so they will not forget; they do not
need any particular sort for that. At decision time, on movie night, they open the list
to choose, and possibly to check "did I already add this." Alphabetical serves both: a
named title is findable at a glance instead of by scrolling, and nothing sinks out of
sight purely because of age. For an unbounded list that is browsed and scanned rather
than consumed top to bottom, predictable order beats recency.

**Synthesis I would accept:** The real answer for a list that grows large is to let the
caller choose. I would support adding a `sort` query parameter (for example
`?sort=title` or `?sort=date_added`) so the client can pick per view, with `title` as
the default for the reasons above. That gives the maintainer the recency view where it
helps without making it the default that hides old films. I kept this out of the current
PR to keep its scope to the review, but I would take it as the follow up.

## Comment 6: Rebase onto the refactored `main`

**What conflicted:** While this PR was open, `main` merged a refactor that migrated film
ids from integer to UUID. That refactor changed `Film.id` and `CollectionEntry.film_id`
from `db.Integer` to `db.String(36)`, and it removed the `WatchlistEntry` model from
`models.py` entirely (the watchlist is being introduced by this branch, so `main` no
longer carried it). My watchlist code still assumed the old world: `WatchlistEntry`
defined `film_id` as `db.Integer`, and the service docstrings described `film_id` as an
integer. So the conflict was the classic integer versus UUID film id mismatch, plus a
model that `main` had dropped from under me.

**How I resolved it:** I rebased `feature/watchlist` onto `origin/main` rather than
merging, so the history stays linear with no merge commit. I reintroduced
`WatchlistEntry` in line with the refactor: `film_id` is now `db.String(36)` with the
foreign key to `film.id`, matching `CollectionEntry.film_id`, and I updated the service
docstrings to describe `film_id` as a UUID. I captured that migration as its own commit,
`fix: update WatchlistEntry film_id to UUID after main branch refactor`, so the id type
change is an isolated, reviewable step rather than being smuggled into the feature
commit.

**How I confirmed no conflict remains:** After the rebase, `git status` reported a clean
tree with nothing to continue, and `git log --oneline --graph` shows a single linear
line with no "Merge branch" commit. I grepped the watchlist code for any remaining
`db.Integer` on `film_id` and found none. Finally I ran the full test suite, which
exercises the UUID path end to end (the fixtures create UUID keyed films and the
nonexistent test uses a UUID), and all tests pass, so the watchlist now agrees with the
UUID schema the rest of the app uses.

## Stretch work

### `remove_from_watchlist(user_id, film_id)`

I added `remove_from_watchlist` following the `remove_from_collection` pattern. It looks
up the user's `WatchlistEntry` for the film; if there is none it raises a new
`NotInWatchlistError`, and otherwise it deletes the entry and returns `True`. I exposed
it through `DELETE /watchlist/<user_id>/remove`, which returns 404 when the film is not
on the watchlist, mirroring the collection remove route. I wrote two tests for it
(`test_remove_from_watchlist_removes_entry` and
`test_remove_from_watchlist_not_present_raises`) covering both the success path and the
not present path.

### Second test (chosen edge case)

Beyond the required nonexistent film test, I added
`test_add_to_watchlist_dedup_is_per_user`. I chose this edge case because the
deduplication I added in Comment 2 keys on `(user_id, film_id)`, and the subtle way to
get that wrong is to make the check too broad and block a film once any user has saved
it. The test has two different users add the same film and asserts both succeed and that
two rows exist, which pins down that dedup is scoped to the user and not global. It is
the case most likely to break silently in a shared, community app, which is why I
thought it was worth guarding.

### Visibility toggle on the endpoint

`add_to_watchlist` now takes an optional `public` parameter (`public=True` by default),
and the add route reads it from the request body with `data.get("public", True)`. A
caller who omits `public` gets the community default; a caller who wants a private entry
sends `{"film_id": "<uuid>", "public": false}`. This is what makes the Comment 4
decision a default rather than a hard rule: the platform optimizes for discovery, but any
client can opt a specific entry out.

## Commit history

The branch is rebased onto `main` with a clean, linear, Conventional Commit history and
no merge commits.

![git log oneline screenshot](docs/git-log-screenshot.png)

The messages:

```
docs: add pr-response.md with code review responses
test: add tests for remove_from_watchlist
test: add happy path, duplicate, and cross user tests for add_to_watchlist
test: add nonexistent film test for add_to_watchlist
feat: add remove_from_watchlist for removing saved films
feat: add public visibility parameter to add_to_watchlist endpoint
fix: update WatchlistEntry film_id to UUID after main branch refactor
fix: add deduplication check to prevent duplicate watchlist entries
fix: rename save_to_watchlist to add_to_watchlist per naming convention
feat: add watchlist model and add_to_watchlist endpoint
```

## PR Description

### What the watchlist feature does

The watchlist lets a user save films they want to watch later, separately from their
collection of films they have already seen. It adds a `WatchlistEntry` model and three
endpoints: `GET /watchlist/<user_id>` to view a user's watchlist,
`POST /watchlist/<user_id>/add` to add a film, and
`DELETE /watchlist/<user_id>/remove` to remove one. Adding the same film twice is
rejected so the list cannot hold duplicates, and each entry has a visibility flag so it
can be shared with the community or kept private.

### Design decisions

- Default visibility is public (`public=True`). CineLog is a community app and a
  watchlist is low sensitivity intent data whose value is discovery, so the default opts
  users into that value while the `public` field lets any caller keep an entry private.
- Sort order is alphabetical by title, not newest first. A watchlist is a backlog to be
  scanned and searched rather than a recency feed, and alphabetical keeps older unwatched
  films findable instead of letting them sink out of view.

### How to manually test

These steps assume the virtual environment is set up and dependencies are installed.
Films and users are seeded directly because there are no create endpoints for them.

1. Seed a user and a film, and note their ids:

   ```bash
   .venv/bin/python -c "
   from app import create_app, db
   from models import User, Film
   app = create_app()
   with app.app_context():
       u = User(username='amit', email='amit@example.com')
       f = Film(title='Paddington 2', year=2017, genre='Comedy')
       db.session.add_all([u, f]); db.session.commit()
       print('USER', u.id); print('FILM', f.id)
   "
   ```

2. Start the app in another shell: `.venv/bin/python app.py` (serves on
   `http://127.0.0.1:5000`).

3. Add the film to the watchlist (expect 201 and the new entry):

   ```bash
   curl -i -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" -d '{"film_id": "<FILM_ID>"}'
   ```

4. View the watchlist (expect a list with the film, sorted by title):

   ```bash
   curl -i http://127.0.0.1:5000/watchlist/<USER_ID>
   ```

5. Add the same film again (expect 409, the deduplication check):

   ```bash
   curl -i -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" -d '{"film_id": "<FILM_ID>"}'
   ```

6. Add a private entry by passing the visibility flag (expect 201 with
   `"public": false` in the response, for a different film id):

   ```bash
   curl -i -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<FILM_ID>", "public": false}'
   ```

7. Add a film id that does not exist (expect 404):

   ```bash
   curl -i -X POST http://127.0.0.1:5000/watchlist/<USER_ID>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'
   ```

8. Remove the film (expect 200), then remove it again (expect 404):

   ```bash
   curl -i -X DELETE http://127.0.0.1:5000/watchlist/<USER_ID>/remove \
     -H "Content-Type: application/json" -d '{"film_id": "<FILM_ID>"}'
   ```

9. Run the automated suite to confirm everything passes: `.venv/bin/pytest tests/ -v`.
