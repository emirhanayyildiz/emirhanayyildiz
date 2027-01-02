<div align="center">

# Emirhan Ayyıldız

**Independent Software Developer · Web Engineering · Developer Tools**

I build browser-based applications, developer tools, and experimental language/runtime systems. My work focuses on practical product development, maintainable architecture, automated validation, and clear technical documentation.

[Portfolio — GökRadar](https://gokradar.com.tr) · [GitHub repositories](https://github.com/emirhanayyildiz?tab=repositories)

</div>

---

## Featured work

| Project | Overview | Technologies | Status / Demo |
|---|---|---|---|
| **[LUMA Studio](https://github.com/emirhanayyildiz/luma-studio)** | Experimental declarative web UI language, tokenizer/parser/AST pipeline, JavaScript runtime, and browser IDE. | JavaScript · Language tooling · Web APIs · Playwright | [Playground](https://luma-studio-playground.vercel.app/) · [CI](https://github.com/emirhanayyildiz/luma-studio/actions) |
| **[CodePilot](https://github.com/emirhanayyildiz/codepilot)** | AI-assisted coding workspace for creating, editing, and previewing web projects. | React · TypeScript · TanStack · Vite · AI SDK · Supabase | [Repository](https://github.com/emirhanayyildiz/codepilot) · [CI](https://github.com/emirhanayyildiz/codepilot/actions) · Preview currently access-protected |
| **[NexSearch](https://github.com/emirhanayyildiz/nexsearch)** | Turkish/English search experience with a Cloudflare Worker relay, shortcuts, and browser-local history. | HTML · CSS · JavaScript · Python · Node.js · Cloudflare Workers | [Live app](https://nexsearchh.vercel.app/) · [CI](https://github.com/emirhanayyildiz/nexsearch/actions) |
| **[GeoRadar](https://github.com/emirhanayyildiz/georadar)** | Browser visualization for recent global earthquakes and the International Space Station. | HTML5 · Canvas · JavaScript · Public APIs | [Live app](https://georadar-live.vercel.app/) · [CI](https://github.com/emirhanayyildiz/georadar/actions) |
| **[GökRadar](https://github.com/emirhanayyildiz/gokradar)** | Technical SEO and machine-readable discovery resources for a live website. | Web standards · XML · SEO · GitHub Actions | [Website](https://gokradar.com.tr/) · [CI](https://github.com/emirhanayyildiz/gokradar/actions) |
| **[PikselKamera](https://github.com/emirhanayyildiz/pikselcam)** | Browser-based camera and image-effects studio with local canvas processing. | HTML5 · Canvas · JavaScript · WebRTC | [Live app](https://pikselcam-live.vercel.app/) · [CI](https://github.com/emirhanayyildiz/pikselcam/actions) |

## Engineering practices

- Automated checks for syntax, tests, type safety, linting, builds, and selected browser behavior.
- Small, reviewable changes through branches and pull requests.
- Regression tests for security-sensitive input handling and browser resource lifecycles.
- Architecture notes that document system boundaries, trade-offs, setup, and known limitations.
- Explicitly distinguish passing checks, historical test results, and work that remains unverified.

### Current validation snapshot

The links below show live workflow history; check them for the latest result rather than relying on a static badge or an old run.

| Repository | Main CI / deployment | Additional validation |
|---|---|---|
| LUMA Studio | [Workflow runs](https://github.com/emirhanayyildiz/luma-studio/actions) | [Extended compatibility](https://github.com/emirhanayyildiz/luma-studio/actions/workflows/extended-compat.yml) — latest inspected Android emulator job was blocked by runner resource pressure; browser and desktop jobs passed |
| CodePilot | [Workflow runs](https://github.com/emirhanayyildiz/codepilot/actions) | Tests · TypeScript · lint · production build |
| NexSearch | [Workflow runs](https://github.com/emirhanayyildiz/nexsearch/actions) | Node/Python checks · static site build |
| GökRadar | [Workflow runs](https://github.com/emirhanayyildiz/gokradar/actions) | SEO resource validation · Pages deployment |
| GeoRadar | [Workflow runs](https://github.com/emirhanayyildiz/georadar/actions) | Syntax and security regression checks |
| PikselKamera | [Workflow runs](https://github.com/emirhanayyildiz/pikselcam/actions) | Camera lifecycle regression checks |

## Open-source contributions

Selected merged pull requests:

| Project / PR | Contribution |
|---|---|
| [AI Status Hub #29](https://github.com/study8677/ai-status-hub/pull/29) | Fixed filtering of incidents with resolution timestamps and added regression tests. |
| [Browser Sense #52](https://github.com/Veer376/browser-sense/pull/52) | Fixed copy-button timer behavior after repeated clicks. |
| [Shipli #17](https://github.com/lueli11/shipli/pull/17) | Added a bilingual custom error page with retry and navigation behavior. |
| [Still #5](https://github.com/kart747/still/pull/5) | Added a contributing guide. |
| [Rocketbox Three.js #351](https://github.com/ch-bas/rocketbox-threejs/pull/351) | Restored animation error behavior after returning to an avatar. |

## Technology focus

- **Languages:** JavaScript, TypeScript, Python, HTML, CSS
- **Frontend:** React, Vite, TanStack, Canvas, WebRTC
- **Backend & integrations:** Node.js, REST APIs, Supabase, Cloudflare Workers
- **Engineering:** Git, automated testing, CI, debugging, code review, technical documentation
- **Deployment:** Vercel, Cloudflare, GitHub Actions

## Repository governance

Project-level contribution and security guidance is available in the flagship repositories:

| Project | Contribution guide | Security policy |
|---|---|---|
| LUMA Studio | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/luma-studio/blob/main/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/luma-studio/blob/main/SECURITY.md) |
| CodePilot | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/codepilot/blob/main/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/codepilot/blob/main/SECURITY.md) |
| NexSearch | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/nexsearch/blob/master/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/nexsearch/blob/master/SECURITY.md) |
| GökRadar | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/gokradar/blob/main/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/gokradar/blob/main/SECURITY.md) |
| GeoRadar | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/georadar/blob/main/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/georadar/blob/main/SECURITY.md) |
| PikselKamera | [CONTRIBUTING.md](https://github.com/emirhanayyildiz/pikselcam/blob/main/CONTRIBUTING.md) | [SECURITY.md](https://github.com/emirhanayyildiz/pikselcam/blob/main/SECURITY.md) |

## Working principles

1. Start with a concrete user problem and a testable scope.
2. Prefer the simplest architecture that meets the requirements.
3. Make changes in small, reviewable increments.
4. Validate behavior with automated checks and inspect failures.
5. Document limitations instead of overstating readiness.

---

**Build thoughtfully. Test rigorously. Learn continuously.**
