---
name: gitblog-upload
description: Turn a paper, GitHub repo, dataset, model page, or product/site URL into a unified Korean AI lab report-style blog post, save it under the user's blog repo, then stage/commit/push the post.
triggers:
  - blog post
  - 블로그 글
  - 링크 정리
  - paper review
  - 논문 리뷰
  - github.com
  - arxiv
  - openreview
  - huggingface.co
  - model page
  - website
  - 사이트
  - repo
  - dataset
argument-hint: "<URL> [category] [series-number]"
---

# Gitblog Upload

## Purpose

Convert one user-provided artifact URL into a polished Korean blog post for the user's site and publish it with a safe git workflow.

Supported inputs:
- Paper URLs: arXiv, OpenReview, conference page, PDF
- Code URLs: GitHub repositories, project pages, docs sites
- Gist / idea-doc URLs: GitHub Gists, manifesto-style markdown idea files, prompt/spec documents
- Model or dataset URLs: Hugging Face model/dataset pages, benchmark pages
- Product/site URLs: model launch pages, research lab writeups, official docs, company product pages
- Independent technical report / synthesis pages: personal research blogs, lab notes, educational AI reports that summarize primary papers or techniques

Primary output path:
- `/Users/mean/Documents/Github/d9249.github.io/content/blog`

This skill is specifically for the user's unified AI lab report/blog workflow, not generic note-taking.

## When to Activate

Use this skill when the user sends a link and wants you to:
- summarize it into a Korean post
- turn it into a blog article
- save it in the blog repo
- write a commit message
- commit and push

Also use it when the user sends only a GitHub repo or website but expects the same polished style previously used for paper reviews.

## Batch Requests (Multiple `gitblog-upload` / `gitblog-tipsupload` Lines)

When one user message contains multiple explicit upload commands/URLs, treat it as one batch job with independently processed items. Parse every command into `{skill, exact URL}`, preserving the requested mode per line. Deduplicate identical `(skill, canonical URL)` items to avoid duplicate posts; if the same artifact is requested in both modes, honor both only when the outputs are genuinely distinct, otherwise report the overlap and avoid duplicate/conflicting content.

Research each item independently and in parallel where possible, but serialize all edits to the shared blog repository. Maintain a per-item evidence ledger (URL, mode, primary sources actually read, claim-to-source mapping, core evidence/metrics, limitations, visual assets, target path, validation/build result, commit outcome) so a failure on one item does not hide other results. Search for existing posts and tips entries across the whole batch before drafting to prevent duplicates between items.

**Do not trade research depth for batch speed.** Each `gitblog-upload` item must independently meet the same evidence bar as a single-item request: read the full paper or substantial primary documentation (not just an abstract/landing page), inspect the most relevant figures and result/ablation tables, and check linked official code/project/data/model surfaces when available. Verify the central claim, evaluation setup, strongest relevant comparison, scope/uncertainty, and a material limitation for every item. Put numbered inline citations next to factual claims and link each citation in a visible references list; build a per-item claim/source ledger before drafting. Each paper post should explain the method and evaluation design, not just enumerate headline scores. Each `gitblog-tipsupload` item should be practical rather than academic, but must still verify official install/version/platform/license, project maturity, and material security/privacy/operational limitations against primary surfaces. Never infer a source finding from another batch item's research. If a source is inaccessible, disclose the limitation and narrow claims rather than filling the gap from an abstract or another post.

Parallelize source reading and independent peer fact-checks; serialize drafting/repository writes, build, commit and push. Before finalizing any multi-item batch, compare every post against one representative single-item post in the same site for factual density, inline citation coverage, appropriate tables/figures, and explicit limitations; revise short/thin items before publication. Draft/write all successful items, then run validation and a single site build for the combined change set. Stage only the intended batch files, create one clear batch commit (or separate commits only when materially useful), and push once after checking branch safety. Never let parallel workers write/commit/push independently to the same worktree. Report completed, skipped/deduplicated, and failed items with paths and shared commit/build status. If the user explicitly requests separate commits or sequential processing, follow that instead.

For a single URL, continue with the workflow below.

## Required End-to-End Workflow

1. Identify artifact type
   - Paper
   - Repository / codebase
   - Dataset / benchmark
   - Model page / product page / technical website

2. Gather primary sources first
   - Start from the exact URL the user sent.
   - Prefer official pages, author-maintained repos, linked docs, paper abstracts/PDFs, dataset cards, release notes, and project pages.
   - When the starting URL is an official project/launch page that exposes a bundle like `Paper`, `Model`, `Code`, and `Demo`, treat that bundle as the primary source set rather than relying on the landing page alone. Cross-check architecture/method claims against the paper, packaging/deployment claims against the model or repo, and product-surface claims against the live page/demo.
   - For model launch pages in particular, explicitly pair the marketing/launch page with the linked technical report and the distribution surface (usually Hugging Face). Use the launch page for positioning and curated visuals, the report for architectural/training claims, and the model card/API for packaging facts like active vs total parameters, context length, shard layout, downloads/likes, and deployment commands.
   - Validate source identity using the requested artifact's heading and substantive body before accepting a successful HTTP fetch. JS-heavy sites can return an empty shell or generic homepage metadata at the correct URL. If the rendered DOM is sparse, parse ordered `h*`/`p`/`img` blocks from raw HTML; if raw HTML is the shell, read the live browser's body, links and image URLs instead. Do not treat generic Open Graph text as evidence of the article's claims.
   - For Hugging Face team blogs, check `.blog-content` before using a generic `article` selector. Embedded model/repository cards also use `article` and can be returned as the supposed blog body. If text extraction stops after the opening paragraphs, fetch the actual HTML, validate the title plus expected section headings, and parse the verified blog container; inspect standalone chart images when numeric results are absent from extracted prose.
   - For GitHub Gists, fetch both the rendered gist page and the raw gist markdown/text. The raw gist is usually the cleanest canonical source for quoting structure, headings, and exact wording.
   - If the gist is a fork, preserve that provenance and distinguish between the current fork author's additions and the upstream original idea.
   - If the starting artifact officially links to related paper/code/dataset pages, follow those links.
   - For official sites protected by Cloudflare, heavy JavaScript, or anti-bot interstitials, try a text mirror such as `https://r.jina.ai/http://<original-host-and-path>` to recover the article text before falling back to secondary sources.
  - If the text mirror is blocked or returns 403 but the live site still renders in the browser, inspect the live page directly and also fetch the raw HTML. Product pages and official blogs often expose high-value structured metadata even when plain-text mirroring fails: `og:title`, `og:description`, `og:image`, canonical URL, article publish date, and `application/ld+json` blocks such as `SoftwareApplication`, `Organization`, or `Article`. Use those fields as grounded evidence for product positioning, feature lists, authorship, and official visuals.
   - When an official docs site is split across a marketing domain and a docs domain, do not assume the marketing-site paths are canonical. First look for an index like `llms.txt` (for example `https://docs.<host>/llms.txt`) or other docs sitemap material, then follow those canonical docs URLs. This avoids wasting time on mirrored 404s from guessed marketing-site paths.
   - For arXiv papers, when the abstract is not enough, also inspect the `/html/` rendering in addition to `/abs` or PDF; the HTML version often exposes figure captions and direct image asset URLs that are easier to embed accurately in the blog post.
   - If the shell lacks `pdftotext`, use Hermes `read_file` directly on the local PDF: it auto-extracts the text layer and can expose the full paper without installing a PDF CLI. Treat this as a text-layer extraction; use the arXiv HTML or rendered pages for figures, tables, and visual verification.
- For arXiv HTML figure asset collection and legibility checks, use `references/arxiv-html-figure-asset-verification.md` before converting figures into local blog assets.
- If the paper has an official project page, treat it as a first-class companion source. Use the versioned paper for methods and evaluation conditions. For interactive charts with no visible table, inspect the linked data asset (for example `static/js/data.js`) as text, pin its revision if available, and match its series, units, and conditions to the paper before quoting. Chart points and a website repository are evidence for what is plotted, not evidence that training code or checkpoints shipped.
- For arXiv papers, explicitly check the HTML rendering itself for companion-source links such as a top-of-page `Code:` link. The `/html/` page can expose an official GitHub repo or project page even when the `/abs/` page or abstract snippet did not make that companion source obvious.
- If the paper-linked repo exists, inspect it as a first-class companion source even for paper-centric posts: README benchmark tables, example/config files, asset filenames, and repository metadata can corroborate release maturity and sometimes provide cleaner numbers or more stable official visuals than the paper HTML alone.
- For arXiv training/architecture papers with a freshly created companion repo, explicitly capture repo-age and packaging signals before calling the release mature: creation/push dates, stars/forks, whether `/releases/latest` 404s, whether `/tags` is empty, and whether the README already contains a usable reproduction guide. These details often matter as much as the paper when judging how real the release is.
- If the repo is a derivative framework fork rather than a clean standalone library (for example Megatron-based research code), inspect README + `LICENSE`/`NOTICE` together and look for packaging quirks such as a distinct pip package name but inherited import path. Report that shape explicitly; it materially changes how readers should interpret reviewability, install friction, and release maturity.
- If the paper-linked repo is really a trace-backed research harness rather than a plain code drop, also inspect architecture docs and release-artifact docs (for example `docs/architecture.md`, `docs/task_adapter.md`, `release_artifacts/README.md`). These often ground what the system actually automates, which run records are preserved, and whether the release is better described as an auditable research artifact bundle versus a polished framework. See `references/trace-backed-research-repos.md`.
- If a paper does **not** appear to have an official project page, code repo, or model page after explicit checking, record that absence as a grounded release-maturity signal instead of silently implying a public implementation exists. This is especially important for training-dynamics / empirical-study papers.
- Before treating absent code links in a research-team launch blog as absent public implementation, search the named artifact in the official organization's repositories and model distributions. An official implementation may be unlinked from the article. Separate app/harness source, downloadable adapters, training data/code, and the exact launch-evaluation package; a public code license does not establish weight access or credential-free execution.
- Pin the implementation commit and compare README claims with executable per-role defaults before mapping a small-model launch to current code. An older adapter can remain selectable while a different base is the default. Account for document-to-plan, editor, and critic models separately, and distinguish a shipped skill/host benchmark from the launch's quality benchmark even when both live under the same project name.

- When no companion project/code page exists, arXiv HTML itself can still be a strong official visual source. Check for overview assets such as `/figures/main.png` and the `xNN.png` figure files, then use the most explanatory figures (overview, main result, ablation, generalization) rather than defaulting to text-only coverage.
- If mirrored arXiv HTML text is enough for narrative sections but not for structured numeric results, inspect the live HTML page in the browser and extract `table` contents directly. arXiv HTML tables can preserve benchmark values more reliably than mirrored markdown when you need to build a grounded comparison table in the blog post.
- Extract benchmark tables from the pinned arXiv HTML by caption and headers, including appendices. Do not restrict LaTeXML IDs to `S…T…` — `A…T…` can contain a separate comparison group. Follow the companion table checks in `references/arxiv-html-figure-asset-verification.md` before stating ranks or full agreement. Publish only the rows needed to explain the comparison.

  - For paper-linked repos, inspect README release notes / TODO sections for weight availability and packaging caveats. Distinguish clearly between code release, partial checkpoint plans, and full production weight availability; do not let the existence of a public repo imply that the headline paper results are immediately reproducible.
  - When a paper/project ships multiple official Hugging Face checkpoints tied to specific benchmarks, tasks, or subcomponents, do not flatten them into a single generic "model release" claim. Note the packaging shape explicitly — for example benchmark-specific checkpoints, auxiliary decoder checkpoints, or partial component releases — because this materially affects reproducibility and deployment interpretation.

- If the source bundle spans arXiv + GitHub + Hugging Face, cross-check release maturity and licensing across all three surfaces. It is possible for the GitHub repo API to show `license: null`, the repo files to omit a checked-in `LICENSE`, and the Hugging Face card to advertise a license tag such as MIT. Treat that mismatch as reportable evidence rather than silently normalizing it.
- If the paper or repo is specifically about agent skills and links to a marketplace distribution page such as ClawHub, inspect that page as a first-class companion source. Marketplace pages can expose grounded deployment metadata the paper abstract and GitHub API do not: published skill version, install command, security-review banners, scan links, marketplace license string, and positioning copy. Use those signals when writing about release maturity, operational safety, or packaging.

   - For GitHub visuals, if inline `img` discovery is weak or noisy, check `meta[property="og:image"]` as a reliable fallback hero image source.
  - For Hugging Face community model pages, do not stop at the rendered model card. Also inspect the HF API model metadata and list repository siblings/files, then fetch any supporting raw artifacts that materially ground claims, such as `SERVING_NOTES.md`, benchmark JSON files, response samples, chat templates, or release notes.
  - When a Hugging Face model repo ships image assets, do not assume every asset is article-worthy just because it is official. Some repos include generic corporate slides, workflow placeholders, or unrelated sample images. Visually inspect candidate assets and embed only those that materially explain the model, roadmap, workflow, benchmarks, or outputs.
- For OCR papers, archived predictions, or schema-directed extraction releases, use `references/document-extraction-release-audits.md` to check the output contract, replay a relevant subset when feasible, and separate score, latency, checkpoint and licensing claims.
- For vision-encoder releases trained with a generative decoder, separate the training-time captioning model from feature-only shipped weights. Check the fixed LLM/projector and category weighting behind VLM evaluations, private benchmarks, processor pixel defaults versus speed-test resolutions, and internal architectural ablations versus competitor timing claims. Read commercial-license exceptions and redistribution/branding clauses even when the press release says commercial use is allowed; API access, SI/on-premise and third-party on-device distribution may require separate agreements.
  - When a compression or routing release includes a checkpoint initializer, verify whether its added modules are trained or random/untrained and whether the default retains all tokens. A runnable initialized baseline is not evidence that the released code reproduces the paper's savings or accuracy without trained weights.
  - For community/forum posts that summarize a project, treat them as secondary context and follow through to the official repo/project page before making stronger technical claims.
  - When the starting point is a secondary/community writeup, use it mainly to understand the narrative angle and discover outbound links, but reconstruct the technical claims from the official repo, paper, docs, or project page before drafting the post.
  - For websites that distribute reusable prompt/design/config assets rather than a single model or app (for example DESIGN.md catalog / marketplace sites), inspect three layers separately: the landing-page thesis, one concrete item/detail page, and any public backing repository. These sites often expose install commands, usage counters, curated-vs-official disclaimers, and structured-data `sameAs` links that materially change the article angle.
  - For catalog-style sites, do not trust headline counts alone. Compare homepage or README badge counts against the actual public repository tree/API enumeration and report meaningful mismatches as evidence that the catalog is actively changing.
  - When a catalog item ships a raw reusable asset file (for example a representative `DESIGN.md`), fetch one sample raw file and inspect its granularity before describing the product. This distinguishes shallow inspiration galleries from real agent-readable specification packs.
  - If the community post points to a technical report PDF plus official distribution pages (for example a Hugging Face collection/model cards, ModelScope collection, or demo Space), prioritize that bundle as the primary source set: use the forum post for convenient structure, then verify headline claims against the PDF first page/abstract and the official model cards or collection pages.
  - If a Hugging Face collection or Space API path is unavailable, gated, or returns legal/auth errors, fall back to public HTML metadata (`og:title`, `og:image`) and any embedded JSON or raw model-card files you can fetch directly. Do not drop the official source just because the nicer API route is blocked.
  - When Hugging Face card metadata and the repository files disagree on licensing or packaging details, report the discrepancy explicitly. In particular, distinguish `cardData` / tag-level license strings from the actual `LICENSE` file contents instead of silently normalizing them.
  - If the community post rehosts images originally coming from the official repo/paper/docs, prefer the official image asset URL when it is easily recoverable and stable enough to embed.
  - Do not invent missing links or unsupported claims.

3. Extract the minimum grounded facts
   - Canonical title / artifact name
   - For papers, verify each author's affiliation from official abstract/HTML metadata; do not infer affiliation groupings from author-name order or nearby prose.
   - What problem it addresses
   - What it actually ships or proposes
   - If it is an idea/spec/gist rather than a runnable product, explicitly classify it that way and avoid overstating implementation maturity
   - Core mechanism / architecture / workflow / benchmark design
   - Evidence: metrics, examples, release scope, limitations, license caveats, or deployment constraints
   - For repositories that claim large benchmark or efficiency gains, inspect the repository's open issues and recent discussion before drafting. Separate implementation evidence (tests/CI/package checks) from performance claims; report credible reproducibility requests or contrary community results as unresolved evidence, not as proof of either success or misconduct. Do not reproduce headline benchmark numbers as settled facts without runnable artifacts, trace coverage, and an independently checkable evaluation context.
   - Why it matters in practice
   - Whether there is a strong official visual worth embedding
   - Whether there is comparison/workflow/matrix information that should become a table
   - Whether prose-only sections should become a text-derived visual spec; if so, read `references/consulting-visual-spec.md` before creating the image
   - For repositories or docs pages that expose enumerated capability lists, compare the current official list against any existing local post before concluding that no update is needed.
   - When an existing local post already covers the same GitHub repository or artifact, treat the task as an update pass: refresh volatile facts from live official sources before deciding whether the old post is still current. In practice this means re-checking stars/forks, tags/releases, default branch, recent commit/version signals, and any packaging or installation notes that may have drifted.
   - When you update an existing post, audit both narrative paragraphs and any embedded tables so the same volatile facts are not left inconsistent in different sections.
   - When a fast-moving repository shows conflicting counts or summaries across README badges, hero copy, deeper tables, changelog text, or live UI, do not silently pick one number and present it as settled fact. Prefer the most contextual/structured source, and if the discrepancy is itself informative, mention that the catalog is changing quickly and the counts differ by section or update timing.
   - For GitHub repositories, compare API metadata against the actual repository files when licensing or packaging matters. If the GitHub API license field conflicts with the checked-in `LICENSE` file or README claims, report the discrepancy explicitly instead of normalizing it away.

4. Inspect the user's blog repo before writing
   - Confirm repo exists at `/Users/mean/Documents/Github/d9249.github.io`
   - Inspect existing blog posts under `content/blog/`
   - Do not assume previously seen category names or legacy file paths are still valid; search the live `content/blog/` tree first because categories may be reorganized over time.
   - Read at least 1-2 representative posts in the most relevant target category before drafting so the frontmatter, heading structure, paragraph density, and table/image usage match the live site style
   - Reuse the existing frontmatter pattern and writing tone
   - For the `date` frontmatter, include time as well as the calendar date. Prefer an ISO-like local timestamp such as `YYYY-MM-DDTHH:MM:SS`, unless the live repo clearly uses a different datetime convention.
   - Infer a fitting category from existing categories when possible; if none fit, create a new category directory and keep frontmatter `category` equal to the directory name
- For papers centered on training recipes, optimization dynamics, RL behavior, scaling laws, or empirical studies of how models learn — even when the task setting is agentic — prefer `model-training` over `agent-systems` when the main contribution is about training behavior rather than a deployed orchestration stack.
- Conversely, if the artifact's real center of gravity is the agent orchestration itself — specialist-role decomposition, supervisor loops, lineage sharing, evaluator-owned feedback, MCP/tool harnesses, or released experiment traces — prefer `agent-systems` even when the benchmark domain happens to be training-recipe optimization.
- For open-weight/base model launch posts that are primarily about a foundation model release rather than training technique or a narrow application, prefer `foundation-models` when that category exists in the live repo.
- For segmentation, multimodal perception, or vision-heavy model releases that are presented as general-purpose model/system launches rather than narrow training-method papers, prefer `foundation-models` over inventing a new vision-specific category unless the live repo already has a better established bucket.
- For papers whose main contribution is a new benchmark, evaluation surface, or measurement protocol — even if they also introduce a model trained on that benchmark — prefer `evaluation-benchmarks` when the article's center of gravity is the benchmark design, task construction, leaderboard evidence, or evaluation methodology rather than the model family alone.
- For tabular / structured-data papers that pair a benchmark with a specialized embedding model, decide category by asking which artifact would still matter if the model changed next month. If the durable contribution is the benchmark and its evaluation protocol, file under `evaluation-benchmarks`; if the durable contribution is the representation/model architecture itself, consider `foundation-models` or another existing model-centric bucket.

5. Draft the post in unified blog format
   - Write a concise Korean AI-lab article by default; expand when the user asks for depth or the comparison needs it. Keep the public prose lightweight without skipping source or methodology checks.
   - Write captions, alt text, and newly authored diagrams, charts, and thumbnails in Korean; retain proper names and technical identifiers as needed. Keep original labels intact on reproduced official figures and explain the key comparison in the Korean caption.
   - Keep the tone analytical and polished, like an internal AI lab report adapted into a public blog post
   - Do not use emoji-section social-post formatting unless the user explicitly asks for that style
   - Prefer short paragraphs with clear section headings over giant bullet dumps

6. Save the post
   - Before creating a new file, search the blog repo for an existing post about the same artifact/topic using title keywords, slug candidates, repo/model name, and canonical source URL if available.
   - If a matching post already exists, update that file instead of creating a duplicate. Treat the task as an update workflow and use the commit message form `blog: update <slug> post`.
   - Path format for new posts: `/Users/mean/Documents/Github/d9249.github.io/content/blog/<category>/<slug>.md`
   - Use kebab-case ASCII slug unless the repo clearly uses another convention
   - Match existing frontmatter fields exactly when possible

7. Optional text-derived visual workflow
   - Use this when the article has an important workflow, architecture, metric delta, comparison, issue tree, risk/maturity matrix, or executive takeaway that would be clearer as a figure.
   - Read `references/consulting-visual-spec.md` and write a compact visual spec before drawing or generating the asset.
   - Prefer deterministic SVG/HTML/table renderers for charts, architecture, process, and benchmark visuals. Use generative image models mainly for abstract editorial covers.
   - For Korean blog posts, all visible labels in the visual must be Korean unless the label is an official product/model/library/source name.
   - Before wiring any generated visual into the post, render the final asset at its intended dimensions and visually inspect the rendered image. Do not accept images with clipped text, overflowing labels, overlapped components, cramped chips, or text that extends outside its intended panel.
   - If the automated browser renderer is unavailable on macOS, rasterize SVGs with `sips -s format png <asset.svg> --out <preview.png>` for visual QA. Avoid Quick Look's fixed-size thumbnail output as the sole check because it can crop or distort the SVG aspect ratio.
   - Keep diagram labels short, manually wrap long Korean copy into separate lines, and size boxes around the longest rendered label rather than assuming the text will fit. For diagrams that must stay readable on the blog's roughly 290px-wide mobile article column, prefer a compact single-column/vertical layout with a moderate native width (around 600px) over a wide desktop infographic that merely scales down; verify the actual mobile render after Gatsby build.
   - Arrows and connectors must be semantic, not decorative. Use an arrow only when the relationship has a clear direction in the article/spec, and verify that the rendered arrow starts and ends at sensible components without pointing into labels or empty space. If the relationship is only grouping, dependency, or "these parts share this output," prefer numbering, section dividers, or a shared result band instead of arrows.
   - Do not reuse the same card-grid layout as the default answer for every visual. Choose a layout grammar that matches the content: stack/layer map for operating layers, before-after board for deltas, matrix for tradeoffs, timeline for releases, issue tree for root causes, and dashboard only for genuinely multi-metric scans. If a post includes multiple visuals, they should use distinct layout grammars unless the article explicitly needs a repeated series.
   - Choose the visual type by communication intent, and record the reason when nearby types could also fit.
   - Keep public labels neutral, such as `metric dashboard`, `architecture map`, or `executive diagram`; do not expose brand-specific inspiration names in the article.
   - Save local assets under `static/images/blog/<slug>-<short-name>.<ext>` and wire them into the article only when the asset materially improves comprehension.

8. Optional thumbnail workflow
   - Prefer a generative thumbnail when it will improve consistency and clickability.
   - Default thumbnail style: clean technical editorial cover for an AI lab/report blog, not flashy YouTube clickbait.
   - Build the thumbnail concept from the actual article angle: artifact name, core mechanism, and one strong visual metaphor.
   - When available, use official source visuals as reference material or compositional inspiration, but do not simply reuse them if a cleaner generated cover is better.
   - Save thumbnail assets inside the blog repo using a stable path convention such as `static/images/blog/<slug>-thumb.png` unless the repo clearly uses another pattern.
   - Before generating a thumbnail, trace the post and listing templates’ GraphQL fields through the components they actually import. Search for the rendered row or card rather than assuming a component filename. Use an existing image field only if it reaches a visible slot; a description-only hero is not one. Otherwise skip the thumbnail unless the user requests template changes.
   - For generation, prefer image models that are strong at editorial/graphic covers, typography-free compositions, or diagram-like technical visuals. If text rendering inside the image would be unreliable, keep the image text-free and let the page title provide the text.
- If external image-generation credentials are unavailable (for example no `FAL_KEY`/`LEGNEXT_KEY`), fall back to a local generated cover concept: create a clean SVG-based editorial thumbnail from the article's core pipeline/mechanism, then render/export it to PNG inside the repo.
- Prefer rendering the SVG through a browser/screenshot path for final export verification, because direct OS thumbnail/export tools can distort the intended aspect ratio or add unexpected padding. Verify the final PNG dimensions before using it.
- For this fallback path, prefer simple high-contrast shapes, pipeline arrows, badges, and short Korean labels derived from the post's central mechanism rather than long prose blocks.
- Keep the fallback composition minimal. Avoid decorative side bars or extra chart glyphs unless they clearly improve readability; they can easily make the layout feel unbalanced at thumbnail size.

9. Git workflow
   - Check `git status --short --branch` first
   - Do not disturb unrelated existing changes
   - Stage only the newly created or intentionally edited blog file and any intentionally added thumbnail asset or template change
   - Write a concise commit message
   - Follow the scoped worktree and deploy-ref checks in Safe Git Procedure; do not mistake a push to a topic branch for publication.
   - If push fails because of auth/divergence, report the exact failure.
   - Treat this upload workflow as authorization for end-to-end publication, not just writing or pushing. Apply `static-site-publication-qa`: build and render the final content, push only the verified scope to the deployment branch, wait for the exact commit's deployment to succeed, and read back the public article and new assets before reporting completion. Keep detailed release mechanics in that skill rather than duplicating them here.
- If the remote advanced after the initial status check and the local worktree also contains unrelated untracked files that would block a rebase/checkout, do not stash, delete, or overwrite those files merely to publish the post. Instead create a temporary detached worktree at `origin/<branch>`, cherry-pick only the new blog commit there, rebuild it, and push that rebased commit. Read back the remote SHA and target paths afterward; leave the original busy worktree untouched.

## Unified Blog Output Format

Use the existing repo style: YAML frontmatter + Korean prose article.

### Frontmatter

Follow the repo's established pattern:

```yaml
---
title: "<Korean title>"
date: "YYYY-MM-DDTHH:MM:SS"
description: "<one-sentence summary>"
author: "Sangmin Lee"
category: "<category>"
tags:
  - Tag1
  - Tag2
  - Tag3
draft: false
---
```

### Body Structure

Use this article shape by default:

For GitHub repositories in particular, do not rely only on the rendered web page README. GitHub's browser DOM may omit or truncate README text in automated browsing contexts, so prefer the GitHub REST API for grounded extraction when possible: `/repos/<owner>/<repo>`, `/readme`, `/releases/latest`, and targeted `/contents/<path>` requests for docs/changelog files.

If `/releases/latest` returns 404, do not assume the project has no versioning signal. Also check `/tags`, recent commit messages, and any manifest files that expose version metadata.

For Claude Code / plugin-style repositories, do not stop at the top-level README. Also inspect plugin/package manifests such as `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, package metadata, or other distribution descriptors. These often contain grounded details the README glosses over: exact version, license string, category, keywords, author/distribution identity, and how the project wants to be positioned in a marketplace.

When the repository is really a packaged agent runtime or plugin distribution rather than a normal source repo, also inspect sibling host-specific packaging surfaces (for example `codex/<name>/.codex-plugin/*`, alternate `.mcp.json` files, standalone helpers, or marketplace descriptors under nested directories). Recent releases may add a second host integration there before the README fully explains it.

For plugin/runtime repos that market a hosted product alongside the GitHub repo, pair the repository evidence with the official site. Compare claims across README, manifests, release notes, and the product site for:
- install vs actual login/account requirements
- telemetry or analytics hooks exposed in config/env files
- licensing posture (`license: null`, checked-in `LICENSE`, README wording, Terms-of-Service references)
- whether the repo is primarily source-first or a prebuilt distribution bundle

If the repo ships very large prebuilt runtime artifacts (for example multi-megabyte `servers/*.js`, bundled `node_modules`, or standalone helper binaries/scripts), call that out explicitly in the post's operational interpretation. It is a meaningful signal about reviewability, packaging philosophy, and whether the project behaves more like a distributable product bundle than a traditional OSS library.

See also `references/plugin-runtime-repos.md` for a compact evidence checklist specific to plugin/runtime GitHub repos, and `references/design-md-catalog-sites.md` for design-asset catalog / marketplace sites.

If the repository ships translated READMEs, prefer the language that best matches the target article language for wording checks, but still cross-check technical claims against the canonical top-level README and manifests. Translations are useful for phrasing and section coverage, while the canonical README/manifests remain the source of truth for exact commands and current packaging details.

Do not stop at the README when the repo is fast-moving or methodology-heavy. Also check one or more of:
- latest GitHub release notes
- tags when Releases are absent
- changelog / release notes files
- docs subdirectories that explain architecture or harness-specific behavior
- plugin/package manifest files when the repo is distributed through an agent/plugin ecosystem

For monorepos or product repos with multiple top-level packages/apps, do not assume the root README and root package metadata tell the whole story. Enumerate the top-level tree and inspect the relevant subproject manifests and READMEs as well — for example Python package `pyproject.toml`, backend/service `pyproject.toml`, frontend `package.json`, or package-local `README.md`. Use those files to verify packaging boundaries, deployment surfaces, and version signals. This matters when the root README is high-level, partially stale, or blends multiple components into one marketing narrative.

When the repo markets an official OSS product page or docs portal alongside GitHub, treat that site as a first-class companion source rather than a marketing afterthought. Pair:
- root README for thesis and current positioning,
- subproject/package READMEs for install/runtime reality,
- docs overview/concepts pages for architecture and workflow framing,
- release manifests / package versions for packaging boundaries,
- official OSS product page for curated screenshots and product-surface language.
This combination is especially important for semantic-layer / GenBI / agent-data-infrastructure products where the GitHub repo, docs site, and OSS landing page each expose different parts of the story.

If the repo README or changelog announces a consolidation, rebrand, or migration of older repos/legacy branches, capture that explicitly as a project-direction signal. These repo-shape changes often explain whether the artifact is best interpreted as a product app, a core engine platform, or a newly unified monorepo.

If you expect docs like `ARCHITECTURE.md` or `CHANGELOG.md` but direct raw fetches 404, do not conclude the repo lacks deeper documentation. Enumerate `/contents` first and follow the actual tree; many repos move architecture notes under translated READMEs, nested package folders, or docs subdirectories that are not guessable from the root README alone.

Use these to distinguish the repo's stable core idea from very recent implementation changes, and to ground any claims about project direction, supported environments, or operational philosophy.

1. Intro
   - 2-3 paragraphs
   - Explain what the artifact is and why it matters now
   - Frame the current industry or research bottleneck

2. `## 무엇을 해결하려는가`
   - Clarify the problem, market/research context, or operational pain point

3. `## 핵심 아이디어 / 구조 / 동작 방식`
   - For papers: method, mechanism, training/eval design
   - For repos: architecture, pipeline, what is implemented vs promised
   - For datasets: construction, schema, evaluation use case, limitations
   - For websites/model pages: product surface, system design clues, constraints, positioning

4. `## 공개된 근거에서 확인되는 점`
   - Verified metrics, ablations, examples, released components, benchmark claims, pricing/latency/coverage statements, or usage caveats
   - Clearly separate observed facts from your interpretation

5. `## 실무 관점에서의 해석`
   - Your synthesis: why this matters, what is differentiated, what risks or limits remain, what team/product implication follows

6. Optional visual block
   - If the source has strong images, diagrams, workflow figures, architecture figures, screenshots, benchmark charts, or example outputs that materially improve understanding, include as many as are useful.
   - Do not artificially cap the post at one image. Use one image when one is enough, and multiple images when different visuals explain different parts of the story.
- Prefer official images from the source artifact or its linked official pages.
- When multiple versions exist, default to the highest practical resolution that stays clean at article width.
- If the best official visual only exists as an extracted arXiv/source-tarball image, save a local optimized copy under `static/images/blog/<slug-or-topic>.webp` and embed it via `/images/blog/...`. Use Pillow, `ffmpeg`, or another deterministic converter, preserve legibility, and verify the asset is copied into `public/images/blog/` after a clean Gatsby build when cache staleness is possible. On macOS, `sips` may read but fail to write WebP (`Can't write format: org.webmproject.webp`); use `cwebp -q 90 <input.png> -o <output.webp>` when available, then check dimensions with `sips -g pixelWidth -g pixelHeight`.
- For paper figures with axes, legends, or embedded labels, compare the local optimized asset against the official arXiv HTML/PDF figure, not only against file size and HTTP status. If the official figure is readable but the local PNG/WebP becomes dark-dominant, loses labels, or appears to use the wrong matte/background, treat it as a collection/conversion failure and regenerate from the official HTML image or source bundle before relying on blog CSS.
- When using `scripts/arxiv_html_figure_contact_sheet.py`, inspect both `contact.jpg` and `figure_quality.json`. Any `dark_dominant_wide_figure` warning on a chart-like figure requires a manual source comparison before the image can be embedded.
- Each image should earn its place: use it to explain workflow, architecture, UI, benchmark behavior, qualitative output, or before/after differences.
- Reject blurry, tiny, or low-detail assets when a higher-resolution alternative is available.
- Avoid decorative or redundant images that repeat the same point without adding understanding.
- Do not force an image when no useful visual exists.
- If the source lacks good official visuals but the article has a strong workflow, architecture, comparison, or metric story, use `references/consulting-visual-spec.md` to create a grounded text-derived visual instead of a vague decorative thumbnail.

7. Optional structured comparison block
   - When the source includes role comparisons, feature matrices, workflows, benchmark axes, or clearly tabular facts, represent them as a Markdown table or another scannable structured block.
   - Prefer tables when readers benefit from side-by-side comparison.

8. Optional closing paragraph
   - When useful, end with a forward-looking or adoption-oriented takeaway

9. Sources and citation gate
   - Register sources and verbatim evidence in a task-specific `grounded-citations` ledger before drafting. Cite claims inline using the returned IDs. Run `sources.py --ledger <ledger> render --cited-in <draft>` and format its entries mechanically as `[n] [Korean source label](URL)` under `## Sources`, preserving IDs and URLs. Leave a blank line after the heading and between entries so Gatsby renders separate links. Run `sources.py --ledger <ledger> verify <post> --strict --evidence --min-coverage 0.65` on the final file before building. Do not lower the gate or add citations to alt text or metadata to pass it.

## Writing Rules

- Write in Korean.
- The published post must read as a normal authored article, not as a transcript of the request workflow.
- Do not mention that the user sent the link, requested the summary, asked for the post, or used AI to produce it.
- Avoid provenance-revealing phrasing such as "사용자가 보낸 링크", "요청받은 글", "이 글은 링크를 받아 정리했다", or similar workflow/meta narration inside the article body.
- If source provenance matters editorially, describe the artifact neutrally (for example, "이 비교는 Reddit 커뮤니티에서 확산됐지만 핵심 근거는 공식 포스트에 있다") without referencing the user or the generation workflow.
- If a useful official visual exists, prefer including it rather than leaving the post text-only.
- Favor high-resolution visuals that remain legible in the final article; avoid embedding images that only look acceptable as thumbnails.
- If a generative thumbnail would materially improve the post package, create one in a restrained technical/editorial style.
- Avoid loud marketing-banner aesthetics; prefer minimal, modern, research/product cover art.
- If a side-by-side comparison materially improves readability, use a Markdown table.
- Keep the piece grounded in checked sources.
- Do not make it read like a pasted abstract or README translation.
- For repositories, distinguish clearly between:
  - what the repo demonstrates,
  - what the linked paper claims,
  - what is merely planned or roadmap-level.
- For gists / idea documents, distinguish clearly between:
  - what is a design pattern or conceptual proposal,
  - what concrete tooling/workflow pieces are explicitly suggested,
  - what is not yet a packaged implementation.
- For websites and model pages, focus on:
  - product scope,
  - technical differentiators,
  - workflow/infrastructure implications,
  - evidence actually visible on the page.
- For independently authored technical report or synthesis pages, preserve that framing explicitly:
  - do not present the page as the official origin of the underlying techniques unless it actually is,
  - treat the page itself as the artifact being reviewed,
  - use the linked/cited primary papers when needed to verify terminology or historical attribution,
  - and make the article's value proposition the quality of the synthesis, compression, or comparative framing rather than pretending it is a new research contribution.
- For mechanistic-interpretability and representation-readout papers, distinguish native model answers from external readout/oracle pipelines. Inspect appendix protocols for gold-conditioned or manually supplied reasoning templates before describing hidden-state evolution as spontaneous reasoning. Report intervention strength, random-edit controls, and non-target side effects; a large amplified intervention is not equivalent to a natural unit edit.
- For agent-memory and raw-history RAG evaluations, use `references/memory-system-experiment-audits.md` to check published versus rerun comparisons, token budgets, hierarchical metrics, gold-informed oracles, reader cohorts, and answer-level deletion versus physical erasure.
- For direct weight-reading/writing/editing experiments, use `references/weight-editing-experiment-audits.md` to audit feedback access, batched pass budgets, intervention strength, dtype-level edit counts, scorer differences, negative runs and checkpoint-rerun scope.
- For structurally native VLA papers, also use `references/native-vla-release-audits.md` to separate visual pretraining, readout-depth controls, action-chunk latency and current checkpoint roles.
- For robotics/VLA/world-model releases, distinguish understanding-benchmark scores, ground-truth-history-conditioned offline trajectory predictions, future-frame examples, and actual closed-loop robot task success. Check whether auxiliary action/visual decoders are distributed separately; a shared LM output head and downloadable VLM weights do not by themselves establish an executable robot policy.
- For perception-to-action papers, cross-check abstract claims against per-benchmark protocols: an OOD count may combine suites from different simulators, and a plotting transform such as reciprocal L2 is not the original error metric. Inspect appendices for non-monotonic scaling endpoints and grouped supervision ablations; removing OCR/layout/GUI together cannot identify an OCR-only causal effect. Check that released VLA comparison recipes actually include an adapter for the focal checkpoint rather than only baseline backbones.
- For models assembled from differently licensed components, read the actual model-package license scope and upstream license texts before describing commercial use or redistribution. An Apache-2.0 grant covering the authors’ original contributions does not relicense an upstream encoder or make Apache an alternative license for the combined model.
- Distinguish language-backbone family size from full multimodal parameter count; corroborate the latter with model metadata when available. Check context length, reasoning mode, output modality, and live-feature language support per sibling checkpoint rather than inheriting the base model's specifications.
- For structured visual-plan/draft decoding papers, use `references/structured-visual-decoding-audits.md` to separate schema validity from spatial accuracy, direct acceptance from exact target preservation, oracle candidate selection from single-rollout timing, and code availability from matched checkpoints.
- For small/on-device model releases, separate quantized weight size from total runtime memory and KV cache; isolate codec-only throughput, first-token latency, end-to-end interaction latency, and adapted VLA results. Report precision, context, batching, offload, runtime build, and fine-tuning GPU/frozen-encoder/LoRA conditions with each claim.
- Cross-check launch-page runtime-support claims against the individual checkpoint card and linked integration PR state. Author evaluation builds and advertised ecosystem support do not establish availability in a released engine. Read custom weight licenses instead of equating open-weight with permissive commercial use.
- For cyber-capable model releases, use `references/cyber-model-release-audits.md` to distinguish refusal versus validated capability, observed scope alignment, disclosure funnels, role-specific access and retention/privacy contracts.
- For agent-assisted reverse-engineering tools, distinguish provider observations, static inferred reachability, actual runtime evidence, and reconstructed behavioral equivalence. Read Evidence/coverage contracts and runtime authorization boundaries; authenticated bridges are not sandboxes, and a permissive tool license grants no rights to the analyzed target. Separate current main documentation from published-package support and source-owned fixture verification from arbitrary-target guarantees.
- For automatically annotated world-record datasets, check moving-object cardinality assumptions, independent human-held-out evaluation, baseline GT initialization, and conditional matched-box metrics before repeating broad quality claims. Separate fine-tuned small-model versus zero-shot large-model comparisons from controlled scaling claims. Read explicit code-release policy: a GitHub repository may declare that code will not be open-sourced, even while model/data uploads are planned.
- For segmentation/matting VLMs, separate inference-time removal of an external SAM backbone from SAM-based annotation teachers. Inspect whether RL rewards score boxes only or actual masks/alpha; whether box-prompted matting uses ground-truth boxes; whether OCR uses exact text plus IoU rather than character accuracy; and whether a rejection rate is measured on absent-target queries from a private benchmark. Check that the released pixel-decoder sidecar and hidden-feature extraction path are included, and separate inference/evaluation release from pending fine-tuning code or unreleased in-house evaluation data. Do not equate a small added decoder with total-model size or end-to-end speed, or assume larger variants win every dense-prediction metric.
- For joint 3D reconstruction papers, separate annotation-time rigs, stereo, SLAM and scanned meshes from inference-time RGB/mask inputs. Identify each metric's frame (world-space hands versus camera-frame objects), predicted/teacher-fitted/oracle scale, and the dataset underlying each headline relative improvement. Single forward pass does not establish online real-time operation; report clip size, device and excluded I/O. Treat an HF model/dataset card containing only README, or a repository containing only `.gitattributes`, as a placeholder, not an artifact release; advertised checkpoint subdirectory links must be checked against live file/tree metadata.
- For multimodal-memory harnesses, distinguish per-query artifact persistence from cross-query learning and distinguish model-visible descriptors from actual arrays supplied to local execution. Audit auxiliary-model requirements, unsandboxed generated code, image-publication paths and backend weight licenses even when the harness itself is MIT. Check whether release runtime supports the paper's ablation switches; offline replay and small live wiring tests are not evidence of full-benchmark equivalence. Explain model-token cost separately from GPU tools, auxiliary services, search and judging.
- For hierarchical/routed harness papers, separate class inheritance from sequential ancestor-agent execution; inspect whether routing needs a complete Base rollout and whether reported steps exclude that rollout and router calls. Treat OOD results that route every task back to Base as preservation/negative-transfer avoidance, not specialist generalization gains. Distinguish independent search-strategy ablations from changing only code organization in an otherwise identical final program.
- For online harness-adaptation studies, separate no ground-truth feedback during refinement from externally judged evaluation, per-task execution-harness resets from persistent improver-library updates, and executor turn counts from total proposer/probe/composer inference cost. Inspect public runners for benchmark split/judge drift and network access to published rubrics; a documented release-validation leakage incident is a reproduction risk, not by itself proof that paper results were contaminated. Mark retrospective later-task memory tests as non-online.
- For typed-decision model releases, verify checkpoint identity and the actual runtime configuration path before interpreting performance. Separate public/private scores, company replicas and specialized contrary evaluations; attribute overlap notes and unmeasured serving discrepancies without asserting a proven cause. Use `references/decision-model-release-audits.md` for the ordered checkpoint, serving, probability, benchmark and release-scope checks.
- When a model repo replaces `main`, compare its current training audit/prompt contract with the canonical data and headline evaluation before linking them. Pin original-release results to the preserved revision rather than the floating model name. Keep baseline-only backend speed tests separate from tuned-checkpoint claims, check scorer defaults for accidentally loading a baseline, and verify API alias/deprecation behavior across both overview and pricing docs rather than assuming an explicit old model name stays immutable.
- For real-time world-model announcements, separate native sensory generation, in-loop language-model planning, caption-steered robot imagery, executable motor policies and demonstrated sim-to-real success. A plausible generated task completion is not independent policy evaluation. Keep predecessor frame-rate/resolution numbers separate from the new model, read model-page duration/disclaimer limits, and distinguish trusted-tester access now from subscription/API access coming soon.
- Check reused product URLs against the live browser and raw HTML when extraction still names a predecessor. Successful HTTP/extraction can return cached older-generation text; save the current page and do not blend specifications across versions. For official video stills, inspect the exact extracted timestamp before captioning: contact-sheet fps sampling may not land on the assumed timestamp. Preserve disclaimers and never infer audio quality from a still.
- For end-to-end scientific research benchmarks, apply the benchmark-specific gates in `references/trace-backed-research-repos.md`: pin paper versus leaderboard revisions, reconcile fixed evaluation slots, distinguish gated scores from pass rates, isolate reviewer/human-audit cohorts, and check the scope of partial task/input/trajectory releases.
- For novelty/LLM-judge benchmarks, separate reviewer-derived proxy labels from weak generated negatives, human-origin abstracts from model-edited inputs, and selected expert error checks from full gold validation. Read exact prompt variants: prior reviewer framing may reveal class composition without revealing the winning idea, and need not describe generated examples' actual history. Distinguish aggregate forced-choice ties from model abstention, strict/soft accuracy from macro-F1, full-run cost from per-decision cost, and cheap configuration from best configuration. Inspect both HF cards and repository data docs for limited final-verdict exceptions to otherwise unreleased traces; intended-use requests are not automatically license restrictions. Check the full PDF when experimental arXiv HTML silently omits appendices.
- For replay/post-training spatial VLM studies, distinguish whole-recipe gains from order-only controls, matched observation access from adaptive inference, and family-macro scores from pooled accuracy. A cyclic shift changes accumulated context as well as episode origin; lossless JSON serialization does not discard target information, and crossed native/canonical results do not establish a universally best format. Report response/turn/family loss mass separately from sample counts or gradient magnitudes. Check individual HF model/data file listings when a README still says weights or converted annotations are absent; annotation releases can omit all media and saved predictions, while project-wide licensing remains unspecified. Trace public CLI wrapper arguments into the evaluator instead of assuming paper observation budgets or greedy generation are the defaults; a static mismatch is a reproduction caveat, not proof that paper scores are wrong. Check exact evaluation annotation snapshots and scene manifests separately from training manifests and checkpoint availability.
- For visual-tokenizer quantization studies, distinguish downstream-understanding proxies from universal semantic or pixel-lossless guarantees, and exact pre-quantization transforms from post-quantization distortion. Trace discrete IDs versus reconstructed features into newly trained embeddings, and nominal per-patch index bits versus stored dtype, entropy, and LLM sequence positions. Separate small-backbone matched quantizer sweeps from industrial-scale system comparisons; verify benchmark-normalized averages and relative percentage gains rather than treating them as percentage points or universal continuous-model parity.
- For composition-sensitive benchmarks, distinguish archive rows, multi-label hits, sampled pools and per-task denominators. Pin the dataset revision; compare exact tag membership and row unions against the loader’s case and substring rules, checking runner signatures separately. Reconstruct the reported task scores from named subject columns for every model before varying weights. State which strata and weights stay fixed. Label a crossover from rounded cells as a sensitivity calculation, not new inference or a significance test. Matching another benchmark’s subject mix does not reproduce its native scores or user votes.
- If hard numbers are absent, do not hallucinate them.
- For differentially private analytics, identify the neighboring unit and what is actually released. Check whether a plot’s ε is per mechanism, per level, or an end-to-end budget before comparing methods. Separate a generated category from observed demand, a selected-sample preference from classification accuracy, and the paper’s noise mechanism from any production variant. When comparing human and model judgments, match the plotted configurations, preserve ties, and do not infer per-item disagreement from aggregate shares.
- For verified-language demos, read the reference semantics and success/error contracts, then check which build and executable the proofs cover. Distinguish trusted front ends, checkers, models and foreign-code assumptions from verified components. A demo run is not a proof of the guest program. Resolve mode `120000` Git links relative to the containing path at the pinned revision instead of treating their raw text as source.
- For codec benchmarks match chart subtitle, driver dispatch, variant entry points and aggregation code. Raw vs wrapped format, whole files vs pieces, warm vs fresh processes and per-input vs per-download averaging can all change a speed ratio. Do not credit assembly from a build name if the measured function is shared. When a subset-only reproduction issue exists, check whether it applies to the default published run.
- For agent-model point releases, compare pinned configs, tokenizers, and weight-shard identifiers separately. Matching cross-host manifest digests do not imply locally hashing the weights; different digests do not show that every tensor changed. Treat encoding-only tests as format checks. If the only time/quality data are a raster graph, check the axes and caption visually, calibrate each panel independently, and check point locations against the dense marker body rather than a centroid pulled by same-color connecting lines. Round estimates, name both effort settings, and keep exact table scores distinct. Test price-ratio claims with an explicit input/output mix, cache and context assumptions, and a dated local-time conversion.
- For serving-quality case studies, separate the provider's schema-compliance result from tool-trigger similarity, HTTP availability, semantic correctness and task success. Inspect the evaluation script's denominator and multi-call aggregation, distinguish workload/sample/result-table revisions, and pin defaults to the reported engine version. Verify call obligation, grammar activation, and per-tool argument enforcement separately; a supported feature may be disabled by request/server defaults. Resolve moved documentation URLs against the live official index; cached extraction can still return text for a now-404 page, and version-tagged repository docs can preserve evidence when a hosted docs page is blocked.
- For KV-cache serving studies, separate compressed-token bytes, per-layer active slices, exact-window storage, preallocated buffers and live/peak device usage. Compare equal batches first, then peak throughput and largest successful batch separately. For synchronous one-token steps, cross-check aggregate tok/s against batch × 1000 / step_ms including amortized work; divide by batch only as a per-sequence estimate, not measured user latency. Check whether the cache was synthetic, whether prefill was timed, and whether an OOM endpoint was tested at +1 or only at a larger step. Keep revised kernels and lifetime fixes separate from paper v1.
- If the artifact is thin, say so diplomatically in the interpretation section.
- Prefer 3-5 meaningful tags, mixing English technical terms and concise category labels when appropriate.
- Titles should be publication-ready, not raw page titles unless the raw title is already strong.
- Descriptions should read like a sharp thesis sentence, similar to existing blog posts in the repo.

## Category and Slug Rules

- First inspect categories already present under `content/blog/`.
- Reuse an existing category when the fit is clear.
- Otherwise create a new category directory with a simple kebab-case name.
- Keep `category` in frontmatter aligned with the directory name.
- Slug should be short, descriptive, and stable.
- Avoid dates in the filename unless the repo already requires them.

Examples:
- `content/blog/ai-systems/context-engineering-stack.md`
- `content/blog/mlops/open-weight-eval-pipeline.md`
- `content/blog/document-ai/layout-reasoning-benchmark.md`

## Commit Message Rules

Default format:

```text
blog: add <slug> post
```

If updating an existing post:

```text
blog: update <slug> post
```

If the article centers on a specific artifact name and a more informative message is clearly better, prefer:

```text
blog: add post on <artifact-name>
```

Keep it short and factual.

## Safe Git Procedure

1. Before drafting, run `git status --short --branch` in `/Users/mean/Documents/Github/d9249.github.io` and fetch the actual deployment branch. Check `content/` on the fetched ref for duplicate titles, IDs and URLs; a stale local checkout can miss an already published post.
2. If the main checkout is dirty, ahead, or diverged, draft and build in an isolated worktree from the fetched deploy ref, e.g. `git worktree add -b blog/<slug> <scratch-worktree> origin/main`. Leave its local commits and untracked drafts untouched; do not stash, reset, or rebase them just to publish.
3. After QA, verify the index has no unrelated entries, stage the article and intended assets by explicit path using `git add -- <post> <assets…>`, compare `git diff --cached --name-only` to that exact list, and run `git diff --cached --check`. Commit only that scope. An empty unstaged diff does not establish that a new untracked article is absent; check status.
4. Keep publication on a user-initiated turn. If the runtime delivers background audit results only in a new unattended turn, prefer a second source-by-source audit in the same foreground turn for a single URL unless a separate reviewer is required. When unattended default-branch writes are denied, preserve the scoped local commit, check the remote without writing, state that deployment did not start, and wait for the user. Do not switch push routes or lower approvals.
5. Confirm only the verified release commit(s) would go out against the current remote deploy ref. Push explicitly to that ref (e.g. `git push origin HEAD:main`) without force, then follow `static-site-publication-qa` through exact-SHA deployment and live readback.

## Quality Bar Before Finishing

Before finalizing, verify:
- The artifact identity is correct
- The article is saved under the intended blog path
- Frontmatter matches repo conventions
- YAML indentation is valid in the saved file. In particular, fields such as `draft:` must align with top-level keys and must not accidentally remain indented under `tags:` or another list item.
- The body contains actual synthesis, not only summary bullets
- Claims are source-grounded
- Markdown tables, if used, render correctly — specifically verify there are no accidental malformed rows such as leading double pipes (`|| ...`) from generation or copy/editing
- After writing the file, perform a concrete file-level check for malformed table rows before committing (for example, inspect the saved markdown or search for lines beginning with `||` in the target post) and fix them if present
- Preserve authored paragraph rhythm when satisfying citation coverage. Never insert blank lines after every cited sentence or mechanically turn a normal paragraph into one-sentence blocks just to raise a verifier score; this produces visibly fragmented Gatsby posts. Keep ordinary Korean body paragraphs at a natural 2–4 sentence cadence, attach citations to the supported sentence/paragraph, and if coverage is genuinely low, add concise source-grounded evidence rather than splitting existing prose.
- The current citation verifier splits sentences only when terminal punctuation is followed by whitespace. A citation written after the period (for example `문장이다.[2] 다음 문장`) can make two rendered sentences count as one verifier unit. Keep normal paragraph cadence while ensuring citation placement or soft line boundaries let the verifier recognize the supported sentence; re-run strict verification rather than adding arbitrary citations.
- Require `static-site-publication-qa` on the built and live article. Use the site's installed Playwright and a compatible browser when available. Inspect Korean paragraph rhythm, citation placement, tables, figures, captions and the source sidebar at both widths. Check for literal `**` around percentages and mixed-language labels followed by Korean particles; replace only affected spans with `<strong>…</strong>`. Fix wrapping in the source copy without dropping evidence or changing shared CSS, then rebuild before staging.
- If generated Markdown tables contain systematic leading double pipes, normalize the saved file directly with a short Python rewrite before committing rather than repeatedly relying on fuzzy patching.
- If file-reading/search tools appear to show stale or deduplicated content right after an edit, verify the saved markdown with a direct terminal/Python read of the file before committing. Do not rely on a cached read when doing final table-format validation.
- Be careful with numbered file viewers that render lines like `44|...`: a valid Markdown table row `| col | ...` can appear visually as `44|| col | ...`. Do not mistake the viewer's line-number separator for a malformed leading double pipe. For final validation, inspect the raw file text with terminal/Python and specifically test whether the line itself starts with `||`.

- If a thumbnail was appropriate, it was either generated and wired in, or consciously skipped with a reason
- If generation APIs were unavailable, a local SVG-to-PNG fallback was considered before skipping thumbnails entirely
- If a text-derived visual was created, a visual spec exists and each number/node/label is grounded in the article or source evidence
- If the source contained structured comparison/workflow information, the post presents it as a table or another clearly scannable block
- Only intended files are staged/committed
- Push status is confirmed or the failure is clearly reported
- For the user's Gatsby blog, a successful `npm run build` can still print repeated Node deprecation warnings such as `punycode` under noisy `ERROR  UNKNOWN` banners. Treat those as non-blocking only when the command exits 0 and Gatsby reports page generation/build completion; otherwise treat them as real build failures.
- If Gatsby cannot resolve a dependency that is already declared in `package.json` and present in `package-lock.json` (for example after an incomplete `node_modules` install), run `npm ci` from the repo root, verify with `npm ls <package> --depth=0`, then rerun the build. Do not add or change dependency manifests merely to repair an incomplete local install.

## Suggested Working Pattern

When the user sends only a link:
1. Inspect the page and any official linked sources
2. Look for reusable official images, diagrams, screenshots, workflow visuals, benchmark charts, or qualitative examples
3. Decide which of those visuals actually improve comprehension and where each should appear in the article; do not default to a single hero image if multiple visuals explain different sections better
4. If the article's own prose has a workflow, architecture, metric, matrix, or executive-summary story that needs a custom figure, read `references/consulting-visual-spec.md` and draft the visual spec before writing the final image block
5. Decide whether the post should also get a generative thumbnail; if yes, define a thumbnail concept from the article angle before writing
6. Look for comparison points, matrices, workflows, benchmark axes, or other facts that should be rendered as a table
7. Infer title/category/slug
8. Draft the post
9. If appropriate, generate and save the thumbnail or text-derived visual asset, then wire it into frontmatter/template conventions or the article body
10. Save the article into the blog repo
11. Verify citations, build, test and inspect the final desktop and mobile render before staging.
12. Follow Safe Git Procedure and `static-site-publication-qa` through deployment and live readback.
13. Lead with the public article link, one useful finding and the verification boundary. Include commit and deployment links; report blockers instead of claiming publication if a gate is incomplete.

## Reference Template

See `templates/blog-post-template.md` for a fill-in structure.
