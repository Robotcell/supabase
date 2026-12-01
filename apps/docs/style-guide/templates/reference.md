# Reference template

**Category:** Concept content.

**Reader question:** "What is the value or limit?" A Fact, as a table or a heading per entry ([Information types](../03-page-structure.md#information-types)), with no context, use cases, or procedure.

A reference page is a lookup page, such as a table of limits or a list of error codes. The reader arrives to find one entry, not to read the page.

Split when the page passes about 30 entries: give each category its own page, such as Auth limits and Storage limits, and link the pages to each other.

## Frontmatter

- `title`: a noun phrase, 35 characters or fewer, naming what the page lists, such as `Auth rate limits`. Name the product when the noun alone is ambiguous, per [Title](../03-page-structure.md#title).
- `description`: one sentence of 150 to 160 characters naming what the reader can look up.

## Choose a format

Docs search returns each heading as its own result, with an anchor other pages can link to. A table row has neither. Pick the format for each set of entries. A page can use both, such as a table of limits followed by a heading for each limit error.

| If the entries                                                                  | Use                 |
| ------------------------------------------------------------------------------- | ------------------- |
| Need more than a cell each, such as a cause and a solution                      | A heading per entry |
| Are names a reader searches for or links to, such as an error code or a setting | A heading per entry |
| Are short values compared on the same attributes, such as limits by plan        | A table             |

## Headings, in order

1. **Required**: Intro line, no heading, in one sentence that says what the page lists. If the reader can change these values, add a second sentence that links to where, such as a how-to guide or a Dashboard page.
2. **Required**: The entries, under an H2 for each set, such as `## Limits by plan` or `## Error codes`. A table has a header row, one row per entry, short cells, and an intro line before it, per [Tables](../02-elements.md#tables). Render a value that lives in `packages/shared-data` with `<SharedData>` instead of typing it.
3. **Optional**: Notes, as a list under a lead-in sentence. A note is a fact that qualifies more than one entry, such as the error a reader gets past any limit. A note past two sentences is context, so move it to an explainer and link to it.
4. **Optional**: `## Related resources`: the how-to guides that change these values first, then explainers, each with a reason. Last on the page.

## Categorize and chunk entries

The right-hand table of contents lists H2 and H3 headings only, so keep entries out of it once there are many:

- **Six or fewer entries in a set**: each entry is an H3.
- **More than six**: group them into four to six categories, per [Chunking](../03-page-structure.md#chunking). Each category is an H3, and each entry is an H4. A category holds any number of entries, per the lookup exception in Chunking. Name a category for what the reader knows when they arrive, such as the HTTP status or the service that returned the error.
- **Within a category**: order entries the way readers look them up, such as alphabetically or by code.

Write an entry's heading as the identifier the reader sees, such as `` `IDLE_TIMEOUT` ``. Give every entry the same labeled parts, in the same order. Changing an existing heading's level keeps its anchor, but renaming it breaks links.

## Examples

A table, worked from [Rate limits](/docs/guides/auth/rate-limits) and cut to two rows:

```md
The following table lists the rate limits that Supabase Auth applies to each endpoint. To change a limit, open [**Authentication** > **Rate Limits**](/dashboard/project/_/auth/rate-limits) in your project.

| Operation      | Path              | Limited by | Customizable | Default                                                                                                       |
| -------------- | ----------------- | ---------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| Token requests | `/auth/v1/token`  | IP address | Yes          | <SharedData data="config">auth.rate_limits.token_refresh.requests_per_five_minutes</SharedData> per 5 minutes |
| Verification   | `/auth/v1/verify` | IP address | Yes          | <SharedData data="config">auth.rate_limits.verification.requests_per_five_minutes</SharedData> per 5 minutes  |
```

A heading per entry, worked from [Edge Functions error codes](/docs/guides/functions/error-codes), which has more than six codes:

```md
### Request errors

#### `INVALID_URL`

**Cause:** The platform rejected a malformed URL.

**Solution:** Call the function with a valid [URL](https://developer.mozilla.org/en-US/docs/Web/API/URL/URL).
```

## Not recommended and Recommended

- **Not recommended**: A table of 80 error codes. **Recommended**: An H4 per code under four to six H3 categories.
- **Not recommended**: A `curl` command that updates a limit. **Recommended**: A link to the how-to guide that changes it.
- **Not recommended**: `Defaults to 30 requests per hour`, typed by hand. **Recommended**: The value rendered from `<SharedData>`.

## Checklist

- [ ] One lookup subject, no context, use cases, or procedure, and an intro line that says what the page lists.
- [ ] Each set of entries uses the format the rubric picks, and a table has a header row and short cells.
- [ ] Past six entries in a set, entries are H4s under four to six H3 categories, in lookup order, with the same labeled parts.
- [ ] Past about 30 entries, the page is split by category. Related resources come last, each with a reason.
