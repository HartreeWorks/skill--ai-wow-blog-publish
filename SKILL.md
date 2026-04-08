---
name: blog-publish
description: This skill should be used when the user says "publish", "publish mr", "pb mr", "blog-publish", "commit push", "blog-commit-push", or wants to publish or push a blog post. Routes automatically between full validation (new posts) and fast path (edits to already-published posts). "mr" means "most recently edited".
---

# Blog Publish Skill

Unified skill for publishing and pushing AI Wow blog posts. Automatically chooses the right workflow:

- **New post** (not yet in git): full validation—images, links, date update, commit, proofread, push
- **Edit** (already tracked): fast path—images, commit, push, proofread, push again if fixes found

## How to Use

### Option A: File Selection Mode (no file specified)
Invoke without a file path (e.g., "publish" or "blog-publish"). The skill will show uncommitted journal posts and let you select which to publish.

### Option B: Direct File Mode (file specified)
Provide a file path (e.g., "publish data/journal/2025-12-05-my-post.md"). The skill will process that specific post.

### Option C: Most Recently Edited Mode
Invoke with "most recently edited", "mr", or "pb mr" (e.g., "publish mr", "pb mr"). The skill will automatically find and publish the most recently modified journal post file.

## Workflow Steps

**AUTOMATION DIRECTIVE**: This is a fully automated workflow. Execute all steps sequentially without stopping for user confirmation, except when broken links are found or errors occur that require user intervention. The workflow should run from start to finish autonomously.

### 0. Mode Detection and File Selection

**Step 0a: Check for "Most Recently Edited" Mode**

If the user's input matches any of these patterns (case-insensitive):
- "most recently edited", "mr", "pb mr", "publish mr", "publish most recently edited"

Then find the most recently modified journal post (excluding drafts):

```bash
ls -t data/journal/*.md | grep -v '/_' | head -1
```

Output a confirmation: "Found most recently edited post: {filepath}"

**Step 0b: File Selection Mode (if no file specified and not "most recently edited")**

If no file path was provided by the user:

1. Run the shared listing script:
   ```bash
   bash .claude/scripts/list-unpublished.sh --all
   ```

2. Present the output to the user and ask: "Which posts would you like to publish? Enter numbers (e.g., 1, 3), a range (e.g., 1-3), or 'all'."

3. Parse the user's response and process each selected post sequentially

### 1. Validate the Blog Post

- Confirm the file path exists
- Read the markdown content
- **Draft Check**: If the post title (from frontmatter) contains "[Draft]", STOP and ask the user: "This post title contains '[Draft]'. Are you sure you want to publish it?" Only proceed if the user confirms.
- Extract image references using regex: `<Image src="([^"]+)"`

### 2. Validate Images

For each image found:
- Check if the file exists at `public/static/images/blog/{filename}`
- If any image is missing, alert the user and EXIT

### 3. Determine Workflow

Check if the blog post file is already tracked in git:

```bash
git ls-files --error-unmatch {blog_post_path}
```

- **Not tracked (new file)** → action is "publish", follow the **New Post** path
- **Already tracked** → action is "edit", follow the **Edit** path

---

## New Post Path (first-time publish)

### N0. Resolve Link Placeholders

Scan the blog post for markdown links where the URL is literally `LINK`:
- Pattern: `[link text](LINK)` (case-sensitive)

For each placeholder found:
1. List all journal post filenames: `ls data/journal/*.md | grep -v '^_'`
2. Match the link text against filenames (slug substring) and post titles (frontmatter `title:` field)
3. **Single match:** replace `LINK` with `/journal/{slug}` automatically
4. **Multiple matches:** present candidates and ask user to choose
5. **No match:** ask user for the URL, or 'skip' to leave as-is

**All placeholders must be resolved before proceeding.** If any remain unresolved after user interaction, EXIT with an error.

Track all resolved placeholders for the post-push report.

### N1. Check and Fix Links

Run the link checker:

```bash
python3 .claude/skills/check-broken-links/check_links.py {blog_post_path}
```

**Internal Absolute Links (auto-fix):**
- If `internal_absolute` array is not empty, automatically convert to relative links
- Example: `https://wow.pjh.is/journal/my-post` → `/journal/my-post`

**Broken Links:**
- If there are broken links, report them to the user
- Only fix automatically if the correct link is obvious (e.g., typos, clear patterns)
- Otherwise, ask the user whether to fix them or proceed

### N2. Update Date

Extract the date from the filename prefix (YYYY-MM-DD) and compare it to today's date.

If the date does NOT match today's date:
1. Update the `date` field in the YAML frontmatter to today's date (match the existing format)
2. Rename the file to use today's date prefix:
   ```bash
   mv data/journal/YYYY-MM-DD-slug.md data/journal/{today}-slug.md
   ```
3. Update the `blog_post_path` variable for all subsequent steps
4. Output: "Updated post date from YYYY-MM-DD to {today} (filename and frontmatter)"

Do this automatically without asking for confirmation.

### N3. Stage and Commit

Stage the blog post and all referenced images:

```bash
git add {blog_post_path}
git add public/static/images/blog/{image1}
# ... etc
```

Commit:

```bash
git commit -m "content: publish {post-slug}"
```

### N4. Proofread

Proofread the blog post for essential errors only. Check for:

1. **Grammar errors** - subject-verb agreement, tense issues, sentence fragments, missing articles
2. **Spelling mistakes** - use British English spelling ("focussed" not "focused", "colour" not "color", "organise" not "organize")
3. **Punctuation issues** - missing/incorrect commas, periods, apostrophes
4. **Footnote numbering errors** - duplicate or skipped footnote numbers

**Skip these areas** (preserve exactly as written):
- Content inside `<Prompt>` tags
- Content inside `<Prompt />` component attributes

**Execution:**
1. Read the blog post file
2. If errors found: Apply fixes immediately using the Edit tool (do NOT ask permission)
3. Output minimal report: "Applied [N] fix(es): [brief description]" or "No errors found."

### N5. Commit Proofread Changes (if any)

If the blog post was modified by proofreading:

```bash
git add {blog_post_path}
git commit -m "content: proofread {post-slug}"
```

### N6. Push and Complete

```bash
git push
```

If any link placeholders were resolved, output a report:

```
Resolved link placeholders:
  1. "link text" → /journal/{slug} ({filename})
```

**Title review:** Before finishing, review the post title. If you have good ideas for making it clearer or better communicating the value proposition, state up to three suggestions with brief reasoning. If the current title is already strong, say so and move on.

"Published: https://wow.pjh.is/journal/{post-slug}

Would you like me to:
1. Run this by your editor (/blog-edit)
2. Run a fact check (/fact-check)
3. Both"

---

## Edit Path (already-published post)

### E1. Stage and Commit

Stage the blog post and all referenced images:

```bash
git add {blog_post_path}
git add public/static/images/blog/{image1}
# ... etc
```

Commit:

```bash
git commit -m "$(cat <<'EOF'
content: edit {post-slug}

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### E2. Push

```bash
git push
```

### E3. Proofread

Run the same proofreading checks as N4 above (grammar, spelling, punctuation, footnotes). Apply fixes immediately if found.

### E3b. Resolve Link Placeholders

Same as N0 above: scan for `[link text](LINK)` patterns, resolve against journal post filenames/titles. All placeholders must be resolved before proceeding—EXIT if any remain unresolved.

### E4. Check Changed Links

Only check links that were added or modified in the edit. Extract them by diffing against the previous commit:

```bash
git diff HEAD~1 -- {blog_post_path} | grep '^+' | grep -oE 'https?://[^)>"'\'' ]*'
```

If this produces URLs, check each one:

```bash
python3 .claude/skills/check-broken-links/check_links.py {blog_post_path} --urls-only
```

If `--urls-only` is not supported, manually verify each extracted URL using WebFetch or curl. For internal absolute links (wow.pjh.is), auto-fix to relative. For broken external links, report to the user and ask whether to fix or proceed.

If no new/changed URLs were found in the diff, skip this step.

### E5. Commit and Push Fixes (if any)

If proofreading or link fixes modified the blog post:

```bash
git add {blog_post_path}
git commit -m "content: proofread {post-slug}"
git push
```

### E6. Complete

If any link placeholders were resolved, output a report:

```
Resolved link placeholders:
  1. "link text" → /journal/{slug} ({filename})
```

**Title review:** Before finishing, review the post title. If you have good ideas for making it clearer or better communicating the value proposition, state up to three suggestions with brief reasoning. If the current title is already strong, say so and move on.

"Pushed: https://wow.pjh.is/journal/{post-slug}

Would you like me to:
1. Run this by your editor (/blog-edit)
2. Run a fact check (/fact-check)
3. Both"

---

## Error Handling

- **Missing images**: Alert user with list of missing files and EXIT
- **Broken links**: Report to user and ask whether to fix or proceed
- **No git changes**: Alert user that there are no changes to commit
- **Proofread tool errors**: Show the error output but continue with push
- **Unresolved LINK placeholders**: Fatal error—EXIT and do not proceed with publishing
- **Push errors**: Show error and let user resolve manually

## Notes

- Extract just the slug from the filename (remove date prefix and .md extension) for commit messages
- Use `git ls-files --error-unmatch {path}` to check if a file is tracked (exits with 0 if tracked, non-zero if not)
- The blog-edit skill provides style and clarity suggestions beyond basic proofreading
