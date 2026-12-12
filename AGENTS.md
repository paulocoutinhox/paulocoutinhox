# 🤖 Agent Instructions

These instructions apply to the entire `paulocoutinhox/paulocoutinhox` repository. Read this file before making changes. This is Paulo Coutinho's public GitHub profile repository, not an application, library or package.

## Mandatory skills

Always use the owner's skills from [paulocoutinhox/skills](https://github.com/paulocoutinhox/skills). Do not substitute unrelated skills with similar names.

- Read the [git skill](https://github.com/paulocoutinhox/skills/blob/main/skills/git/SKILL.md) for every repository task, including documentation-only changes. Read its [workflow reference](https://github.com/paulocoutinhox/skills/blob/main/skills/git/references/workflow.md) before committing or pushing.
- Read the [markdown-docs skill](https://github.com/paulocoutinhox/skills/blob/main/skills/markdown-docs/SKILL.md) whenever creating, editing or reviewing Markdown, including this file. Use its relevant references for writing and validation.
- Load other skills from the same collection when their responsibilities match the task, such as `code-review`, `code-developer`, `editor-config` or `git-ignore`. Do not load unrelated skills.
- Prefer the installed, verified skill files. If unavailable locally, read the official repository's current `SKILL.md` and necessary references through an available repository tool. Do not claim to have used a skill that could not be read. Report any access limitation.
- Follow the owner's explicit instructions and this repository's specific rules over generic skill layout defaults. This profile has its own approved structure.

## Repository structure

```text
.
├── AGENTS.md
├── README.md
└── extras/
    └── images/
        ├── haylen.svg
        └── varn.svg
```

- Keep the profile content in the root `README.md` and all repository-wide agent instructions in the root `AGENTS.md`.
- Store project logos and other profile image assets in `extras/images/`. Use lowercase, descriptive filenames with hyphens when needed.
- Keep the repository small and self-contained. Do not create application source directories, build systems, package manifests, CI workflows, scripts, a documentation site or redundant documentation unless requested.
- Do not commit temporary files, downloaded HTML, caches, credentials, generated previews or unrelated assets.

## Language and writing

- Write all repository content, code examples, comments, filenames and commit messages in English. Communicate with the owner in Brazilian Portuguese unless requested otherwise.
- Use clear, concise, natural English. Keep the profile easy to scan rather than turning it into a long résumé or product catalog.
- Use the owner's established name, product names and terminology. Do not invent professional claims, social accounts, project capabilities, links, statistics or affiliations.
- Preserve existing verified information and unrelated owner changes. Remove or replace existing content only when the task requires it.
- Keep paragraphs on one source line, use language identifiers on fenced code blocks, and avoid redundant sections or decorative noise.

## Profile layout

Preserve the compact layout of the current profile. The order of the main sections is:

1. Centered greeting and concise professional subtitle.
2. Centered website, social links and profile-view badge.
3. Compact introduction and support links for GitHub Sponsors and Ko-fi.
4. Featured Projects.
5. Projects, grouped by category.
6. Paulo Skills, with concise Antigravity installation and usage instructions.
7. Organizations, grouped by category.
8. Centered GitHub contribution streak.

Do not add a dedicated languages or technologies section, large technology-icon grids, oversized badges, extra statistics panels or verbose biography sections. Keep the current visual hierarchy and modest emoji usage. Keep existing social and support links unless the owner requests a change or a verified correction is necessary.

## Featured projects

Haylen, Varn and Cloudfye are the three primary projects, in this order. Keep them together in one compact, three-column row with their logos, names, brief descriptions and links. Do not promote another project to this section or change the order without the owner's direction.

| Project | Description | Website | Repository |
| --- | --- | --- | --- |
| Haylen | Cross-platform engine for games and applications. | [haylenengine.com](https://haylenengine.com/) | [haylen-org/haylen](https://github.com/haylen-org/haylen) |
| Varn | Cross-platform Lua runtime for complete applications. | [varn.pages.dev](https://varn.pages.dev/) | [varn-org/varn](https://github.com/varn-org/varn) |
| Cloudfye | Browser-based development platform powered by WebAssembly. | [cloudfye.com](https://cloudfye.com/) | Do not add a repository link. |

Use the name `Cloudfye` and the domain `cloudfye.com`. Do not use the former BuilderX or LangStudio names or domains in the profile. Do not describe repository visibility or include a repository link for Cloudfye. Its logo and website links must not expose internal resources. Keep the website and repository links for Haylen and Varn.

## Logo and asset rules

- Keep official branding. Use the actual logo supplied by the owner or obtained from the verified official project source. Never generate a replacement logo, guess its shapes or use a similarly named product's branding.
- Store all three featured logos locally as `extras/images/haylen.svg`, `extras/images/varn.svg` and `extras/images/cloudfye.svg`. Reference them using relative paths, not external image URLs.
- Use a square 256 × 256 SVG canvas, transparent background, centered artwork, original colors and preserved aspect ratio. Use an appropriate square `viewBox` and `preserveAspectRatio="xMidYMid meet"`. Do not stretch artwork or force a non-square source into square dimensions without normalizing the asset.
- Display all three normalized logos at 120 × 120 pixels. Balance their optical size and padding, keep names and links aligned, and inspect the result in light and dark themes and at narrow widths.
- Do not add background rectangles, decorative cards, extra frames or alternating table rows for the logos. Preserve the official artwork and avoid cropping meaningful elements.
- Keep SVGs self-contained, without external images, fonts, scripts or remote resource references. Check XML validity, dimensions, transparency, and actual visual output before replacing any asset.
- The official Haylen symbol comes from [Haylen's symbol SVG](https://github.com/haylen-org/haylen/blob/main/extras/images/symbol.svg). The official Varn wordmark comes from [Varn's logo SVG](https://github.com/varn-org/varn/blob/main/extras/images/logo.svg). Both have local normalized copies.
- The official Cloudfye source is [cloudfye.com/logo.svg](https://cloudfye.com/logo.svg). The current README still references that external URL because the source file has not yet been retrieved. When it is available, save and normalize the actual SVG locally, update the README to the local path, and verify that the logo renders. Until then, preserve the existing working reference rather than creating an empty, fabricated or broken local asset.
- Dynamic social badges, visitor counters, the contribution streak and support badges are intentional external services. The local-asset rule concerns project logos and static artwork, not these dynamic services.

## Project and organization catalogs

Keep the other projects in the existing compact categories: C++ & Cross-Platform, AI & Agents, Python & Web, Desktop & Tools, and Game Development. Keep organization categories consistent with the current README.

- Preserve existing project and organization entries unless the owner requests removal or a verified correction requires it.
- Keep FastKit, safe-cpp, Cachefy, Queuefy and Paulo Skills in their appropriate categories. Do not duplicate featured projects in the general project catalog.
- Use verified canonical project names and public destinations. Prefer the official repository or website appropriate to each project.
- Avoid static star counts, unverified badges, repeated descriptions and long per-project cards.
- GitHub pinned repositories are separate profile metadata, not content controlled by this README. The owner's requested pin change is to replace XPLPC with Haylen. Only make that change when an authorized tool supports it. Do not remove XPLPC from the project catalog or claim a pin changed merely because the README was edited.

## Paulo Skills documentation

Keep a short dedicated section linking to [Paulo Skills](https://github.com/paulocoutinhox/skills). Document the verified installation procedure for Google Antigravity using the Skills CLI, with Node.js 22.20 or later as currently documented by the skills repository.

```bash
npx skills add paulocoutinhox/skills -g -a antigravity -s '*' -y
```

The documented user-scope directory is `~/.gemini/config/skills/`. Explain that the user can ask Antigravity to use a named skill, for example `code-developer`, and can run the same installation command to refresh the collection. Link to the official [installation guide](https://github.com/paulocoutinhox/skills/blob/main/docs/installation.md). Recheck the upstream documentation before changing the command, prerequisites, directory or invocation instructions. Do not invent client-specific syntax.

## Git and delivery policy

Use a direct-to-`main` workflow for authorized updates to this repository. Always use the owner's `git` skill. Every completed write task must be delivered as exactly one new commit and one successful push to `main`, covering the entire requested change.

- Treat one commit per task as a delivery rule, not a request to collapse or rewrite existing repository history.
- Do not create intermediate, fixup, checkpoint or per-file commits. Complete all edits and checks before committing. Do not create a branch, pull request, merge commit, tag or release unless explicitly requested.
- For a local checkout, inspect the repository root, current branch, remote state, status, staged and unstaged changes, untracked files and author configuration. Preserve unrelated work and synchronize safely with the current remote head.
- Stage only the intended paths. Review the entire staged diff, filenames, file modes, deletions and whitespace before committing. Use a short, imperative English conventional commit subject such as `docs: update featured project logos`.
- Push the completed commit once using normal fast-forward delivery to `origin/main`. Never force-push, reset, discard user changes, rewrite published history or skip hooks to satisfy the single-commit rule.
- For remote-only tools, read the actual `main` head and base tree, build all file additions, updates and deletions into one tree, create one child commit, and advance `main` once with a non-forced update and expected-head protection where supported. For one-file tasks, an atomic contents update is acceptable if it creates only one commit and safely updates the intended branch.
- If another writer changes the branch or a push is rejected, inspect the new state, preserve incoming changes and reconcile before attempting delivery again. Do not overwrite concurrent work. Do not claim a prepared commit was pushed until the branch ref is verified.
- Read-only tasks do not create commits or pushes. Publication outside the requested scope requires separate authorization.
- Do not add AI attribution, tool names or generated co-author trailers to commit messages. Use the authorized identity.
- Verify the final remote branch, commit parent, changed paths and resulting files. Report the actual commit hash and link, checks performed, and any unresolved limitations.

## Validation before delivery

Perform the checks appropriate to the changed files. There is no existing application build or automated test suite in this repository.

1. Read the current `README.md`, this file and any affected assets before editing.
2. Check every changed Markdown link, HTML `href` and `src`, exact-case local path, fenced code block and table structure. Preserve the section order and unrelated content.
3. Confirm product names, canonical domains, logos, project repositories and installation commands against official sources when affected by the task.
4. Validate changed SVGs as XML and confirm their square canvas, centered proportions, transparent background and self-contained resources.
5. Preview the actual GitHub rendering when possible, checking desktop and mobile widths and both themes. Distinguish source validation from visual inspection if the host preview is unavailable.
6. Review the complete intended diff, ensure no unrelated files or sensitive material are included, and deliver it in one commit and one push.
7. Read the resulting files and remote branch again. Report what was actually verified, without claiming external links, commands, rendering or CI were tested when they were not.

## Maintenance

Keep these instructions synchronized with the owner's explicit decisions. If the owner changes the project structure, layout, branding, skill workflow or Git policy, update this file together with the affected files in the same single delivery commit. Do not add speculative rules or undocumented requirements. When access or tooling blocks part of a task, complete the independent work safely and disclose the remaining blocker.
