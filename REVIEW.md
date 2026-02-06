# PyTok Script-by-Script Review

This document reviews every Python script inside the `pytok/` package. For each script, we cover:

1. **What it does** (including design variations)
2. **Examples** (code snippets and public reference projects)
3. **Risks of the current implementation**
4. **Suggested readings**

---

## Table of Contents

1. [`pytok/__init__.py`](#1-pytok__init__py)
2. [`pytok/tiktok.py`](#2-pytoktiktokpy)
3. [`pytok/exceptions.py`](#3-pytokexceptionspy)
4. [`pytok/helpers.py`](#4-pytokhelperspy)
5. [`pytok/utils.py`](#5-pytokutilspy)
6. [`pytok/captcha_solver.py`](#6-pytokcaptcha_solverpy)
7. [`pytok/api/__init__.py`](#7-pytokapi__init__py)
8. [`pytok/api/base.py`](#8-pytokapibasepy)
9. [`pytok/api/user.py`](#9-pytokapiuserpy)
10. [`pytok/api/video.py`](#10-pytokapivideopy)
11. [`pytok/api/hashtag.py`](#11-pytokapihashtagpy)
12. [`pytok/api/search.py`](#12-pytokapisearchpy)
13. [`pytok/api/sound.py`](#13-pytokapisoundpy)
14. [`pytok/api/trending.py`](#14-pytokapi/trendingpy)

---

## 1. `pytok/__init__.py`

### What it does

This is the package initializer. It currently only sets `__docformat__` and includes the README via a Sphinx `.. include::` directive for auto-generated documentation.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (minimal)** | Only sets docformat. No public API surface is defined. |
| **Explicit re-export** | Define `__all__` and import `PyTok` so users can do `from pytok import PyTok`. |
| **Lazy imports** | Use `__getattr__` at the module level to defer heavy imports (browser drivers, etc.) until actually accessed. |
| **Version embedding** | Store `__version__` here, read from `pyproject.toml` or `setup.cfg`. |

### Example

A well-structured `__init__.py` for a scraping library:

```python
"""PyTok - TikTok data collection library."""

__version__ = "1.0.0"
__all__ = ["PyTok"]

from .tiktok import PyTok
```

Reference: [httpx/__init__.py](https://github.com/encode/httpx/blob/master/httpx/__init__.py) follows the explicit re-export pattern with `__all__`.

### Risks

- **No `__all__`**: Star-imports (`from pytok import *`) will import everything, including internal modules. This can lead to namespace pollution and accidental coupling.
- **No version**: There's no `__version__`, so downstream code cannot programmatically check which version is installed.
- **Silent failures**: If someone does `import pytok; pytok.PyTok`, it fails with a confusing `AttributeError` rather than a clear import error because `PyTok` isn't re-exported.

### Suggested readings

- [Python Packaging User Guide - Packaging namespace packages](https://packaging.python.org/en/latest/guides/packaging-namespace-packages/)
- [PEP 328 - Imports: Multi-Line and Absolute/Relative](https://peps.python.org/pep-0328/)
- [Hitchhiker's Guide - Structuring Your Project](https://docs.python-guide.org/writing/structure/)

---

## 2. `pytok/tiktok.py`

### What it does

This is the core orchestrator of the library. It manages:

1. **`PatchedTikTokApi`** (lines 28-110): A subclass of `TikTokApi` that overrides session parameter generation to use randomized browser fingerprinting values (device_id, odin_id, screen dimensions, etc.), and adds URL signing with X-Bogus/X-Gnarly parameters.

2. **`PyTok`** (lines 128-746): The main entry class used as an async context manager. It:
   - Launches a **zendriver** (CDP-based) browser for scraping fallback
   - Creates **TikTok-Api** Playwright sessions for API requests
   - Tracks network responses via CDP (`_on_response`, `_on_loading_finished`, `_fetch_response_body`)
   - Provides login functionality (automatic with credentials, or manual)
   - Manages session refresh, msToken cookie retrieval, and cookie sharing between zendriver and Playwright
   - Acts as a factory for API classes (`User`, `Video`, `Hashtag`, etc.) via class attributes

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (dual-browser)** | Runs both a zendriver browser AND a TikTok-Api Playwright browser simultaneously |
| **Single browser** | Use only one browser engine (e.g., just Playwright or just zendriver), reducing resource usage |
| **API-only** | Skip browsers entirely; use signed HTTP requests with spoofed headers. Lighter, but breaks more often |
| **Proxy-rotated headless pool** | Run a pool of browser sessions behind rotating proxies for large-scale collection |
| **Session-based (no browser)** | Use `requests`/`httpx` with extracted cookies and signing functions, as some research tools do |

### Example

A simpler async context manager pattern for a scraping client:

```python
class Scraper:
    async def __aenter__(self):
        self.session = aiohttp.ClientSession()
        return self

    async def __aexit__(self, *exc):
        await self.session.close()
```

Reference: [TikTokApi](https://github.com/davidteather/TikTok-Api) (the upstream library this project wraps) uses a simpler Playwright-only approach.

### Risks

- **Two browsers running simultaneously**: Running both zendriver and Playwright consumes significant memory (~300-500 MB per browser instance). On constrained machines, this can cause OOM kills.
- **`os.environ["no_proxy"]` side effect** (line 122): Setting environment variables at import time affects the entire process, including other libraries using `requests` or `urllib3`. This is a global mutation that can break proxy configurations for other code.
- **`__del__` is `async`** (line 346): Python's `__del__` does not await coroutines. The `await self.shutdown()` call in `__del__` will silently create a coroutine that is never awaited, leaking browser processes.
- **Class-level `parent` assignment** (lines 202-207): `User.parent = self` mutates class attributes, meaning multiple `PyTok` instances would overwrite each other's parent. This is the "singleton" comment in the docstring, but it's an easy source of bugs.
- **`device_id` generation** (line 38): `random.randint(10**18, 10**19 - 1)` uses Python's non-cryptographic PRNG. While not a security issue per se, if TikTok correlates device IDs across sessions, predictable IDs could lead to rate limiting.
- **Broad exception catching** (lines 89-92, 267-269, 371, 401-403): Multiple `except Exception: pass` blocks silently swallow errors, making debugging very difficult when things fail.
- **No request timeout on CDP calls**: The `_fetch_response_body` method (line 256) has no timeout. If Chrome stalls, this coroutine hangs indefinitely.
- **`input()` blocking the event loop** (lines 515, 656): Using synchronous `input()` in an async context blocks the entire event loop, freezing all concurrent operations.

### Suggested readings

- [zendriver documentation](https://ultrafunkamsterdam.github.io/nodriver/) - The CDP automation library used here
- [Chrome DevTools Protocol - Network domain](https://chromedevtools.github.io/devtools-protocol/tot/Network/) - For understanding the CDP events being tracked
- [Python asyncio - Developing with asyncio](https://docs.python.org/3/library/asyncio-dev.html) - Especially on blocking the event loop
- [Playwright for Python](https://playwright.dev/python/docs/intro) - The other browser automation tool used via TikTok-Api

---

## 3. `pytok/exceptions.py`

### What it does

Defines a hierarchy of 11 custom exceptions, all inheriting from `TikTokException`, which itself inherits from Python's built-in `Exception`. The exceptions cover common failure modes: captchas, not-found, empty responses, invalid JSON, timeouts, private accounts, login requirements, etc.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (flat hierarchy)** | All exceptions directly extend `TikTokException` |
| **Grouped hierarchy** | Group by category, e.g., `NetworkException` (timeout, empty response) vs `ContentException` (not found, not available) vs `AuthException` (login, captcha) |
| **Error codes enum** | Use a single exception class with an error code enum, common in API client libraries |
| **attrs/dataclass exceptions** | Attach structured data (status_code, url, response) to exceptions for better error handling downstream |

### Example

A more structured approach:

```python
from enum import IntEnum

class TikTokErrorCode(IntEnum):
    CAPTCHA = 1
    NOT_FOUND = 2
    RATE_LIMITED = 3

class TikTokException(Exception):
    def __init__(self, message, code=None, response=None):
        super().__init__(message)
        self.code = code
        self.response = response
```

Reference: [httpx.HTTPStatusError](https://github.com/encode/httpx/blob/master/httpx/_exceptions.py) attaches the request and response objects to exceptions.

### Risks

- **No structured data**: Exceptions only carry string messages. Callers can't programmatically inspect status codes, URLs, or response bodies without parsing the message string.
- **`FewerVideosThanExpectedException`**: This is a very specific business-logic exception mixed in with transport-level exceptions. It suggests the caller is doing content validation inside the transport layer.
- **Overlapping semantics**: `EmptyResponseException` vs `NoContentException` vs `NotAvailableException` have similar meanings and it's unclear when to use which.

### Suggested readings

- [PEP 3134 - Exception Chaining and Embedded Tracebacks](https://peps.python.org/pep-3134/)
- [Python docs - User-defined Exceptions](https://docs.python.org/3/tutorial/errors.html#user-defined-exceptions)
- [Real Python - Python Custom Exceptions](https://realpython.com/python-exceptions/)

---

## 4. `pytok/helpers.py`

### What it does

Provides utility functions for extracting data from TikTok HTML pages:

1. **`extract_tag_contents(html)`** (line 9): Parses HTML to find JSON data embedded in `<script>` tags. Tries three formats in order:
   - `__UNIVERSAL_DATA_FOR_REHYDRATION__` (current TikTok format)
   - `__NEXT_DATA__` (older Next.js format)
   - `SIGI_STATE` (even older format)

2. **`extract_video_id_from_url(url)`** (line 44): Resolves a TikTok short URL via `requests.head()` redirect-following and extracts the video ID.

3. **`extract_user_id_from_url(url)`** (line 54): Same redirect-following approach, extracting the username.

4. **`add_if_not_replace(text, pat, replace, add)`** (line 64): Regex-based conditional text replacement.

5. **`edit_url(url, new_params)`** (line 71): Modifies URL query parameters while preserving encoding.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (regex)** | Uses regex to parse HTML for script tags |
| **BeautifulSoup/lxml** | Use a proper HTML parser for more robust extraction |
| **json-in-html extractor** | Use a dedicated library like `extruct` or `chompjs` for parsing embedded JSON |
| **Direct API only** | Skip HTML parsing entirely, use only API endpoints |

### Example

Using BeautifulSoup for more robust HTML parsing:

```python
from bs4 import BeautifulSoup
import json

def extract_tag_contents(html):
    soup = BeautifulSoup(html, 'html.parser')
    tag = soup.find('script', id='__UNIVERSAL_DATA_FOR_REHYDRATION__')
    if tag:
        return json.loads(tag.string)
    # fallback to other tags...
```

Reference: [chompjs](https://github.com/Nykakin/chompjs) specializes in extracting JavaScript objects from HTML pages and handles edge cases that regex cannot.

### Risks

- **Synchronous `requests.head()` in an async library** (lines 45, 55): `extract_video_id_from_url` and `extract_user_id_from_url` make blocking HTTP requests with `requests.head()`. In an async context, this blocks the entire event loop.
- **No timeout on `requests.head()`**: If TikTok's server hangs, this call blocks forever.
- **Regex-based HTML parsing** (lines 12-36): Fragile against HTML structure changes. If TikTok adds whitespace, changes attributes, or reorders script tag attributes, the regex breaks silently.
- **Nonce extraction via string splitting** (lines 21-28): The `__NEXT_DATA__` extraction uses `html.split(nonce_start)[1].split(nonce_end)[0]`, which will throw an `IndexError` if the nonce format changes, with no meaningful error message.
- **No input validation**: `extract_tag_contents` accepts bytes or string but doesn't validate the encoding assumption (UTF-8).
- **Bare `except:` pattern risk**: While not present here, the callers of these functions often use broad exception handling, so failures here are easily masked.

### Suggested readings

- [OWASP - Server-Side Request Forgery (SSRF)](https://owasp.org/www-community/attacks/Server-Side_Request_Forgery) - Relevant because `requests.head(url)` follows redirects to arbitrary URLs provided by users
- [Beautiful Soup documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Stack Overflow - RegEx match open tags except XHTML self-contained tags](https://stackoverflow.com/questions/1732348) - Classic explanation of why regex for HTML is fragile
- [chompjs - Extracting JS objects from HTML](https://github.com/Nykakin/chompjs)

---

## 5. `pytok/utils.py`

### What it does

Provides data transformation utilities for converting TikTok JSON data into structured DataFrames:

1. **`get_comment_df(comments)`** (line 55): Converts a list of comment dicts (including nested replies) into a pandas DataFrame with columns: comment_id, createtime, author, text, mentions, video_id, etc.

2. **`get_video_df(videos)`** (line 273): Converts video dicts into a Polars DataFrame, extracting features like hashtags, mentions, share/duet info, and engagement stats.

3. **`get_user_df(entities)`** (line 333): Converts various user-info JSON shapes into a Polars DataFrame, handling at least 4 different JSON structures (`user`, `author`, `followerCount`, `userInfo`).

4. **`extract_video_features(video)`** (line 187): Parses complex video metadata including duets, stitches, mentions, and share types from `textExtra` arrays.

5. **File I/O helpers** (`try_load_*_from_file`): Load or generate DataFrames from parquet/CSV files, with caching.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (pandas + polars mixed)** | Uses pandas for comments/users, polars for videos. Inconsistent. |
| **All-polars** | Standardize on Polars for better performance and memory efficiency |
| **All-pandas** | Standardize on pandas for broader ecosystem compatibility |
| **Pydantic models** | Define data models with validation, serialize to any format |
| **Raw dicts/JSON lines** | Skip DataFrames entirely, write JSON lines for maximum flexibility |

### Example

Using Pydantic for validated data models:

```python
from pydantic import BaseModel
from datetime import datetime

class VideoFeatures(BaseModel):
    video_id: str
    createtime: datetime
    author_name: str
    desc: str
    hashtags: list[str] = []
    digg_count: int = 0
    view_count: int = 0

    @classmethod
    def from_tiktok_json(cls, video: dict) -> "VideoFeatures":
        return cls(
            video_id=video["id"],
            createtime=datetime.utcfromtimestamp(int(video["createTime"])),
            author_name=video["author"]["uniqueId"],
            desc=video["desc"],
            hashtags=[e["hashtagName"] for e in video.get("textExtra", []) if e.get("hashtagName")],
            digg_count=video["stats"]["diggCount"],
            view_count=video["stats"]["playCount"],
        )
```

Reference: [snscrape](https://github.com/JustAnotherArchivist/snscrape) uses dataclasses with consistent serialization across all social media platforms.

### Risks

- **Mixed DataFrame libraries**: `get_comment_df` returns pandas, `get_video_df` returns Polars, `get_user_df` converts pandas to Polars. This inconsistency forces callers to handle both APIs.
- **`datetime.utcfromtimestamp()`** (lines 74, 254, 402-403): This is deprecated since Python 3.12 and will be removed in a future version. It creates naive datetimes without timezone info, leading to ambiguity.
- **Mutable default argument** (lines 110, 146, 290): `file_paths=[]` is a classic Python footgun. The default list is shared across all calls, so modifications persist between invocations.
- **Variable shadowing** (lines 48-50 in `load_comment_df_from_files`): The variable `comments` is used both for the outer list and the loaded data: `comments = json.load(f)` overwrites the accumulator list, then `comments.extend(comments)` tries to extend the (now replaced) list with itself, causing infinite growth or data loss.
- **`np.isnan()` on potentially non-float values** (line 248): `np.isnan(video['ai_gc_label_type'])` will throw a `TypeError` if the value is a string or None.
- **`type(file_data) == list`** (line 172): Uses `==` for type checking instead of `isinstance()`, which doesn't handle subclasses.
- **No schema validation**: The code assumes specific keys exist in the JSON and will throw `KeyError` with unhelpful stack traces if TikTok changes their response format.

### Suggested readings

- [Python docs - datetime.utcfromtimestamp deprecation](https://docs.python.org/3/library/datetime.html#datetime.datetime.utcfromtimestamp)
- [Polars User Guide](https://docs.pola.rs/user-guide/) - For the DataFrame library used here
- [Effective Python, Item 24 - Use None and Docstrings to Specify Dynamic Default Arguments](https://effectivepython.com/)
- [Real Python - Common Python Gotchas (mutable default arguments)](https://realpython.com/python-common-gotchas/)

---

## 6. `pytok/captcha_solver.py`

### What it does

Implements automated CAPTCHA solving for TikTok's two captcha types:

1. **`CaptchaSolver`** (line 11): Orchestrates the overall solve flow:
   - Receives captcha challenge data (puzzle/piece images as base64)
   - Determines captcha mode (slide or whirl)
   - Calls the appropriate solver
   - Performs realistic mouse drag operations with overshoot and correction to mimic human behavior

2. **`PuzzleSolver`** (line 226): Solves slide-puzzle CAPTCHAs using OpenCV:
   - Applies Sobel edge detection to both puzzle background and piece
   - Uses `cv2.matchTemplate` with normalized cross-correlation to find the piece position

3. **`whirl_solver()`** (line 321): Solves rotation CAPTCHAs:
   - Extracts edge pixels from circular boundaries of puzzle and piece
   - Brute-force rotates the piece edge and computes correlation to find optimal angle

4. **`_drag_element_horizontal()`** (line 154): Simulates human mouse dragging with Playwright:
   - Moves in small increments with delays
   - Overshoots by 5 pixels then corrects back
   - Uses random delays between steps

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (local OpenCV)** | Solves CAPTCHAs locally using computer vision |
| **Third-party CAPTCHA service** | Use services like 2Captcha, Anti-Captcha, or CapSolver API |
| **ML-based solver** | Train a CNN to predict slide offset or rotation angle from images |
| **Manual-only** | Only support manual captcha solving (more ethical, simpler) |
| **Browser fingerprint avoidance** | Avoid triggering CAPTCHAs in the first place via better anti-detection |

### Example

Using a third-party CAPTCHA service (conceptual):

```python
import httpx

async def solve_with_service(puzzle_b64, piece_b64, mode):
    async with httpx.AsyncClient() as client:
        resp = await client.post("https://api.capsolver.com/createTask", json={
            "clientKey": API_KEY,
            "task": {
                "type": "TikTokPuzzle",
                "body": puzzle_b64,
                "piece": piece_b64,
            }
        })
        return resp.json()["solution"]["x"]
```

Reference: [tiktok-captcha-solver](https://github.com/plainkimchi/tiktok-captcha-solver) implements a similar OpenCV-based approach with Playwright drag simulation.

### Risks

- **`headers.update()` returns `None`** (lines 100-104): In `_post_captcha`, `headers=self._headers().update({"content-type": "application/json"})` passes `None` as the headers because `dict.update()` returns `None` in-place. This means the POST request is sent with `headers=None`, likely using `requests`' defaults and potentially failing or sending wrong headers.
- **Blocking `requests.post()` in async context** (line 93): `_post_captcha` uses synchronous `requests.post()`, which blocks the event loop.
- **`_background_preprocessing` and `_piece_preprocessing` appear swapped** (lines 242-249): `_background_preprocessing` operates on `self.piece` and `_piece_preprocessing` operates on `self.puzzle`. The variable names suggest these are reversed.
- **Fixed CSS selectors** (lines 199, 200): Hardcoded selectors like `div.secsdk-captcha-drag-icon` and `div.captcha_verify_slide--slidebar` will break when TikTok updates their captcha UI.
- **No error handling in drag operations**: If bounding boxes are `None` or the page structure changes, the drag methods crash with unhelpful errors.
- **Magic numbers**: Values like `552`, `340`, `271`, `1.337`, `69` are hardcoded without explanation.
- **Timing side-channel**: The `asyncio.sleep(1)` delay (line 43) and fixed mouse step patterns could be fingerprinted by TikTok's anti-bot system.

### Suggested readings

- [OpenCV Template Matching tutorial](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html) - The core algorithm used here
- [Sobel Operator explained](https://docs.opencv.org/4.x/d2/d2c/tutorial_sobel_derivatives.html)
- [Anti-detect browser fingerprinting techniques](https://fingerprint.com/blog/browser-fingerprinting-techniques/)
- Research paper: [Understanding CAPTCHA Solving Services in an Economic Context](https://www.usenix.org/conference/usenixsecurity10/understanding-captcha-solving-services-economic-context)

---

## 7. `pytok/api/__init__.py`

### What it does

Serves as documentation for the API module. Contains a docstring explaining ambiguous TikTok JSON keys:
- `createTime` = Unix epoch timestamp
- `secUid` & `userId` = Two identifiers needed together to uniquely reference an account
- `id` = Unique ID for non-user objects
- `diggCount` = Likes for a video
- `digged` = Whether current user liked a video (always false since no logged-in support was originally planned)

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (docstring only)** | Pure documentation, no code |
| **Re-export API classes** | Import and expose `User`, `Video`, `Hashtag`, etc. for cleaner imports |
| **Registry pattern** | Register API classes dynamically for plugin-like extensibility |

### Example

```python
"""API classes for interacting with TikTok data objects."""

from .user import User
from .video import Video
from .hashtag import Hashtag

__all__ = ["User", "Video", "Hashtag"]
```

### Risks

- **Outdated documentation**: The `digged` comment says "this package doesn't support logged-in user functions," but `tiktok.py` now has a full `login()` method. The documentation is stale.
- **No re-exports**: Forces deep imports like `from pytok.api.user import User` instead of `from pytok.api import User`.

### Suggested readings

- [Python docs - Packages](https://docs.python.org/3/tutorial/modules.html#packages)
- [Google Python Style Guide - Imports](https://google.github.io/styleguide/pyguide.html#22-imports)

---

## 8. `pytok/api/base.py`

### What it does

Provides the `Base` class that all API classes inherit from. It handles the common browser interaction patterns:

1. **Element finding** (lines 29-75): Methods to find DOM elements by CSS selector or text, with timeout handling.

2. **Page state detection** (lines 76-81, 92-278): Multiple methods to wait for content to appear while handling:
   - CAPTCHAs (detect, solve, retry)
   - Login popups (detect, close)
   - Refresh buttons (detect, click)
   - Unavailable content messages
   - Skeleton loading states

3. **Network response handling** (lines 330-357): Methods to wait for and retrieve CDP-tracked network responses.

4. **Scrolling** (lines 359-404): Multiple scroll methods for triggering lazy-loaded content: `scroll_to_bottom`, `scroll_to`, `scroll_down`, `slight_scroll_up`.

5. **CAPTCHA solving** (lines 438-510): Full captcha pipeline: detect captcha type, fetch puzzle/piece images from CDP responses, invoke `CaptchaSolver`, perform drag operation, optionally log results.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (inheritance)** | All API classes inherit scroll/captcha/wait logic from `Base` |
| **Composition** | Inject a `BrowserHelper` or `PageInteractor` object instead of inheriting |
| **Mixin pattern** | Separate `CaptchaMixin`, `ScrollMixin`, `WaitMixin` for selective inclusion |
| **Page Object Model** | Use the Selenium/Playwright "Page Object" pattern for better separation |

### Example

Composition-based approach:

```python
class BrowserHelper:
    def __init__(self, page, logger):
        self.page = page
        self.logger = logger

    async def wait_for_content(self, selector, timeout=10):
        ...

    async def solve_captcha(self):
        ...

class User:
    def __init__(self, browser_helper):
        self.browser = browser_helper
```

Reference: The [Page Object Model pattern](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/) from Selenium is the standard way to organize browser interaction code.

### Risks

- **`print()` instead of logging** (lines 302-303, 313): Uses `print()` for error output instead of the configured logger, meaning these messages can't be filtered or redirected.
- **`input()` blocks the event loop** (line 440): `input("Press Enter to continue after solving CAPTCHA:")` is synchronous and blocks the entire async event loop.
- **Captcha response object hack** (line 499): `type('Response', (), {'json': lambda: captcha_json})()` creates a mock object using dynamic type creation. This is brittle - if `CaptchaSolver` ever accesses other attributes on the response, it will fail with no clear error.
- **No backoff on captcha retries** (lines 285-301): Retries captcha solving with the same timing, making it easy for TikTok to detect automated retry patterns.
- **Hard-coded wait times**: `TOK_DELAY = 20` and `CAPTCHA_DELAY = 999999` (effectively infinite) are magic numbers that should be configurable.
- **`self.parent._page`**: All methods access the parent's `_page` attribute directly (tight coupling). If the page object changes or is refreshed, cached references become stale.
- **Writing files to CWD** (lines 446, 508): Captcha log files are written to the current working directory with `datetime.now().isoformat()` filenames, which can accumulate and are platform-dependent (`:` is invalid in Windows filenames).

### Suggested readings

- [Selenium Page Object Model](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [Composition over Inheritance](https://realpython.com/inheritance-composition-python/)
- [Python asyncio - Running Blocking Code](https://docs.python.org/3/library/asyncio-eventloop.html#running-blocking-code)
- [Tenacity library](https://tenacity.readthedocs.io/en/latest/) - For structured retry logic with backoff

---

## 9. `pytok/api/user.py`

### What it does

Implements the `User` class for fetching TikTok user profiles and their videos:

1. **`info_full()`** (line 78): Fetches user metadata via the TikTok API (`/api/user/detail/`). Handles status codes for not-found (10202, 10221), login-required (10101, 209002), and private accounts (10222). Falls back to page scraping on failure.

2. **`_info_full_scrape()`** (line 153): Navigates the browser to the user's page, waits for content, and extracts user data from embedded JSON (tries `__DEFAULT_SCOPE__` and `UserModule` structures).

3. **`videos()`** (line 206): An async generator yielding `Video` objects. Uses a three-stage strategy:
   - If API was used for info: go directly to API pagination
   - If scraping was used: extract initial videos from page responses first
   - Falls back to scroll-based scraping if API fails

4. **`_get_videos_api()`** (line 255): Paginates through `/api/post/item_list/` using cursor-based pagination.

5. **`_get_videos_scraping()`** (line 322): Extracts videos from HTML, then scrolls to load more.

6. **`_get_videos_scroll()`** (line 519): Scrolls the page to trigger lazy-loading of more video items via CDP-tracked responses.

7. **`liked()`** (line 576): Fetches a user's liked videos (requires public likes). **Note: This method appears to be legacy/broken code** - it references non-existent methods like `_process_kwargs` and `_add_url_params`.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (API + scraping + scroll fallback)** | Three-tier approach for maximum resilience |
| **API-only with retry** | Use only the API with exponential backoff and session refresh |
| **GraphQL** | TikTok has internal GraphQL endpoints that may be more stable |
| **RSS/embed feeds** | Use TikTok's RSS or embed endpoints for public data (limited but reliable) |

### Example

A cleaner API-first pattern with structured retry:

```python
from tenacity import retry, stop_after_attempt, retry_if_exception_type

class User:
    @retry(stop=stop_after_attempt(3), retry=retry_if_exception_type(ApiFailedException))
    async def videos(self, count=100):
        async for video in self._get_videos_api(count):
            yield video
```

Reference: [instaloader](https://github.com/instaloader/instaloader) implements a similar user->posts pattern for Instagram with structured retry logic and rate limiting.

### Risks

- **`liked()` is broken** (line 576): References `User.parent._process_kwargs()` and `User.parent._add_url_params()` which don't exist. It also uses synchronous `self.parent.get_data()` which doesn't exist. This is dead code that will throw `AttributeError` if called.
- **Race condition in initial video fetch** (lines 454-517): `_get_initial_videos` processes CDP responses that may still be arriving. The `asyncio.sleep(0.1)` in `process_pending_responses` may not be enough.
- **No deduplication in API mode**: The API path (`_get_videos_api`) doesn't track seen video IDs, so if TikTok returns overlapping pages (which it sometimes does), duplicate videos are yielded.
- **`Iterator` type hint is wrong** (line 206): The method is an `async generator`, so the return type should be `AsyncIterator[Video]`, not `Iterator[Video]`. This will confuse type checkers and IDE tooling.
- **Inconsistent error handling for login-required content**: The status code check `10101, 209002` is duplicated in `_get_videos_api`, `_get_videos_scraping`, and `_get_initial_videos`, each with slightly different handling.
- **Silent data loss**: If `__extract_from_data` fails to find the expected keys, it logs an error but doesn't raise, leaving the object in a partially-initialized state.

### Suggested readings

- [TikTok Research API (official)](https://developers.tiktok.com/products/research-api/) - The legitimate API for academic research
- [PEP 525 - Asynchronous Generators](https://peps.python.org/pep-0525/)
- [instaloader - Instagram data collection](https://github.com/instaloader/instaloader) - Well-structured social media scraper for comparison
- [Cursor-based pagination](https://slack.engineering/evolving-api-pagination-at-slack/) - Slack's explanation of cursor pagination patterns

---

## 10. `pytok/api/video.py`

### What it does

Implements the `Video` class for fetching video metadata, bytes, comments, and related videos:

1. **`info()`** (line 84): Fetches video metadata with API-first fallback to scraping.

2. **`bytes()`** (line 328): Downloads the actual video file:
   - First checks CDP-captured responses for already-loaded video data
   - Falls back to direct HTTP request using TikTok-Api session headers/cookies
   - Tries both `playAddr` and `downloadAddr` URLs

3. **`comments()`** (line 489): An async generator yielding comments with three strategies:
   - **API-first**: Direct API calls to `/api/comment/list/` with pagination
   - **Scraping fallback**: Navigate to video page, capture CDP responses
   - **Scroll fallback**: Scroll the page to trigger comment loading

4. **`related_videos()`** (line 245): Fetches related videos via API (`/api/related/item_list/`) with scraping fallback.

5. **`_request_bytes()`** (line 365): Makes a direct HTTP request for video bytes with hardcoded Chrome headers.

6. **`_get_comment_replies()`** (line 431): Fetches reply comments by replaying captured requests with modified parameters.

7. **`network_info()`** / **`bytes_network_info()`** (lines 140, 167): Extract network metadata (server IP, headers) from CDP responses.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (CDP capture + API + HTTP fallback)** | Maximum flexibility but complex |
| **yt-dlp integration** | Use yt-dlp for video bytes download (battle-tested download logic) |
| **Streaming download** | Stream video bytes rather than loading entirely into memory |
| **Headless API only** | Use only signed API requests for all data |

### Example

Using yt-dlp for video download:

```python
import yt_dlp

async def download_video(url, output_path):
    opts = {
        'outtmpl': output_path,
        'quiet': True,
    }
    with yt_dlp.YoutubeDL(opts) as ydl:
        ydl.download([url])
```

Reference: [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports TikTok and handles all the edge cases around video download including watermark removal.

### Risks

- **Hardcoded User-Agent** (line 372): `'HeadlessChrome";v="123"'` is a specific Chrome version that will become stale and flagged. Also, it says "HeadlessChrome" which is a red flag for bot detection.
- **`r.content is not None or len(r.content) > 0`** (line 380): This logic is wrong. It should be `and`, not `or`. `r.content is not None` is virtually always `True` (requests never returns `None` for `.content`), so the condition always passes, even with empty content.
- **Blocking `requests.get()` in async methods** (lines 378, 464, 711): Multiple methods use synchronous `requests.get()` which blocks the event loop.
- **Entire video loaded into memory** (line 381): `r.content` loads the entire video into RAM. For a 100 MB video, this is 100 MB of memory per video.
- **Mutable default argument `headers={}`** (line 365): The default `headers` dict is shared across calls.
- **`brotli.decompress` fallback** (line 723): If JSON parsing fails, it tries brotli decompression. This is a fragile heuristic - if the response isn't brotli-compressed, it throws an opaque `brotli.error`.
- **Deeply nested comment reply logic**: `_get_comment_replies` rebuilds URLs by hand from cached data, which is fragile and hard to debug.
- **`Counter` class** (lines 26-33): Reimplements a simple counter that could just be an integer or `itertools.count`.

### Suggested readings

- [yt-dlp documentation](https://github.com/yt-dlp/yt-dlp#readme) - For robust video downloading
- [aiohttp Streaming Responses](https://docs.aiohttp.org/en/stable/client_quickstart.html#streaming-response-content) - For downloading large files without loading into memory
- [Python requests - Streaming Requests](https://requests.readthedocs.io/en/latest/user/advanced/#streaming-requests)
- [HTTP Range Requests (RFC 7233)](https://datatracker.ietf.org/doc/html/rfc7233) - The spec for the `Range: bytes=0-` header used in the code

---

## 11. `pytok/api/hashtag.py`

### What it does

Implements the `Hashtag` class for fetching hashtag/challenge information and associated videos:

1. **`info_full()`** (line 64): Navigates to the hashtag page, waits for content, and extracts challenge data from the `/api/challenge/detail` response.

2. **`videos()`** (line 97): Yields videos tagged with this hashtag, using API-first with scraping fallback.

3. **`_get_videos_api()`** (line 172): Replays captured challenge requests with modified cursor parameters.

4. **`_get_videos_scraping()`** (line 120): Uses scroll-based loading to trigger and capture API responses for challenge items.

5. **`__getattr__()`** (line 223): Lazy-loads attributes by calling `info()` when they're first accessed.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (browser + API replay)** | Navigate page, capture request, replay with new params |
| **Direct API** | Call the challenge/item_list API directly with signed requests |
| **Search API** | Use the search endpoint with hashtag filter instead of the challenge endpoint |
| **Hashtag RSS** | Some platforms expose hashtag feeds via RSS (TikTok doesn't, but it's a common pattern elsewhere) |

### Example

Direct API approach:

```python
async def get_hashtag_videos(api, hashtag_id, count=30):
    cursor = 0
    while True:
        resp = await api.make_request(
            url="https://www.tiktok.com/api/challenge/item_list/",
            params={"challengeID": hashtag_id, "count": 30, "cursor": cursor},
        )
        for video in resp.get("itemList", []):
            yield video
        if not resp.get("hasMore"):
            break
        cursor = resp["cursor"]
```

### Risks

- **Uses old Playwright API** (lines 76, 82, 132-133, 181): Methods like `page.goto()`, `request.url`, `response.headers`, and `self.parent._context.cookies()` are from the old Playwright-based implementation and will not work with the current zendriver-based architecture. These methods were never updated during the migration.
- **Bare `except:` clause** (line 141): `except:` catches everything including `SystemExit` and `KeyboardInterrupt`, making the program harder to interrupt.
- **Bare `raise` without exception** (line 168): `raise` with no argument inside a loop that's not in an `except` block will raise `RuntimeError: No active exception to re-raise`.
- **`__getattr__` calls sync `info()` but `info()` is async** (line 226): `self.as_dict = self.info()` calls an async method without `await`, assigning a coroutine object to `self.as_dict` instead of the actual data. This will produce confusing errors downstream.
- **URL parameter injection**: `challengeName={urllib.parse.quote_plus(self.name)}` (line 82) - while `quote_plus` provides basic encoding, the overall URL filtering pattern is fragile and assumes TikTok won't change parameter names.

### Suggested readings

- [asyncio patterns - Avoiding common pitfalls](https://docs.python.org/3/library/asyncio-dev.html)
- [Python bare except considered harmful](https://docs.python.org/3/howto/logging.html#exceptions-during-handling)
- [zendriver documentation](https://ultrafunkamsterdam.github.io/nodriver/)

---

## 12. `pytok/api/search.py`

### What it does

Implements the `Search` class for searching TikTok for videos and users:

1. **`videos()`** (line 29): Searches for videos matching a search term.
2. **`users()`** (line 48): Searches for users matching a search term.
3. **`search_type()`** (line 66): Core search implementation:
   - Navigates to the TikTok search page
   - Uses two "pull methods": `browser` (scroll-based) and `requests` (direct HTTP)
   - Captures search API responses and yields User/Video objects

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (browser + scroll)** | Navigate to search page, scroll to load results |
| **Direct API** | Call the search API directly with signed requests |
| **TikTok Research API** | Use the official research API (requires academic access) |
| **Search via Google** | Use `site:tiktok.com` Google search as an alternative data source |

### Example

Using TikTok's official Research API:

```python
import httpx

async def search_videos(query, max_results=100):
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "https://open.tiktokapis.com/v2/research/video/query/",
            headers={"Authorization": f"Bearer {token}"},
            json={
                "query": {"and": [{"field_name": "keyword", "field_values": [query]}]},
                "max_count": max_results,
            },
        )
        return resp.json()["data"]["videos"]
```

### Risks

- **Imports `playwright.async_api.TimeoutError`** (line 19): This imports from Playwright but the codebase now uses zendriver. This import will fail if Playwright is not installed.
- **Uses old Playwright API**: `page.goto()`, `page.locator()`, `response.url`, `response.headers` are all Playwright-specific methods that don't exist in zendriver. This entire module appears non-functional with the current architecture.
- **Dead code path** (lines 150-176): The `requests` pull method branch references undefined variables (`res`, `request`) and uses Playwright's `self.parent._context.cookies()`.
- **No URL encoding for search terms** (line 90): The search term is interpolated directly into the URL without encoding: `f"...?q={self.search_term}"`. Special characters (spaces, `&`, `#`, etc.) will break the URL.
- **Infinite loop risk**: The `while amount_yielded < count` loop has no guaranteed termination if the scroll doesn't produce new results and `has_more` remains non-zero.

### Suggested readings

- [TikTok Research API documentation](https://developers.tiktok.com/doc/research-api-specs-query-videos/)
- [urllib.parse.quote](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.quote) - For proper URL encoding
- [zendriver documentation](https://ultrafunkamsterdam.github.io/nodriver/) - To understand the correct API

---

## 13. `pytok/api/sound.py`

### What it does

Defines the `Sound` class representing a TikTok Sound/Music/Song. It:

1. **`__init__()`**: Accepts either raw data or a sound ID.
2. **`__extract_from_data()`** (line 97): Extracts `id`, `title`, and `author` from TikTok's music JSON.
3. **`info()`, `info_full()`, `videos()`**: All raise `NotImplementedError` - they are stubs.

This class primarily serves as a data holder for sound metadata that comes embedded in video data (via `video['music']`), rather than as an active API client.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (stub)** | Only used as a data container from video data |
| **Full implementation** | Implement `info()` via `/api/music/detail/` and `videos()` via `/api/music/item_list/` |
| **Dataclass** | Since it's just a data holder, use `@dataclass` instead of a full class |
| **Remove entirely** | If sound data is only accessed via video metadata, a plain dict may suffice |

### Example

As a simple dataclass:

```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class Sound:
    id: str
    title: Optional[str] = None
    author_name: Optional[str] = None
    raw_data: dict = field(default_factory=dict)

    @classmethod
    def from_tiktok_json(cls, data: dict) -> "Sound":
        return cls(
            id=data.get("id", ""),
            title=data.get("title"),
            author_name=data.get("authorName"),
            raw_data=data,
        )
```

### Risks

- **`NotImplementedError` stubs with full docstrings**: The docstrings and parameter lists suggest these methods should work, but they'll crash at runtime. Users following the documentation will be surprised.
- **`self.parent` used without checking** (line 105): `self.parent.user(username=...)` is called in `__extract_from_data`, but `Sound` doesn't inherit from `Base`, so `parent` may not be set if the Sound is constructed standalone.
- **No `__eq__` or `__hash__`**: Two Sound objects with the same ID are not considered equal, which can cause issues in sets or dict keys.

### Suggested readings

- [Python dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [PEP 557 - Data Classes](https://peps.python.org/pep-0557/)
- [When to use NotImplementedError vs ABC](https://stackoverflow.com/questions/44315961)

---

## 14. `pytok/api/trending.py`

### What it does

Defines the `Trending` class with a single static method `videos()` that raises `NotImplementedError`. It is a placeholder for future trending video functionality.

### Design variations

| Approach | Description |
|----------|-------------|
| **Current (stub)** | Placeholder with NotImplementedError |
| **For You Feed API** | Use TikTok's `/api/recommend/item_list/` endpoint |
| **Popular hashtags** | Aggregate videos from trending hashtags as a proxy for trending |
| **Remove entirely** | Remove the stub to avoid confusing users |

### Example

Using the recommend API:

```python
class Trending(Base):
    async def videos(self, count=30):
        cursor = 0
        yielded = 0
        while yielded < count:
            res = await self.parent.tiktok_api.make_request(
                url="https://www.tiktok.com/api/recommend/item_list/",
                params={"count": 30, "cursor": cursor},
            )
            for video in res.get("itemList", []):
                yield self.parent.video(data=video)
                yielded += 1
                if yielded >= count:
                    return
            if not res.get("hasMore"):
                return
            cursor = res.get("cursor", 0)
```

### Risks

- **Misleading API surface**: `api.trending.videos()` looks like it should work but always crashes. This is a poor developer experience.
- **Not inheriting from `Base`**: Unlike other API classes, `Trending` doesn't inherit from `Base`, so if implemented, it would need to be restructured.
- **`@staticmethod`**: The method is a static method but uses no static state. If implemented, it would need to be an instance method or classmethod to access `parent`.

### Suggested readings

- [Python Abstract Base Classes](https://docs.python.org/3/library/abc.html) - For properly marking unimplemented interfaces
- [YAGNI principle](https://martinfowler.com/bliki/Yagni.html) - "You Aren't Gonna Need It"

---

## Cross-Cutting Concerns

### Architecture-level risks

1. **Sync/Async mixing**: The codebase freely mixes synchronous `requests.get()`/`requests.head()` calls inside async methods. Every such call blocks the entire event loop. Replace with `httpx.AsyncClient` or `aiohttp`.

2. **Global mutable state via class attributes**: `User.parent = self` (in `tiktok.py:202-207`) means the library is fundamentally a singleton. Two concurrent `PyTok` instances will corrupt each other's state.

3. **Incomplete migration from Playwright to zendriver**: Several modules (`search.py`, `hashtag.py`, `trending.py`, parts of `video.py`) still reference Playwright APIs that don't exist in zendriver. These modules will crash at runtime.

4. **No rate limiting strategy**: Beyond `request_delay`, there's no exponential backoff, circuit breaker, or per-endpoint rate limiting. TikTok's rate limits are aggressive, and the current approach will result in captchas and bans.

5. **No test coverage**: The tests directory exists but there's no visible integration between the code structure and testability (no dependency injection, no interfaces, no mocking points).

### Recommended architectural readings

- [Architecture Patterns with Python (Cosmic Python)](https://www.cosmicpython.com/) - For patterns like Repository, Unit of Work, and Dependency Injection
- [Python Concurrency with asyncio](https://www.manning.com/books/python-concurrency-with-asyncio) by Matthew Fowler
- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann - Chapters on reliability and fault tolerance
- [Web Scraping with Python (O'Reilly)](https://www.oreilly.com/library/view/web-scraping-with/9781098145347/) - Best practices for building resilient scrapers
- [The Architecture of Open Source Applications](https://aosabook.org/en/) - Case studies on designing maintainable software
