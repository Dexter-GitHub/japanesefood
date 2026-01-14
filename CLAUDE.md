# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
npm run dev      # Start dev server at localhost:4321
npm run build    # Build production site to ./dist/
npm run preview  # Preview built site locally
```

## Architecture

This is an Astro 5 static site blog project using Content Collections for structured content.

### Key Directories

- `src/content/blog/` - Blog posts as Markdown/MDX files
- `src/pages/` - File-based routing (each file = one route)
- `src/components/` - Reusable Astro components
- `src/layouts/` - Page layout templates
- `src/consts.ts` - Global site constants (SITE_TITLE, SITE_DESCRIPTION)

### Content Collections

Blog posts are defined in `src/content.config.ts` with this schema:
- `title` (required): Post title
- `description` (required): Post description
- `pubDate` (required): Publication date
- `updatedDate` (optional): Last updated date
- `heroImage` (optional): Featured image

### Routing

- `/` - Home page (`src/pages/index.astro`)
- `/about` - About page (`src/pages/about.astro`)
- `/blog` - Blog listing (`src/pages/blog/index.astro`)
- `/blog/:slug` - Individual posts (`src/pages/blog/[...slug].astro`)
- `/rss.xml` - RSS feed (`src/pages/rss.xml.js`)

### Integrations

- `@astrojs/mdx` - MDX support for interactive markdown
- `@astrojs/sitemap` - Auto-generated sitemap
- `@astrojs/rss` - RSS feed generation
- `sharp` - Image optimization

## Code Style

- Use 4 spaces for indentation

---

## 블로그 글 작성 규칙

이 블로그는 **일식 수익화 블로그**입니다. SEO 최적화를 위해 아래 규칙을 따릅니다.

### "새 글 작성" 명령어

사용자가 "새 글 작성"을 입력하면 다음 규칙에 따라 새로운 일식 관련 글을 작성합니다.

### 글 작성 규칙

1. **분량**: 최소 5000자 이상
2. **말투**: AI 느낌이 나지 않는 자연스러운 문체
3. **이미지**: Unsplash에서 해당 일식과 관련된 이미지를 1개 이상 삽입
    - 형식: `![이미지 설명](https://images.unsplash.com/...)`
4. **파일 위치**: `src/content/blog/` 디렉토리에 `.md` 파일로 저장
5. **파일명**: 영문 슬러그 형태 (예: `sushi-guide.md`)
6. **주제**: 매번 새로운 일식 주제 선정 (중복 금지)

### 글 구조 (Frontmatter)

```yaml
---
title: "글 제목"
description: "SEO용 설명 (150자 내외)"
pubDate: "YYYY-MM-DD"
thumbnailUrl: "https://images.unsplash.com/..." (목록 썸네일용, 필수)
---
```

### SEO 최적화 포인트

- 제목에 핵심 키워드 포함
- 소제목(H2, H3)을 적극 활용
- 자연스러운 키워드 배치
- 독자에게 유용한 정보 제공 (레시피, 역사, 팁 등)
