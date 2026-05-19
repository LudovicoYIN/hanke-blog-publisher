# Halo Blog Publisher

Claude Code skill for publishing and managing blog posts on [Halo](https://halo.run) via REST API.

## Setup

1. Copy `.env` and fill in your credentials:
   ```
   HALO_BASE_URL=https://your-halo-site.com
   HALO_PAT=pat_eyJ...
   ```
   Get your PAT from Halo Console → User Center → Personal Tokens.

2. Install the skill in Claude Code.

## What it does

- Publish new articles (HTML or Markdown)
- Update and delete existing posts
- Manage categories and tags
- Create drafts and schedule posts
- Read posts from Markdown files or user descriptions

## API

This skill uses Halo 2.x REST API (paths prefixed with `/apis/`).
