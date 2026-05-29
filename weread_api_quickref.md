# WeRead API Quick Reference for Persona Report

Condensed from weread-skills. Only the APIs used in this skill.

## Authentication

- **Endpoint**: `POST https://i.weread.qq.com/api/agent/gateway`
- **Header**: `Authorization: Bearer $WEREAD_API_KEY`
- **Content-Type**: `application/json`
- Every request body MUST include `"skill_version": "1.0.6"`
- Business params are **flat** at body top level, NOT nested in `params`

## API Reference

### 1. `/readdata/detail` — Reading Stats

**Params**:
| Param | Type | Notes |
|-------|------|-------|
| `mode` | string | `weekly` / `monthly` / `annually` / `overall` |
| `baseTime` | int | Timestamp within target period; 0 for current; overall fixed at 0 |

**Key response fields**:
| Field | Type | Notes |
|-------|------|-------|
| `totalReadTime` | int | **Seconds** (not minutes/hours!) |
| `readDays` | int | Days with ≥1 min reading |
| `dayAverageReadTime` | int | Seconds, averaged over calendar days |
| `readTimes` | object | Bucketed reading time (key=timestamp, value=seconds); monthly=by-day, annual=by-month |
| `preferTime` | array | 24-hour distribution, starts from 6:00 AM |
| `preferTimeWord` | string | e.g. "偏好夜间阅读" |
| `preferCategory` | array | Top categories with `categoryTitle`, `readingTime` (seconds), `readingCount` |
| `preferAuthor` | array | Top authors with `name`, `count` (books), `readTime` (formatted string) |
| `readStat` | array | Stats like `{"stat":"读过","counts":"12本"}`, `{"stat":"读完","counts":"5本"}`, `{"stat":"笔记","counts":"120条"}` |
| `readLongest` | array | Top 10 books by read time; contains `book` object, `readTime` (seconds) |
| `registTime` | int | Registration timestamp |

### 2. `/user/notebooks` — Books with Notes

**Params**:
| Param | Type | Notes |
|-------|------|-------|
| `count` | int | Page size, max ~100 |
| `lastSort` | int | Pagination cursor from previous page's last `sort` value |

**Key response fields**:
| Field | Type | Notes |
|-------|------|-------|
| `totalBookCount` | int | Total books with notes |
| `totalNoteCount` | int | Total notes (reviewCount + noteCount + bookmarkCount) |
| `hasMore` | int | 1 = more pages |
| `books[]` | array | Each book entry |
| `books[].bookId` | string | Book ID |
| `books[].book.title` | string | Title |
| `books[].book.author` | string | Author |
| `books[].book.cover` | string | Cover URL |
| `books[].reviewCount` | int | Reviews/thoughts count |
| `books[].noteCount` | int | Highlight count |
| `books[].bookmarkCount` | int | Bookmark count |
| `books[].markedStatus` | int | 1=finished |
| `books[].sort` | int | Sort value for pagination |

### 3. `/book/bookmarklist` — Book Highlights

**Params**: `bookId` (string, required)

**Key response fields**:
| Field | Type | Notes |
|-------|------|-------|
| `updated[]` | array | Highlight array (bookmarks type=0 filtered out) |
| `updated[].markText` | string | Highlighted text |
| `updated[].chapterUid` | int | Chapter UID |
| `updated[].createTime` | int | Creation timestamp |
| `updated[].range` | string | Position range "start-end" |
| `chapters[]` | array | Chapter info for lookup |
| `chapters[].chapterUid` | int | Chapter UID |
| `chapters[].title` | string | Chapter title |
| `book` | object | Book info |

### 4. `/review/list/mine` — Personal Reviews/Thoughts

**Params**:
| Param | Type | Notes |
|-------|------|-------|
| `bookid` | string | Book ID (note: lowercase `bookid`) |
| `synckey` | int | Pagination cursor, default 0 |
| `count` | int | Page size, default 20 |

**Key response fields**:
| Field | Type | Notes |
|-------|------|-------|
| `reviews[]` | array | Review array |
| `reviews[].review.content` | string | Review/thought text |
| `reviews[].review.createTime` | int | Creation timestamp |
| `reviews[].review.chapterName` | string | Chapter name (if chapter-level) |
| `reviews[].review.star` | int | Rating 0-5, -1=no rating |
| `totalCount` | int | Total count |
| `hasMore` | int | 1 = more pages |
| `synckey` | int | Next page cursor |

### 5. `/book/info` — Book Details

**Params**: `bookId` (string, required)

**Key response fields**: `title`, `author`, `translator`, `cover`, `intro`, `category`, `publisher`, `publishTime`, `isbn`, `wordCount`, `newRating`

### 6. `/shelf/sync` — Bookshelf

No params. Key fields: `books[]` (with `bookId`, `title`, `author`, `category`, `finishReading`), `albums[]`, `mp`.

---

## Data Processing Notes

- **Timestamps**: All Unix timestamps → display as `YYYY-MM-DD`. Use `date -d @<timestamp> "+%Y-%m-%d"` for conversion.
- **Reading time**: Always in seconds. Convert to "X小时Y分钟" for display. Formula: `hours = floor(seconds/3600)`, `minutes = floor((seconds%3600)/60)`.
- **Sorting**: Notebooks sorted by `sort` descending (most recent first).
- **Annual breakdown**: `readTimes` in annual mode is keyed by month-start timestamps. Parse to get monthly breakdown.
