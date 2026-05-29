---
name: wxread-persona-report
description: "微信读书个人文字账单与精神侧写报告生成器。当用户请求阅读报告、精神侧写、文字账单、阅读分析、个人阅读画像时触发。生成一份涵盖阅读统计、人格侧写、认知盲区与精神墓志铭的四页克制风格报告，封装为静态HTML文件。Triggered by requests for reading report, persona analysis, spiritual profile, reading bill, or reading analysis from WeChat Read data."
agent_created: true
---

# 微信读书个人文字账单与精神侧写

## Overview

This skill generates a deeply personal, coldly analytical "spiritual profile" (精神侧写) report from a user's complete WeChat Read (微信读书) data. The report is structured as 4 pages, each with specific data requirements and analysis tasks, delivered as a single static HTML file with a vintage-paper aesthetic.

**Core principle**: Every judgment must be anchored in data. No empty praise, no motivational slogans, no pseudo-psychological jargon. The tone is that of an old physician writing a case file — precise, restrained, unflinching.

## Prerequisites

- The `weread-skills` skill must be loaded first for API calling conventions (`POST https://i.weread.qq.com/api/agent/gateway`, `Authorization: Bearer $WEREAD_API_KEY`, `skill_version: "1.0.6"`).
- `WEREAD_API_KEY` must be set as an environment variable. If not set, instruct the user to export it first.
- Read `references/weread_api_quickref.md` for the condensed API reference used in this skill.

---

## Part A: Data Collection Workflow

Execute API calls in this order. All requests use `curl` via Bash, with `POST https://i.weread.qq.com/api/agent/gateway`, header `Authorization: Bearer $WEREAD_API_KEY`, and `Content-Type: application/json`. Each request body MUST include `"skill_version": "1.0.6"`.

### A1. Overall Reading Stats

Call `/readdata/detail` with `mode=overall`:

```json
{"api_name":"/readdata/detail","mode":"overall","skill_version":"1.0.6"}
```

Extract: `totalReadTime`, `readDays`, `registTime`, `preferCategory`, `preferTime`, `preferAuthor`, `readStat`.

### A2. Annual Reading Stats (All Years)

Call `/readdata/detail` with `mode=annually` for each year from registration year to current year. Use `baseTime` as a timestamp within that year (e.g., mid-year). Extract for each year: `totalReadTime`, `readDays`, `readTimes` (monthly breakdown), `preferCategory`, `readStat`.

### A3. Monthly Reading Stats (All Months, Last 24 Months Minimum)

For each month in the last 24 months (or all months if data is limited), call `/readdata/detail` with `mode=monthly` and `baseTime` set to a timestamp within that month. Extract: `totalReadTime`, `readDays`, `readStat` (for 读完 count), `readLongest`.

### A4. Notebooks — All Books with Notes

Call `/user/notebooks` with pagination to get all books:

```json
{"api_name":"/user/notebooks","count":100,"skill_version":"1.0.6"}
```

Iterate using `lastSort` until `hasMore` is 0. For each book, record: `bookId`, `book.title`, `book.author`, `reviewCount`, `noteCount`, `bookmarkCount`, `markedStatus`, `sort`.

Identify the top 5-8 books by total notes (`reviewCount + noteCount + bookmarkCount`).

### A5. Detailed Notes for Top Books

For each of the top 5-8 books identified in A4:

**Bookmarks (highlights):**
```json
{"api_name":"/book/bookmarklist","bookId":"{bookId}","skill_version":"1.0.6"}
```

**Reviews/thoughts:**
```json
{"api_name":"/review/list/mine","bookid":"{bookId}","count":100,"skill_version":"1.0.6"}
```

Record all `markText` and `content` for analysis. Keep `chapterUid`, `chapterName`, `createTime` for cross-referencing.

### A6. Bookshelf (Optional, for Completeness)

```json
{"api_name":"/shelf/sync","skill_version":"1.0.6"}
```

Use for `finishReading` count verification and category distribution.

### A7. Book Info for Top Books

For books appearing in analysis, call `/book/info` to get author, category, publisher, intro:

```json
{"api_name":"/book/info","bookId":"{bookId}","skill_version":"1.0.6"}
```

---

## Part B: Writing Guidelines (Must Follow Throughout)

These are the **mandatory writing rules** that govern every word of the report. Violating any of them breaks the report's integrity.

### B1. Tone and Voice

- **Restrained, low-key, unsentimental.** Like an old physician writing a case file. Like an honest friend saying things you don't want to hear but need to hear.
- **Reference voices**: The restraint of Mu Xin's essays; the precision of Zhang Ailing's character studies; the calm of Camus writing about the absurd.
- **Iron law**: Every judgment must be supported by data. If the source is unclear, say nothing.

### B2. Absolutely Forbidden

The following are **banned** from every part of the report:

| Category | Examples |
|----------|----------|
| Motivational slogans | "相信自己", "勇敢前行", "未来可期" |
| Vague adjectives | "深邃", "丰富", "独特", "卓越" |
| Pseudo-psychological jargon | "全链路", "多维度", "认知迭代", "底层逻辑" |
| Empty flattery | "引发了深刻思考", "带来了精神的洗礼" |
| Excessive exclamation marks | Maximum 3 exclamation marks in the entire report |

### B3. Style Rules

- Each judgment must cite specific data or actual bookmark/review text.
- When speculating about the user's state of mind, phrase it as a detective's inference, not a fortune-teller's prophecy.
- Use concrete, sensory language. Not "you were anxious" but "at 2:47 AM, you highlighted this line in this chapter."
- Page 2 sections are capped at **200 characters each**. Brevity is precision.

---

## Part C: Report Structure — The Four Pages

### Page 1: 流水账 (The Ledger)
**Subtitle**: 数字是最诚实的证人

#### Section 1: 你这些年，水往哪里流了

Build a monthly data table with columns: 月份, 阅读时长, 读完本数, 书籍类型分布, 完读率, 平均阅读速度.

**Analysis tasks**:
- Identify the month with the most reading and the month with the least.
- For each extreme, infer the reason based on what was being read and what was highlighted that month.
- Write 1-2 sentences per extreme — detective, not fortune-teller.

Data sources: A3 monthly stats, cross-referenced with A5 bookmark/review timestamps.

#### Section 2: 在哪几扇门前，你站得最久

Identify the **3 books** with the most annotations (highest `reviewCount + noteCount + bookmarkCount`).

For each book:
- Select the **3 most revealing highlights or annotations**. These are NOT random — they must be the 3 that best represent what the user was truly thinking about in that book.
- Each must include the original text (source: chapter or page).
- End with one sentence: why did the user stand at this door for so long? Never say "引发了深刻思考."

Data sources: A5 `bookmarklist` + `review/list/mine`, A7 book info.

#### Section 3: 你书里反复出现的那个词

Scan ALL notes (highlights + reviews) across ALL books. Extract the **top 2 most frequent core words** (not stop words, not generic terms — words that carry psychological weight).

For each core word:
- Collect all highlights mentioning or related to this word across different books.
- Arrange them in a logical sequence — not keyword search results, but a chain that reveals the user's obsession.
- End with one sentence: What does it mean when these two words appear together on one person's bookshelf?

Data sources: A5 all bookmark text + review content.

---

### Page 2: 你是谁 (Who You Are)
**Subtitle**: AI 读完了你的书，它说它认识你了

**Strict rule**: Each of the 4 sections must be **≤200 characters** in Chinese. Fewer words, more impact.

#### Section 1: 给你的阅读方式起一个名字

Invent a unique reading personality type. Do NOT use existing labels or internet slang.

Based on: book list structure, highlight density distribution, annotation style and tone.

Content:
- Give it a name
- Describe core traits and typical behaviors
- Identify the specific blind spot this personality is born unable to see — precise like surgery, not vague like astrology

#### Section 2: 在所有写过字的人里，谁和你是一种动物

Among all writers in history, identify ONE whose reading taste, highlighting aesthetic, and annotation tone most closely matches the user's.

≤100 characters. Must cite specific user behavior data as evidence. Never say "you both love literature."

#### Section 3: 你在书页边缘留下的，是爪印还是求救信

Analyze highlighting behavior patterns:
- On what kind of sentences does the user tend to stop?
- Where in the book is highlighting densest (beginning? middle? certain chapters?)
- Is the user searching for answers, seeking resonance, seeking permission to remain confused, or seeking proof of having good taste?

Give evidence. Explain the reasoning.

Data sources: A5 highlight text content analysis + chapter distribution.

#### Section 4: 如果你是一本书，你会在哪种人的床头落灰

Bind the user's spiritual world into a physical book. Describe:
- Binding style
- Cover color
- Page material and smell
- The text on the obi (腰封): one sentence that captures what this book is, with a touch of self-deprecating humor. No motivational slogans.

---

### Page 3: 你不敢看的那面墙 (The Wall You Dare Not Look At)
**Subtitle**: 认知体检，建议独自阅读

Direct, unsparing tone. Not cruel, just accurate.

#### Section 1: 深夜翻书的那个你，在逃离什么

Based on the user's most frequent reading time periods (from `preferTime` in A1/A2) and the content read + highlighted during those periods:

- Reverse-engineer what state the user is usually in during those hours.
- Don't just say "tired" or "anxious" — be specific: what kind of anxiety, about what, evidenced by which line from which book.

Data sources: A1/A2 `preferTime`, A3 monthly data + A5 timestamps, book titles and highlight content during those hours.

#### Section 2: 你一直在渡的那条河

Search all annotations for question marks, expressions of confusion, implicit questioning. Find the one core puzzle that appears across different books and has never been answered by the user.

Write out:
- The question itself
- When it was first asked (timestamp)
- Whether it's still being asked
- Whether the user ever pretended to find an answer in some book

Data sources: A5 all `review/list/mine` content with question marks, confusion signals.

#### Section 3: 你的地图上，有多少地方还是一片空白

**Layer 1 — 你围着自己建的那道墙**: Describe the shape and material of the cognitive boundary the user's reading habits have built. What does this wall forever block from view?

**Layer 2 — 墙外的荒地**: Identify systematic knowledge blind spots — specific to domain/field. Explain how this blind spot has silently affected the user's understanding of books they've already read. "You thought you understood, but you only saw one side."

**Layer 3 — 三本你本能想放回书架的书**: Recommend 3 books the user NEEDS (not would like). For each, one sentence: where exactly will it make the user uncomfortable?

Data sources: A1/A2 category distribution analysis, gaps in categories, A4/A6 book list analysis.

---

### Page 4: 最后的话 (Last Words)
**Subtitle**: 报告到这里结束，但有些事没有结束

Low, unhurried tone. Like a letter written but not yet decided to send.

#### Section 1: 你在某个深夜写下的那句话

From all annotations and thought notes, find the one with the strongest literary tension or sharpest insight.

- Display it alone, with a blank line after.
- Write ≤50 characters: why this one, what makes it good, and — does the user know they wrote this?

Data sources: A5 all review content, evaluated for literary quality and insight depth.

#### Section 2: 如果他们都读过你这条批注

Pick 2-3 representative writers from the user's reading history. Imagine they happen to see one of the user's most controversial or intimate annotations.

Write a ≤150-character dialogue:
- Must have distinct personalities
- Must have disagreement
- One person must say something that silences another
- Do not make everyone agree the user is right

#### Section 3: 你走过那么多别人造的房间，最后留在哪里

A spiritual epitaph for the user's reading life so far. ≤100 characters.

Don't write about how many books were read or what was learned. Write: a soul walking through so many rooms built by others — what was it searching for, did it find it, and did it linger in any room longer than expected?

---

## Part D: HTML Output Specification

After completing all 4 pages of analysis, generate a single static HTML file. Write it to the current workspace as `wxread-report-{timestamp}.html`.

### D1. Design Tone

Quiet, restrained, with the friction of paper. Like a yellowed old book re-typeset. Not an app interface. Not a digital dashboard. Paper texture, ink weight.

### D2. Typography

- **Chinese body & headings**: Serif fonts — `"Noto Serif SC", "LXGW WenKai", "Source Han Serif SC", serif` (in that fallback order)
- **English/latin**: `"Lora", "EB Garamond", "Georgia", serif`
- **Forbidden**: Arial, Inter, Helvetica, or any sans-serif modern font
- Load fonts from Google Fonts CDN in the document `head`

### D3. Color Palette

| Element | Color Code | Description |
|---------|-----------|-------------|
| Background | `#F5F0E8` | Aged paper |
| Body text | `#2C2416` | Deep ink brown |
| Headings | `#1A1208` | Near-black |
| Blockquotes | `#8B7355` | Old hemp brown |
| Dividers | `#D4C5A9` | Dry leaf light brown |
| Accent/links | `#6B4226` | Dark umber |

**Forbidden**: High-saturation colors, gradients, modern drop shadows.

### D4. Layout Rules

- Body line-height: `1.9`
- Letter-spacing slightly widened: `letter-spacing: 0.03em`
- Page max-width: `720px`, centered with generous side margins
- Important quotes (epitaph, obi text, writer dialogue) use centered block layout with a 2px dark vertical line on the left
- No animations whatsoever
- Print-friendly: add `@media print` rules

### D5. Structure

Use the template from `assets/report_template.html` as the base. The HTML structure should follow these sections in order:

1. **header** — Report title, subtitle, date range
2. **Page 1** (`#page1`) — Flow ledger: monthly data table, extreme months analysis, top 3 books with highlights, core word analysis
3. **Page 2** (`#page2`) — Who you are: reading personality type, writer match, highlight behavior analysis, book metaphor
4. **Page 3** (`#page3`) — The wall: late-night analysis, unanswerable question, knowledge blind spots (3 layers)
5. **Page 4** (`#page4`) — Last words: best annotation, writer dialogue, spiritual epitaph
6. **footer** — Generation note and timestamp

Each page is separated by `div.page-divider` with centered asterisks.

### D6. Data Table Styling (Page 1, Section 1)

Use a clean, minimal table. Borders: `1px solid #D4C5A9`. Header row with slightly darker background. Alternating row backgrounds very subtly.

### D7. Highlight/Quote Styling

Individual highlights from books use `blockquote.highlight` with `p.highlight-text` (the quote) and `p.highlight-source` (book title and chapter).

The user's own annotations use `blockquote.annotation` with `p.annotation-text` and `p.annotation-source`.

### D8. Special Layout Blocks

For epitaph, obi text, and writer dialogue, use `div.accent-block` — centered with a 2px left border in `#6B4226`, max-width 85%, extra padding.

CSS for accent block:
```css
.accent-block {
  border-left: 2px solid #6B4226;
  padding-left: 1.5em;
  margin: 2em auto;
  max-width: 85%;
  text-align: center;
}
```

---

## Part E: Delivery

After generating the HTML:

1. Write the file to the workspace as `wxread-report-YYYY-MM-DD.html`.
2. Call `preview_url` with the file path to display it.
3. Call `deliver_attachments` to deliver the HTML file.
4. Append a note to the daily work log about the report generated.

---

## Part F: Error Handling

- If `WEREAD_API_KEY` is not set, tell the user to set it: `export WEREAD_API_KEY={your-key}` and stop.
- If any API call returns `errcode` ≠ 0, report the error in Chinese and stop.
- If the user has very little data (fewer than 5 books with notes, fewer than 10 total highlights), generate a shorter report but maintain the same tone. Add a note: "你的书架还很年轻。这份报告里更多的不是结论，是观察的起点。"
- If no data at all, inform the user and suggest they start reading and annotating.
