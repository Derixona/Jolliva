# Jolliva

### Bring your people closer.

**A Nigeria-first digital invitation platform for creating thoughtful, occasion-specific invitations with rich media, optional voice narration, and simple guest responses.**

> **Project status: Planning / pre-development.** This repository currently contains project documentation. The features, architecture, and directory structure below describe the intended product, not an existing implementation.

[Overview](#overview) · [Invitation workflow](#invitation-workflow) · [Occasion categories](#occasion-categories-and-templates) · [Architecture](#architecture) · [Roadmap](#development-roadmap) · [Contributing](#contributing)

---

## Overview

Jolliva is being designed to help hosts turn an occasion into a complete digital invitation experience—not just a static flyer.

A host will choose an occasion category and type, select a matching invitation design, provide event details, upload photos or video, and optionally add music and spoken narration. Once approved and published, the invitation will be available through a shareable link that guests can open in a browser and use to respond.

The initial audience is Nigerian hosts, families, organizations, and event planners. The experience will prioritize mobile devices, WhatsApp sharing, culturally appropriate occasion details, and reliable access on constrained networks.

### The problem

Traditional invitation workflows often split important information across flyers, videos, and chat messages. This can lead to:

- Repeated questions about dates, locations, schedules, and dress codes.
- Manual attendance tracking and inconsistent guest counts.
- Outdated information circulating after plans change.
- Large media downloads before guests can find essential details.
- Generic templates that do not suit the tone of an occasion.
- Synthetic narration that mispronounces names or competes with background music.

### Our approach

Provide one clear invitation destination with structured details, category-specific design, optional media, accessible playback controls, and organized RSVP collection.

**Product principle:** a guest should never need to play audio, watch a video, download an application, or create an account just to find essential event details and respond.

## Product goals

- Make creating a polished invitation approachable for non-designers.
- Give each occasion category its own template catalogue and visual direction.
- Support Nigerian event structures, including multiple wedding sessions, family hosts, dress colours, and landmark-based directions.
- Make optional narration clear, appropriate to the occasion, and reviewable before publication.
- Keep essential guest interactions usable without downloading large media.
- Protect private event information and host-owned guest data.
- Build a maintainable system that a three-person team can deliver incrementally.

Music, animated reveals, and RSVP tracking already exist in other invitation products. Jolliva's proposed positioning is the **combined quality of local occasion support, pronunciation review, narration-and-music mixing, privacy, and lightweight guest access**. That positioning remains a hypothesis to validate with real hosts and guests.

## Invitation workflow

```text
Choose occasion category
          ↓
Choose occasion type
          ↓
Select a category-owned, compatible template
          ↓
Enter occasion details and sessions
          ↓
Upload optional images, video, and music
          ↓
Add optional narration → review pronunciation → preview audio mix
          ↓
Configure RSVP and invitation privacy
          ↓
Preview and publish
          ↓
Share the invitation link and manage responses
```

### Host experience

Hosts will be able to save drafts, review the invitation as a guest, and explicitly publish approved revisions. Editing a draft must not partially change a live invitation.

### Guest experience

Guests will open a link, read the occasion details, choose whether to enable sound, and submit an RSVP. Calendar downloads, directions, and host contact details will support the experience where appropriate.

Sharing through WhatsApp means opening a share action or copying a link. It does not imply automated bulk messaging, confirmed delivery, or a recorded RSVP.

## Occasion categories and templates

**Templates belong to occasion categories. They are not presented as one mixed gallery.**

| Occasion category | Example occasion types | Proposed template family |
| --- | --- | --- |
| Weddings & unions | Introduction, engagement, traditional wedding, white wedding, wedding anniversary | Heritage, Vow |
| Birthdays & milestones | Adult birthday, children's birthday, graduation, retirement | Spotlight, Bloom |
| Baby & family | Naming ceremony, dedication, baby shower, family reunion | Little Dawn |
| Memorials | Funeral, remembrance, celebration of life | Still Light |
| Faith & community | Church programme, mosque gathering, thanksgiving, community meeting | Gathering |
| Business & formal | Product launch, conference, award ceremony, company dinner | Signature |

Template names describe the planned design catalogue; none are implemented in this repository yet. Each category will be enabled only when at least one appropriate template is implemented and tested.

### Template selection rules

1. Every template belongs to exactly one occasion category.
2. A template can support one or more occasion types within that category.
3. The host sees only templates matching the selected category and type.
4. Changing category requires selecting a new compatible template.
5. Common event details should be preserved where possible; incompatible fields must not disappear without warning.
6. The backend must reject incompatible assignments, even if a request bypasses the interface.

Shared rendering components are encouraged. However, adapting a layout for another category creates a separate template entry under that category—not a cross-category catalogue shortcut.

### Category-specific design direction

| Template | Direction |
| --- | --- |
| **Heritage** | Ceremonial layouts, restrained geometric ornament, and clear family/host hierarchy. |
| **Vow** | Editorial typography, botanical details, generous spacing, and gentle motion. |
| **Spotlight / Bloom** | Expressive milestone typography, celebratory colour, and optional portraits. |
| **Little Dawn** | Soft shapes, warm colours, and welcoming family-focused layouts. |
| **Still Light** | Dignified typography, minimal ornament, and restrained transitions. No celebratory effects by default. |
| **Gathering** | Welcoming, programme-focused layouts with appropriate host-selected customization. |
| **Signature** | Structured grids, organization branding, and clear schedule and venue information. |

## Planned capabilities

### Initial release scope

- Host authentication and owner-scoped event management.
- Category and occasion-type selection.
- Curated, category-owned invitation templates.
- Structured event details and optional multiple sessions.
- Draft saving, guest preview, and revisioned publication.
- Image and short-video uploads with background verification and processing.
- Optional uploaded music, recorded narration, or generated speech.
- Pronunciation samples and host-approved narration previews.
- Background music mixing with automatic ducking beneath speech.
- Shareable links with explicit access modes and revocation.
- Accountless guest RSVP, deadlines, and bounded plus-ones.
- Host response dashboard and CSV export.
- WhatsApp sharing, QR links, calendar downloads, and directions links.
- Quiet viewing, reduced-motion support, and low-data access.

### Later candidates

- Event-scoped collaborators and planner workflows.
- Consent-aware reminders and transactional notifications.
- Organizer payments in naira through a reviewed payment integration.
- Additional templates and tested language/voice options.
- Waitlists and optional QR check-in.
- Time-aligned captions or more advanced media timelines.

### Outside the initial scope

Native mobile applications, voice cloning, AI-generated full videos, unrestricted design canvases, automated bulk WhatsApp messaging, guest ticket sales, gifting escrow, and a template marketplace.

## Voice narration and music

Narration will be optional. Hosts can provide text for speech generation or use an authorized recording.

### Proposed processing flow

1. Validate ownership, text length, language support, and generation allowance.
2. Let the host select a voice and an occasion-appropriate delivery preset.
3. Generate a short pronunciation sample for important names or venues when requested.
4. Generate and store the approved narration through a background job.
5. Normalize the speech and prepare the uploaded or licensed music bed.
6. Lower the music during narration, apply suitable fades, and produce one mixed playback asset.
7. Require a final preview and host approval before publication.

A pre-mixed audio asset avoids drift between independently playing speech and music. Narration is **spoken audio over music**, not singing or automatic beat-matched performance.

Suggested delivery presets include warm and ceremonial for weddings, bright and friendly for birthdays, composed and respectful for memorials, and clear and confident for business events. Actual provider controls and results must be tested; presets do not guarantee a specific emotion or accent.

### Provider policy

The backend will use a provider adapter rather than tie the domain model to a specific speech API. ElevenLabs is an initial evaluation candidate, not a finalized dependency.

Selection will depend on pronunciation quality, supported languages and controls, commercial terms, privacy, reliability, and total cost. Nigerian accent and Yoruba, Igbo, or Hausa support will not be advertised without appropriate testing.

Generated narration will be disclosed as AI-generated. Voice cloning and celebrity imitation are outside the initial scope. Hosts must have appropriate rights to uploaded music, imagery, recordings, and video; an upload confirmation alone does not grant those rights.

## Brand and interface direction

**Working name:** Jolliva, pronounced *jo-LEE-vah*.

**Tagline:** Bring your people closer.

The name remains subject to trademark, company-name, domain, and handle checks. Brand concepts are not legal clearance.

### Visual foundation

| Token | Value | Intended use |
| --- | --- | --- |
| Aubergine | `#321D3A` | Primary brand colour, headings, and primary actions |
| Warm ivory | `#FBF7F2` | Main canvas and light surfaces |
| Coral | `#E57667` | Restrained celebratory accents |
| Muted gold | `#B59458` | Decorative rules and ornament |
| Ink | `#27232B` | Body copy |
| Sage | `#71846B` | Supporting decorative accents |

These are design tokens, not pre-approved accessible text combinations. Validate actual foreground/background pairs against WCAG 2.2 AA requirements.

### Typography

- **[Fraunces](https://fonts.google.com/specimen/Fraunces):** invitation names and editorial headings; initial weights 400 and 600.
- **[Inter](https://fonts.google.com/specimen/Inter):** navigation, forms, event details, and RSVP; initial weights 400, 500, and 600.

Both are Google Fonts selections. The production preference is self-hosted WOFF2 files with necessary subsets, retained licence files, sensible fallbacks, and `font-display: swap`. Font assets are not yet included in this repository. Final logo lettering is a separate identity decision.

### Layout and motion

- A guided host editor with focused steps and a guest preview.
- A single-column mobile editor rather than a compressed desktop layout.
- Real text for essential information, not details embedded only inside an image.
- Visible audio pause/mute controls and a quiet viewing option.
- Short, optional reveals that never block important details.
- Reduced-motion support, visible keyboard focus, and generous interaction targets.
- A shared invitation renderer for editor preview and the published guest page.

## Technical direction

The backend language is **Go**. The remaining stack choices below are recommendations to validate during implementation. Frontend frameworks have not yet been selected.

| Layer | Proposed choice | Reason |
| --- | --- | --- |
| Backend | Go modular monolith | Explicit boundaries without distributed-system overhead |
| HTTP | Standard `net/http` with chi | A small routing layer that preserves standard-library learning |
| API | REST/JSON with OpenAPI 3.1 | A shared contract for independently developed frontend clients |
| Database | PostgreSQL | Relational constraints and transactions for ownership, guests, and publication |
| SQL access | pgx + sqlc | Explicit SQL with generated Go query types |
| Background jobs | Durable PostgreSQL-backed queue and a Go worker | Reliable asynchronous work without an additional datastore initially |
| Media storage | S3-compatible object storage | Persistent uploads and derived media outside application disks |
| Audio/media processing | FFmpeg and ffprobe | Inspection, normalization, transcoding, and mixing |
| Host web authentication | Secure server-side sessions | Revocable browser sessions without requiring client-stored bearer tokens |
| Deployment | Containerized API and worker; managed database where practical | A straightforward operating model for a small team |

Queue library selection, hosting, identity implementation, and provider contracts remain open decisions. Production background work must not rely on in-memory queues or untracked goroutines.

## Architecture

```text
Host interface ─────┐
                    ├── HTTPS / REST API ── Go API ── PostgreSQL
Guest interface ────┘                         │             │
                                             │        Durable jobs
                                             │             │
Browser ── scoped upload ── Object storage    │         Go worker
                                  ↑          │         /       \
                                  └── Verified media / mix    Speech provider
                                             │
                                    Controlled media delivery
```

The API and worker will share a codebase but run as separate processes. CPU-intensive media work must not block HTTP requests. Private originals and private invitation assets require access-aware delivery; not every object should be publicly exposed through a CDN.

### Design patterns

- **Feature-oriented modules:** identity, catalogue, invitations, media, narration, guests, and publishing.
- **Thin HTTP handlers:** parsing and transport concerns stay separate from application rules.
- **Explicit SQL and transactions:** enforce RSVP limits and publish consistent revisions.
- **External-service adapters:** isolate speech, storage, messaging, and payment integrations.
- **Immutable published revisions:** draft edits do not silently modify a live invitation.
- **Optimistic concurrency:** conflicting draft edits return a clear conflict instead of overwriting changes.
- **Idempotent operations:** repeated submissions or retried jobs must not duplicate responses or costly work.
- **Durable asynchronous processing:** jobs support retries, bounded execution, and observable failure states.

### Why not microservices first?

For a three-person team with one backend developer learning while building, multiple services would add deployments, network failure modes, tracing, and distributed consistency before there is evidence they are needed.

Likewise, GraphQL, a separate Redis deployment, and a freeform canvas are not rejected as bad technologies. They are deferred because their additional complexity does not yet solve a demonstrated first-release requirement.

## Domain rules

The implementation must preserve these invariants:

- Every host operation checks ownership or an explicit permission.
- Templates and their compatible occasion types belong to the same category.
- Publishing requires valid content and ready, verified referenced assets.
- A published revision references a stable template version and content snapshot.
- Concurrent RSVP requests cannot exceed an invitation's allowed plus-ones or configured event capacity.
- Updating a response does not create a second attendee count.
- Stale media or narration jobs cannot overwrite a newer approved revision.
- Dates are stored as UTC instants with the event's IANA time zone, such as `Africa/Lagos`.
- Access secrets are separate from entity IDs; knowing a UUID is not authorization.

## Privacy and security

### Invitation access modes

- **Public:** intended to be freely shared.
- **Unlisted:** accessible to anyone holding the link, but excluded from indexing. This is not authenticated privacy.
- **Invite-only:** a revocable guest or household token grants scoped access, with optional additional verification when required.

A token proves possession of a link, not a person's identity. Forwarding remains possible unless stronger verification is deliberately introduced.

### Security priorities

- Owner-scoped authorization and cross-account access tests.
- Secure, HttpOnly session cookies, CSRF protection, login throttling, and administrative access controls.
- Scoped, short-lived upload authorization and verification of actual file contents.
- Quarantined originals, safe derivatives, metadata removal, and restricted media-processing resources.
- No arbitrary user-supplied HTML, scripts, or SVG uploads in the initial release.
- FFmpeg invoked with controlled arguments, bounded runtime, and no shell interpolation.
- Generation quotas and rate limits to prevent abuse and unexpected provider costs.
- Guest secrets and contact details excluded from routine logs and third-party analytics.
- Generic previews for private invitations and explicit private-media expiry/revocation behavior.
- Encrypted backups, documented retention, and tested restoration.

Nigeria Data Protection Act requirements, vendor processing arrangements, cross-border transfers, child-related media, and data-subject requests require appropriate legal and operational review. This README is not a compliance certification or a security audit.

## Development roadmap

Milestones are outcome-based, not promised delivery dates.

| Phase | Deliverable |
| --- | --- |
| **1. Discovery and contracts** | Validate host/guest needs; choose pilot occasion types; agree API examples, template schema, budget, and frontend integration boundaries. |
| **2. First vertical slice** | Authenticate a host, select catalogue entries, create a text-only invitation, publish a link, and collect an RSVP. |
| **3. Editor and catalogue** | Implement category-owned templates, draft saving, preview parity, multiple sessions, and publication revisions. |
| **4. Media pipeline** | Add scoped uploads, verification, derivatives, durable jobs, and failure recovery. |
| **5. Narration and mixing** | Add recorded narration, speech-provider integration, pronunciation samples, quotas, and approved audio mixes. |
| **6. Guest controls** | Complete privacy modes, response limits, exports, sharing, calendar, and directions. |
| **7. Pilot and hardening** | Test devices, accessibility, security boundaries, backup recovery, performance, and actual operating costs. |
| **8. Release review** | Resolve release-blocking findings, confirm licences and privacy obligations, and validate monitoring/support readiness. |

### First backend milestone

Build one complete text-only flow before adding media or AI:

```text
Authenticate → Select category/type/template → Save draft → Publish → RSVP
```

Write ownership, duplicate-response, and invalid-template tests as part of that first milestone.

## Team responsibilities

| Area | Suggested ownership |
| --- | --- |
| Backend | Go API, PostgreSQL, authorization, uploads, jobs, speech integration, publishing, and RSVP rules |
| Host interface | Dashboard, guided editor, template selection, draft states, and media/narration controls |
| Guest experience | Shared renderer, invitation layouts, responsive behavior, RSVP interface, motion, and accessibility |
| Shared | API contract, integration tests, design review, security review, and release decisions |

Frontend tools can differ where practical, but the team should avoid independently reimplementing the same invitation renderer. Agree its ownership and integration boundary before template development.

## Quality and release criteria

Before a public release, verify:

- Category/type/template compatibility on both client and server.
- Correct event dates, time zones, session details, and RSVP deadlines.
- Preview and published-renderer consistency.
- Readable details and functional RSVP without audio or video.
- Explicit sound activation and working quiet/pause controls.
- Authorized access to events, jobs, uploads, guest data, and exports.
- Concurrent response handling and bounded plus-ones/capacity.
- Job retries, provider timeouts, duplicate delivery, and stale-result protection.
- Upload validation and media-worker resource limits.
- Keyboard interaction, reduced motion, screen-reader basics, and meaningful validation errors.
- Android Chrome, iPhone Safari, and relevant WhatsApp in-app browser behavior.
- A successful backup restore into a clean environment.

Performance targets will be validated on declared devices and networks. The initial goal is a lightweight essential guest page, with large media loaded on demand rather than blocking event details or RSVP.

A later audit requires the actual source code, staging deployment, role-specific test accounts, API contract, dependency inventory, and deployment configuration. Documentation alone does not establish production readiness.

## Repository structure

The current repository contains this README. The following is a **proposed backend layout**, not an existing directory tree:

```text
cmd/
  api/                  # HTTP server entry point
  worker/               # Background worker entry point
internal/
  identity/             # Host accounts and sessions
  catalogue/            # Categories, occasion types, templates
  invitations/          # Drafts, content, and event sessions
  guests/               # Guest invitations and RSVP rules
  media/                # Uploads and derivative processing
  narration/            # Speech adapters and audio mixing
  publishing/           # Revisions and share access
  platform/             # Configuration and shared infrastructure
api/
  openapi.yaml          # Frontend/backend API contract
db/
  migrations/           # Versioned schema changes
  queries/              # SQL queries for code generation
tests/
  integration/          # Database and boundary tests
```

## Getting started

There is no runnable application, dependency manifest, database migration, or local development command yet.

To obtain the repository:

```bash
git clone https://github.com/Derixona/Jolliva.git
cd Jolliva
```

When the first implementation is committed, this section should document verified prerequisites, environment variables, local services, migration commands, API/worker startup, and test commands. Do not assume speculative setup commands are supported.

## Contributing

The project is being developed by a three-person team. Coordinate ownership before introducing a new framework, infrastructure service, external provider, or breaking API change.

For contributions:

1. Describe the problem and acceptance criteria in an issue or agreed task.
2. Create a focused branch and keep changes small enough to review.
3. Document meaningful architectural trade-offs rather than only naming a technology.
4. Update the API contract and examples when request or response shapes change.
5. Include appropriate tests and migration/rollback considerations.
6. Never commit secrets, production guest data, or unlicensed media.
7. Submit a pull request with a summary, test evidence, and known limitations.

Security-sensitive findings should not be posted publicly with exploit details or private data. Arrange a private reporting channel with the repository owner until a dedicated security policy is published.

## Open decisions

- Initial self-service scope versus a staff-assisted pilot.
- Weekly team availability, hosting budget, and pilot audience.
- Frontend framework choices and the shared renderer contract.
- First two occasion types to implement and validate.
- Speech provider/model, tested voices, and commercial terms.
- Licensed music source, media limits, retention, and usage allowances.
- Brand clearance and production vector identity.
- Hosting region, recovery objectives, and production operations ownership.

## Research references

The planning direction was informed by public product and documentation pages reviewed in December 2026:

- [Greenvelope](https://www.greenvelope.com/) — digital invitations, music, RSVP, and guest management.
- [Paperless Post upload documentation](https://paperlesspost.zendesk.com/hc/en-us/articles/360013039431-Upload-Your-Own-Image-Photo-GIF-or-Video-to-Your-Card-or-Flyer) — invitation image/video support and format distinctions.
- [WeInvite](https://weinvite.site/) — Nigerian occasion websites and WhatsApp-oriented guest access.
- [QuikRSVP music guide](https://quikrsvp.com/resources/wedding-invitation-with-music) — invitation music and personalized audio workflows.
- [ElevenLabs TTS documentation](https://elevenlabs.io/docs/overview/capabilities/text-to-speech) — speech capabilities and provider considerations.

Public documentation is not an exhaustive competitor audit. A feature not described on a reviewed page is not proven absent, and vendor capabilities or terms may change.

## Licence

No project licence has been selected or added at this stage. Public repository visibility does not itself grant permission to reuse or redistribute the code. Third-party libraries, fonts, templates, and media retain their respective licences.

---

**Jolliva — a thoughtful invitation, a clear response, and your people closer.**
