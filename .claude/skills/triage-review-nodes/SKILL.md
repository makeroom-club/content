# triage-review-nodes

Triage and publish link nodes submitted by members (via the Discord Link Aggregator bot) that are sitting in `review` visibility. The goal is to curate them into the right place in the library, improve their metadata, and publish them so the community can discover them.

## What Makeroom likes to bookmark

Study the existing content before triaging — the community has a clear taste. Sampling from the library as of 2026-06-09:

**Cool Libraries** — novel or niche frontend/backend libraries with a distinct angle, not just "another component kit":
- ArrowJS (UI framework for the agentic era), NumberFlow (animated number transitions), react-grid-layout, React Bits

**Tech and Systems** — developer tools and interesting infrastructure, especially things makers actually reach for:
- Ghostty (GPU-accelerated terminal), exe.dev (persistent VMs via SSH), Sprites (stateful sandboxes), Kando (pie menu launcher), code.storage

**Articles** — long-form reads that challenge assumptions, tech criticism, policy, niche interests:
- "Ad-tech is fascist tech" (Cory Doctorow), OPSEC guide, "How a flawed idea is teaching millions of kids to be poor readers", EU tech sovereignty

**Papers and Studies** — actual research, arxiv papers, studies with real findings:
- "AI Tools Slowed Down Experienced Developers" (arxiv), "LLMs are Bayesian, in Expectation", Inverse Occam's razor

**Language Models** — AI infrastructure and agent tooling, not hype:
- E2B (enterprise agent cloud), Prime Intellect (open stack for self-improving agents), LLM Gateway

**Cool Websites** — visually or conceptually interesting URLs:
- Penderecki's Garden (composer's website), Artiry (global graphic art discovery), cleartxt

**Design > Websites** — sites worth looking at *as design references*: portfolios of notable creatives, product landing pages with strong visual direction, anything that raises the bar for what a website can look like:
- Marcin Ignac (creative coder portfolio), Raffael Stüken (designer portfolio), Analogue (3D product design), Cult of the North, Opal Electronics, Kura Kura Beer (Bali craft beer with striking tropical aesthetics), various well-crafted startup landing pages

**Design > Resources** — inspiration galleries, typography, design systems, and reference tools aimed at designers (not code):
- Awwwards, Siteinspire, Mobbin (mobile UI/UX), footer.design, component.gallery, Web Interface Guidelines, Design Systems Repo, Departure Mono (typeface), Brand Archive

**The pattern:** technically creative, opinionated, or niche. Things that make an engineer say "oh that's clever" or a designer say "I need to bookmark this." Not mainstream press releases, not generic aggregators, not social media ephemera. The community is makers, engineers *and* designers — visual quality and craft matter as much as technical novelty.

---

## When to invoke

Run this skill when asked to:
- "organise the in-review submissions"
- "triage review nodes"
- "process the queue"
- "publish pending links"

## Step-by-step workflow

### 1. Survey the instance and the queue

Run these in parallel to understand context:

```bash
sd info                                # site theme and name
sd node tree                           # available parent directories
sd node list --visibility review --format json   # nodes awaiting triage
```

### 2. Fetch unknown URLs to understand content

Many review nodes arrive with raw URLs as their name because the link metadata wasn't scraped. Fetch the URL to read the page title and summary:

```bash
# WebFetch in Claude, or use curl/wget for accessible pages
# Reddit and X/Twitter URLs often block automated access — infer from URL path instead
```

**Inference tips when fetch fails:**
- Reddit URL path often describes the thread: `/r/germany/comments/18qcc10/whats_up_with_the_poop_shelf/` → cultural/humour topic
- GitHub URLs expose the repo description in the node's `description` field
- fixupx.com is an open Twitter embed frontend; username gives a genre clue
- klipy.com is a GIF platform

### 3. Map each node to a parent directory

For **makeroom.club**, the tree (as of 2026-06-09) is:

| Parent slug | Use for |
|---|---|
| `design` | Top-level design category — don't place links directly here, use children |
| `websites` | Notable websites worth looking at *as design references* — portfolios, landing pages, creative direction |
| `resources` | Design tools, galleries, typography, design systems, inspiration collections |
| `web-development` | Broader web dev category |
| `cool-libraries` | Frontend/backend libraries and frameworks |
| `web-development-tools` | Dev tools |
| `web-development-resources` | Web dev learning resources |
| `papers-and-studies` | Academic or research papers |
| `articles` | News articles and blog posts |
| `language-models` | AI/LLM related |
| `tech-and-systems` | Tech infrastructure, privacy, security |
| `computers` | Computer hardware, OS |
| `random-fun-stuff` | Humour, culture, miscellaneous |
| `cool-websites` | Fun/interesting URLs (under random-fun-stuff) |
| `storyden` | Storyden product listings (internal) |

Always run `sd node tree` first — the tree evolves as new directories are added.

### 4. Fetch the page content

Before updating metadata, try to fetch the URL to read the actual content and assess design quality. Use WebFetch (or spawn an agent with browser access for JS-heavy pages). Anti-bot blocks are common — if you're blocked, skip and note it.

```
WebFetch: <url>   # try this first
# if blocked (403, 402, redirect to login) → skip content, proceed with metadata only
```

**When fetching, evaluate:**
- **Content relevance**: Is this interesting to makers, engineers, or designers?
- **Design quality** (for websites/landing pages): What visual or design qualities make this worth bookmarking? Look for strong aesthetics, typography, color work, layout sophistication, visual direction, and craft.

**Per-source fetch behaviour:**
- **GitHub** — usually fetchable; repo description is often already in the node's `description` field
- **EC/government/news sites** — usually fetchable
- **Product landing pages and commercial sites** — fetch to evaluate design merit before deciding to keep or delete
- **Reddit** — frequently blocked; infer from URL path and skip content field
- **X/Twitter / fixupx.com** — delete the node (see below), don't bother fetching
- **Paywalled articles** — skip content, note in description that it may be paywalled
- **Generic GIF/meme aggregators** — delete the node (see below)

### 5. Update node metadata and content

For each node, set:
- **name**: human-readable title (not a raw URL)
- **description**: one or two sentences explaining what the link is and why it's interesting
- **tags**: comma-separated lowercase keywords
- **content**: a short HTML overview of what the page is about, written from what you fetched — skip if you couldn't fetch

```bash
sd node update "<slug>" \
  --name "Human Readable Title" \
  --description "What this is and why it matters." \
  --tags "tag1,tag2,tag3" \
  --markdown --content "A short overview of what the page contains and why it's relevant to the Makeroom community."
```

Pass `--markdown` so you can write plain prose; the CLI converts it to HTML before sending.

If the fetch was blocked and you have no content to write, omit `--content` entirely — an empty content field is better than a placeholder.

**For Design > Websites descriptions**, emphasize visual and design qualities rather than just what the site sells. Focus on:
- Visual aesthetic and brand direction (e.g., "warm tropical aesthetics", "bold minimalism")
- Typography and composition choices
- Color strategy and palette
- Layout sophistication and user experience design
- What design principle or craft it demonstrates

Example good description: *"A striking landing page for a craft beer brand in Bali. Combines warm tropical aesthetics with premium craft positioning, featuring bold typography, modular content sections, and seamless product showcase design."*

Example weak description: *"A beer company website."*

**Tagging conventions for makeroom:**
- Source type: `reddit`, `github`, `article`
- Design tags: `landing-page`, `portfolio`, `typography`, `branding`, `design`, `e-commerce`, `ux`
- Tech area: `ios`, `privacy`, `security`, `vue`, `nuxt`, `tailwind`, `frontend`, `open-source`
- Topic: `eu`, `policy`, `ai`, `culture`, `humor`, `gaming`, `music`

### 6. Move to the right parent

```bash
sd node move "<slug>" --parent <parent-slug>
```

Move multiple nodes to the same parent at once:

```bash
sd node move slug-1 slug-2 slug-3 --parent random-fun-stuff
```

Or pipe from a filtered list:

```bash
sd node list --visibility review --link-domain tenor.com --format jsonl \
  | sd node move --parent random-fun-stuff --from-stdin
```

### 7. Publish

Publish individual nodes or batch them:

```bash
sd node visibility slug-1 slug-2 slug-3 slug-4 published
```

Pass as many slugs as needed before the final `published` argument.

### 8. Verify

```bash
sd node tree          # confirm nodes appear under correct parents
sd node list --visibility review --format json   # should be empty (or reduced)
```

## Key sd commands for this task

```bash
# List by visibility
sd node list --visibility review --format json

# Update metadata
sd node update <slug> --name "..." --description "..." --tags "tag1,tag2"

# Move
sd node move <slug> --parent <parent-slug>

# Bulk move from stdin
sd node list --visibility review --format jsonl | sd node move --parent <slug> --from-stdin

# Publish (one or many)
sd node visibility <slug> [<slug>...] published

# Also useful
sd node get <slug> --format json    # inspect a node in full
sd node tree                        # current directory structure
```

## What NOT to publish — delete it

Members click "Add to Storyden" for jokes, memes, or personal support questions that have nothing to do with making, engineering, or design. **Delete these outright** — don't draft them, don't archive them.

```bash
sd node delete <slug>
```

Delete when the link is clearly:
- A joke or meme with no informational value (e.g. a Reddit toilet trivia thread)
- A personal support request (e.g. "why is this service blocking me?")
- Spam or low-effort noise
- **Any X/Twitter or fixupx.com link** — X posts are generally not worth archiving and content is inaccessible to automated fetching
- **Generic GIF/meme aggregators** (Giphy, Tenor, Klipy, etc.) — not curated resources, just noise

**Commercial sites and product landing pages**: DO NOT DELETE just because they're commercial. **Fetch and evaluate them for design merit.** If the site shows strong visual direction, craft, interesting typography, color work, layout sophistication, or other design qualities that would make a designer want to bookmark it as inspiration, move it to **Design > Websites**. Focus on what makes it interesting from a design perspective, not whether it's selling something. Examples:
- Strong visual direction and aesthetic coherence
- Bold or thoughtful typography choices
- Well-crafted color palette
- Sophisticated layout and composition
- Seamless product showcase or user experience design
- Unique or memorable visual brand

When writing descriptions for design-focused websites, emphasize the visual and craft elements specifically: describe the aesthetics, typography, color approach, layout strategy, and what makes it visually interesting or inspiring.

**Reddit posts**: treat with suspicion. Members sometimes share Reddit links as jokes or one-off curiosities. Always try to fetch the content first. If the fetch is blocked and you can't assess the value, **leave the node in `review` and flag it to the user** — don't guess and publish. If you can fetch it and the content is genuinely interesting to makers/engineers/designers, publish it; otherwise delete.

When genuinely uncertain about non-Reddit, non-Twitter links — content inaccessible and URL gives no clear signal — file under `random-fun-stuff` rather than deleting, since the member chose to share it for a reason.

**Do not draft** irrelevant nodes; draft implies "needs more work before publishing", not "rejected".

## Lessons learned

- **Slugs from raw URLs are long** — copy them carefully from `--format json` output; quoting is required in most shells
- **`sd node visibility` takes slugs then the target state** — the new state is always the last positional argument
- **`--from-stdin` on move and visibility** — lets you pipe JSONL from `node list` directly into a bulk move or publish
- **Reddit and X/Twitter URLs resist automated fetch** — infer content from URL structure and username
- **The node `name` field is used as the page title** — always update raw-URL names before publishing
- **Tags are set as a full replacement** — passing `--tags` overwrites all existing tags, not appends
- **Slugs are not auto-updated when you change the name** — always set `--slug` explicitly when creating or fixing a node
- **Slug convention: short brand/product identifier, not a sentence.** Use the brand name, product name, or domain as the slug — never a tagline or page title. Examples: `thi-ng`, `ghostty`, `nuxt-ui`, `arrow-js`, `eu-tech-sovereignty`. Bad: `open-source-building-blocks-for-computational-design-est-2006`, `arrowjs-the-first-ui-framework-for-the-agentic-era`. Target under 25 characters; never exceed 35.
- **For GitHub repos:** use just the repo name, not `github-org-repo-full-description`. `loupe` not `github-mysk-research-loupe-a-privacy-focused-ios-app-...`
- **For articles with no clear brand:** use a 2–3 word topic summary. `schools-reading-instruction`, `eu-tech-sovereignty`, `ad-tech-fascist-tech`
- **Parallel slug updates race on the credential store** — run `sd node update` calls sequentially (with `&&`) rather than in background jobs (`&`) to avoid credential lock errors
- **`sd node list` pagination fields may show 0s even with results** — trust the `nodes` array length, not `total_pages`
