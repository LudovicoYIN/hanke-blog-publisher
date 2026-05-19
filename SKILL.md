---
name: blog-publisher
description: Publish and manage blog posts on Halo (https://halo.run) via REST API. Use when the user wants to publish an article, create a draft, update a post, manage categories/tags, or do anything with their Halo blog. Supports Markdown files and free-text content. Triggers: "publish a post", "create a draft", "update my blog", "add an article", "post to my blog", "manage blog", "Halo blog".
compatibility: requires environment variables HALO_BASE_URL and HALO_PAT (read from .env file)
---

# Halo Blog Publisher

Publish and manage blog posts on a Halo 2.x site via its REST API.

## Setup

Before any operation, read the `.env` file to get credentials:

```
HALO_BASE_URL=https://your-halo-site.com
HALO_PAT=pat_eyJ...
```

If `.env` doesn't exist or variables are missing, ask the user for their Halo site URL and Personal Access Token (PAT). The PAT is created in Halo Console → User Center → Personal Tokens.

All API calls use:
- **Auth**: `Authorization: Bearer <HALO_PAT>`
- **Content-Type**: `application/json`

## Core API Reference

### Posts

**List all posts** — `GET /apis/content.halo.run/v1alpha1/posts`

**Get single post** — `GET /apis/content.halo.run/v1alpha1/posts/{name}`  
(name is the post's metadata.name, e.g. a UUID or custom slug-name)

**Create post** — `POST /apis/content.halo.run/v1alpha1/posts`

Required body:
```json
{
  "apiVersion": "content.halo.run/v1alpha1",
  "kind": "Post",
  "metadata": { "name": "unique-post-name" },
  "spec": {
    "title": "文章标题",
    "slug": "article-slug",
    "deleted": false,
    "publish": false,
    "pinned": false,
    "allowComment": true,
    "visible": "PUBLIC",
    "priority": 0,
    "excerpt": { "autoGenerate": true }
  }
}
```

Important fields:
- `spec.deleted` — REQUIRED, set to `false`
- `spec.publish` — `false` = draft, `true` = published
- `spec.visible` — `"PUBLIC"` or `"PRIVATE"`
- `spec.slug` — URL path segment, use kebab-case
- `spec.categories` — array of category UUIDs (optional)
- `spec.tags` — array of tag UUIDs (optional)
- `spec.cover` — cover image URL (optional)
- `spec.template` — custom template name, or `""` for default

**Update post** — `PUT /apis/content.halo.run/v1alpha1/posts/{name}`  
Always GET the current post first, merge your changes into the full object, then PUT. Include all fields from the current state plus your modifications.

**Delete post** — `DELETE /apis/content.halo.run/v1alpha1/posts/{name}`

### Content (Snapshots)

Halo stores post content in separate Snapshot resources, not directly in the Post.

**Create snapshot** — `POST /apis/content.halo.run/v1alpha1/snapshots`

```json
{
  "apiVersion": "content.halo.run/v1alpha1",
  "kind": "Snapshot",
  "metadata": {
    "name": "snapshot-unique-name",
    "annotations": { "content.halo.run/keep-raw": "true" }
  },
  "spec": {
    "subjectRef": {
      "group": "content.halo.run",
      "kind": "Post",
      "name": "{post-metadata-name}",
      "version": "v1alpha1"
    },
    "rawType": "HTML",
    "rawPatch": "<p>HTML content here</p>",
    "contentPatch": "<p>HTML content here</p>",
    "owner": "{username}",
    "contributors": ["{username}"]
  }
}
```

- `rawType` — `"HTML"` or `"MARKDOWN"`
- `rawPatch` — the raw content
- `contentPatch` — processed content (same as rawPatch for simple HTML)
- `subjectRef.name` — must match the post's `metadata.name`

After creating the snapshot, update the post with the snapshot reference:
```json
{
  "spec": {
    "baseSnapshot": "{snapshot-name}",
    "headSnapshot": "{snapshot-name}",
    "releaseSnapshot": "{snapshot-name}"
  }
}
```

### Categories

**List categories** — `GET /apis/content.halo.run/v1alpha1/categories`

**Create category** — `POST /apis/content.halo.run/v1alpha1/categories`
```json
{
  "apiVersion": "content.halo.run/v1alpha1",
  "kind": "Category",
  "metadata": { "name": "category-name" },
  "spec": {
    "displayName": "分类显示名",
    "slug": "category-slug",
    "description": "Description",
    "cover": "",
    "template": "",
    "priority": 0,
    "children": []
  }
}
```

### Tags

**List tags** — `GET /apis/content.halo.run/v1alpha1/tags`

**Create tag** — `POST /apis/content.halo.run/v1alpha1/tags`
```json
{
  "apiVersion": "content.halo.run/v1alpha1",
  "kind": "Tag",
  "metadata": { "name": "tag-name" },
  "spec": {
    "displayName": "标签显示名",
    "slug": "tag-slug",
    "color": "#fa541c",
    "cover": ""
  }
}
```

## Workflow: Publishing an Article

### Step 1: Collect content

If the user provides a `.md` file, read it. If they describe what they want, draft the HTML content.

### Step 2: Generate metadata

Agree with the user on: title, slug, categories, tags, draft-or-publish.

### Step 3: Look up categories and tags

List existing categories/tags. If the user wants new ones, create them.

### Step 4: Create the post

POST to `/posts` with `publish: false` (draft first).

### Step 5: Create the snapshot

POST to `/snapshots` with the HTML/Markdown content, referencing the post name.

### Step 6: Update to publish

PUT to `/posts/{name}` adding `baseSnapshot`, `headSnapshot`, `releaseSnapshot`, and `publish: true`. Include `publishTime` with the current UTC timestamp.

### Step 7: Confirm

Show the user the published article URL: `{HALO_BASE_URL}/archives/{slug}`

## Markdown to HTML

When converting user-provided Markdown to HTML for the snapshot:
- Use Python's `markdown` library if available, or a simple converter
- Wrap paragraphs in `<p>` tags, headings in `<h2>`/`<h3>`, etc.
- For quick conversion: `python3 -c "import markdown; print(markdown.markdown(open('file.md').read()))"`

## curl Quick Reference

```bash
# Auth header
AUTH="Authorization: Bearer $HALO_PAT"
BASE="$HALO_BASE_URL"

# Create post
curl -s -X POST "$BASE/apis/content.halo.run/v1alpha1/posts" \
  -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"apiVersion":"content.halo.run/v1alpha1","kind":"Post","metadata":{"name":"my-post"},"spec":{...}}'

# Create snapshot  
curl -s -X POST "$BASE/apis/content.halo.run/v1alpha1/snapshots" \
  -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"apiVersion":"content.halo.run/v1alpha1","kind":"Snapshot","metadata":{"name":"snap-1","annotations":{"content.halo.run/keep-raw":"true"}},"spec":{...}}'

# Update post
curl -s -X PUT "$BASE/apis/content.halo.run/v1alpha1/posts/my-post" \
  -H "$AUTH" -H "Content-Type: application/json" \
  -d '{...full post object with snapshot refs and publish:true...}'

# List categories
curl -s "$BASE/apis/content.halo.run/v1alpha1/categories" -H "$AUTH"

# List tags
curl -s "$BASE/apis/content.halo.run/v1alpha1/tags" -H "$AUTH"
```
