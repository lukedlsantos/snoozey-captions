---
name: snoozey-captions
description: >-
  Write the Instagram caption: the line that survives the "... more" cut, the
  body, the single ask, the search phrases and up to five hashtags, then lint it
  against the feed's real truncation. Use when the user says "write the
  caption", "caption this", "what do I put in the description", has a Reel or
  carousel ready and needs the text, or asks about hashtags. Also writes the
  version for each of the brand's other apps: the TikTok caption, the YouTube
  Shorts title and description, and the X and Threads posts.
---

# Captions

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-de-slop` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

The feed shows about 125 characters of a caption, then hides the rest behind
"... more". Most captions spend those characters on a greeting, an emoji or a
hashtag, and nobody taps. This writes the caption around that cut.

```bash
python3 ~/.claude/skills/snoozey-captions/caption.py caption.txt
python3 ~/.claude/skills/snoozey-captions/caption.py caption.txt --keywords "lead routing,website redesign"
```

It prints the caption the way the feed does: the visible window in a box,
the rest behind the tap. Read the box before anything else.

## First, which job is it

**Job A: the video already hooked them.** A Reel carries its own hook. The
caption does not compete with it: it gives the context, the search phrases and
the ask.

**Job B: the caption is the hook.** A photo, or a carousel whose cover has
already used its six words. Line one works like a Reel hook: the viewer's
problem, concrete, cut at a cliff, not mid-clause.

Say which job you are writing and why.

## Before you write

**Research first.** If the brand folder has a `research/` folder, read the newest entries of `research/trends.md` (what people asked and argued about in the last 30 days on Reddit, YouTube and Hacker News) and `research/learnings.md` (which posts got replies this week), plus `facts.md` for what may be said about the person. Use them for angles, hooks and questions, never as facts about the brand, and never quote the people in them.

Load the brand (`python3 ~/.claude/skills/snoozey-brand-setup/brand.py path`; read `brand.md`):
the voice, the keyword, where the bio link goes, emoji habit. Read
`voice.md` too if it exists: write like "Their words", never reuse "Rejected
wording".

If `brand.json` lists more apps in `"platforms"`, write one version per app,
using `~/.claude/skills/snoozey-brand-setup/apps.md` and the guide in `apps/` for each app:

- **TikTok:** a short caption, search phrase first, three to five specific
  hashtags.
- **YouTube Shorts:** a title (problem first, under 60 characters when
  possible) and a short description with the hashtags.
- **X:** a post of the idea, not a caption: under 280 characters, first line
  carries it, any link in a reply.
- **Threads:** a post of the idea in the person's speaking voice, under 500
  characters, one topic tag.

Each is written for its app, never another app's text pasted across.
`caption.py` lints the Instagram caption. Count the others' characters
(`python3 -c "import sys;print(len(sys.stdin.read().strip()))" < post.txt`)
and check them in each app's preview. Every version goes through
`/snoozey-de-slop` and `brand.py check`.

## The shape

```
line one   up to 125 characters. Job A: the context and the ask, plainly.
           Job B: the hook. Never a greeting, hashtag or emoji first.
body       two to six short paragraphs, a blank line between. The search
           phrases live here, as sentences a person would write.
the ask    one: comment the keyword, save it, or DM.
hashtags   up to five, own line at the bottom, or none.
```

The limit is 2,200 characters. A caption that earns the tap and delivers 600
beats one that delivers 1,800.

## Hashtags and search

Hashtags are labels now, not reach. Instagram capped them at five per post in
December 2025, and the linter fails more than five. `#viral`, `#fyp` and
`#explorepage` describe nothing; cut them.

Search reads the caption text. So the phrase a buyer would type ("website
redesign", "lead routing") goes in the body as words in a normal sentence,
not as a hashtag. Ask for two or three, then pass them with `--keywords`.

Platform numbers move. If something here contradicts what Instagram does
today, Instagram is right; update this file.

## Rules

- No link in the caption; it is not clickable. Bio, or DM.
- One ask. `caption.py` counts them.
- The keyword is one word people can type, no spaces, and it is said in the
  video too.
- Emoji as punctuation at most. The linter flags more than 4 per 100
  characters.
- Alt text for every carousel and photo. Write it.

## Running it

1. Decide Job A or B and say which.
2. Draft in the brand's voice, problem first.
3. `/snoozey-de-slop` it. Captions are short, so stock phrasing is loud.
4. `caption.py` with the search phrases. Fix every FAIL; decide each WARN out
   loud.
5. `python3 ~/.claude/skills/snoozey-brand-setup/brand.py check caption.txt`, then
   `python3 ~/.claude/skills/snoozey-de-slop/facts.py caption.txt`.

## Hand back

The caption in a copy-ready block (one block per app, labelled with the app's
name, when the brand posts to more than Instagram), then:

```
caption · job A · reel carries the hook
  visible     118 of 125 characters before the cut
  ask         comment AUDIT
  search      "lead routing" in paragraph two
  hashtags    3
  checks      linter ready · polish pass · brand check pass · facts traced
```

Nothing is posted. The user pastes it.
