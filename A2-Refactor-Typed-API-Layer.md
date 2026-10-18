**Issue:** [#53 Enforce Strict Typing](https://github.com/fn5-310/movie-recommender/issues/53) (team fork: [Team1#7](https://github.com/Team1-SOFTENG310/movie-recommender/issues/7))
**Pull requests:** [Team1#11](https://github.com/Team1-SOFTENG310/movie-recommender/pull/11) (main refactor, merged in the team fork, coming to `main` with [#71](https://github.com/fn5-310/movie-recommender/pull/71)) and [#75](https://github.com/fn5-310/movie-recommender/pull/75) (follow-up)

## The technical debt
The client talked to TMDB from eight files. Each built its own URL, read the API key, called `fetch`, checked the status and parsed the response, and the parsed JSON was used untyped (`any`). Three components called `fetch` inline instead of going through `client/src/api/`. Saved search state was parsed from `sessionStorage` with unchecked casts. A change to how TMDB is called, such as its authentication (see [#70](https://github.com/fn5-310/movie-recommender/issues/70)), meant editing every copy, and the compiler couldn't catch a wrong response shape.

## What changed
- `api/tmdb.ts` adds `tmdbGet<T>()`, the one place that builds TMDB URLs, adds the key, checks the response and returns typed JSON, plus shared `normalizeMovie()`/`tmdbImageUrl()` helpers. `types/tmdb.ts` describes TMDB's response shapes, including fields TMDB can leave null.
- Every API module and the three components now go through it.
- `utils/searchStorage.ts` reads saved search state as `unknown` and checks each field. The follow-up (#75) removed the last duplicate of this parsing from `App.tsx`, and moved `FilterPanel`'s actor-name storage into the same module.
- The compiler gained `noUncheckedIndexedAccess` and `noImplicitReturns`, and CI runs type-aware oxlint. #75 and #72 clear the last two warnings by resetting state during render instead of in effects.

Behaviour is unchanged, apart from two bugs the refactor exposed and fixed: `apiFetch` dropped the JSON content type when headers were passed, and a slow response for a previous movie could replace the current one. Both have regression tests.

## Evidence
Measured with `git grep` over non-test client code, before and after Team1#11 (`d442d3c^1` vs `d442d3c`), and before and after #75:

| Measure | Before | After |
|---|---|---|
| Files calling TMDB's URL directly | 8 | 1 |
| `fetch(` calls in app code | 8 | 2 |
| Reads of `VITE_TMDB_API_KEY` | 13 | 4 |
| Parsed JSON used without an `unknown` check | 11 | 1 |
| `sessionStorage` access outside `searchStorage.ts` | 6 | 0 |
| oxlint warnings | 2 | 0 |
| Client tests | 56 | 86 (150 on `main` today) |

The number of `as` casts stayed at 11, so it isn't claimed as an improvement.

## Regression tests
`api/tmdb.spec.ts` (URL building, errors, normalisation), `api/index.spec.ts` (headers and error bodies), `utils/searchStorage.spec.ts` (malformed and hostile stored values, language and actor-name round trips), and a test that a slow response for a previous movie can't overwrite the current one.

## What's easier now
- **TMDB changes happen in one function.** Switching to Bearer-token authentication (#70), adding a timeout or retry, or caching responses means changing `tmdbGet` only.
- **New endpoints are typed from the start.** Add a response type to `types/tmdb.ts` and call `tmdbGet<ThatType>()`, and the compiler checks every use.
- **New saved-search fields have one home.** For example, moving search state to the URL or to a user's profile (#50) touches `searchStorage.ts` only.
- **Unsafe code is caught in CI** instead of in review.
