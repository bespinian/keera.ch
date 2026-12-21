# Keera Website

Thirty-nine hand-written static pages - thirteen in German at the root, the same
thirteen under `en/` and `fr/` - plus `404.html`. No build step: every push to
`main` deploys the repo to GitHub Pages as committed (see the README).

Run `python3 .github/check.py` before committing. It checks what a program can:
shared markup, the switcher, metadata and the strings pages share, FAQ JSON-LD,
the 404 page, links, anchors, scripts, unused files and classes, and hex values
outside the tokens. The deploy runs it and stops on a failure. The rules below
still apply where it is silent.

## Ground rules

- Markup carries classes only. The whole design is `assets/css/keera.css`: no
  inline `style`, no per-page `<style>`, no client-side rendering. Read the
  stylesheet before adding a class; most sections need nothing new.
- Every page exists three times. A change to one language is a change to all
  three, and copies of shared markup (icons, logos, header, footer, form) stay
  identical.
- The site runs three scripts and no others: `contact-form.js` on pages with a
  form, `google-tag.js` on every content page, `language.js` on the German home
  page. Inline `<script>`s are data only: the JSON-LD, and one speculation-rules
  block, the same on every content page.
- A new third-party script, host or processor goes into `privacy.html`, in all
  three languages, before it ships.

## Design

- **Quiet.** One accent on a white or near-black ground, following the system
  scheme; there is no toggle. No gradients, glows or animation. There are two
  motions, both off under `prefers-reduced-motion`: smooth anchor scrolling, and
  the home hero's `.intro`, CSS only: Keera and her gateway come in once on
  load, then requests keep flowing through the gateway's checks in a loop. Do
  not add a third.
- **Every colour is a token.** Hex values live only in the token blocks
  (`:root`'s `light-dark()` pairs, the `.theme-leaf` hover, `@media print`);
  anywhere else a hex is right in one scheme only. Partner and customer logos
  are the exception: their brand fills sit as `fill` attributes in the markup.
- **The accent is blue**, except on the three sustainability pages, where
  `class="theme-leaf"` on `<body>` swaps it for green. It is a swap: no page
  shows both, and no other page gets a theme class.
- **`.sprawl-void` and `.flow-branch` are the only other colours**, a pair:
  `--err` under `index.html#problem`, `--ok` under `gateway.html#architecture`.
  Move them together; do not add a third.
- **One idea per section**: a heading, at most two short paragraphs, then three
  or four short cards or one table. `gateway.html#features` is the one six-card
  section.
- **Simple language.** Short sentences, plain words. German _du_, English _you_,
  French _vous_.
- **Keera stays.** The mascot and the comic are the point of difference. Each
  product page has one diagram, and a diagram must say something the prose does
  not. Pricing has its hero image and no diagram; the three legal pages have no
  artwork.
- **Do not add** logo strips, fake terminal sessions, benefit grids, integration
  cards, pricing outside `pricing.html`, hosted-model tables outside
  `models.html`, customer quotes or a light/dark screenshot toggle. Two rows
  look like logo strips and are not: the partners on
  `sovereignty.html#infrastructure` (the companies whose hardware Keera runs on,
  nobody else) and the customers under the home hero (real customers, each
  linked, nothing else).

## Positioning

- **Keera is the sovereign AI platform** for Swiss companies and public
  organisations, and the home page says so: batteries included (agents, chat,
  inference, every model behind one gateway), full control over cost and where
  the data flows, open-weight models hosted in Switzerland beside the global
  frontier models. The product pages keep their own product; only the home page
  and `llms.txt`'s opening present the whole platform.
- **One product order everywhere: Gateway, Agents, Chat, Engine** - nav,
  footer, home cards, form checkboxes, `.plan-table`, sitemap, `llms.txt` and
  any sentence that lists them; a list without one drops it and keeps the rest
  in order. The gateway comes first because it is the wedge: it also governs
  the models a customer already pays for.
- **Keera Engine is a model-agnostic inference engine** on open technology
  (Kubernetes, vLLM, llm-d). It runs any open model vLLM can serve; Keera's
  three fine-tunes are one option, never the offer. It sits _behind_ the gateway
  and is never called a client of it. Its efficiency claims stay with what vLLM
  and llm-d do. Nothing sells Keera as a set of models.
- **Keera Agents runs AI agents for a business**, built on the gateway: each
  agent has its own sandbox, workspace and memory, takes work from Teams, Slack,
  Google Chat, Keera Chat, a squad's board, a schedule or a folder, works in the
  services it is connected to, read-only or with write access, and calls every
  model through the gateway with a key of its own. Code in GitHub and GitLab is
  one of those services, never the lead. It also gives engineers workspaces: a
  machine of their own with a coding agent (pi in a terminal, or VS Code with
  Cline), whose model calls go through the gateway with their own key. It has no
  price anywhere on the site, and its source is not public: no repo link.
- **Keera Chat** (`chat.keera.ch`) is part of the gateway, not a product of its
  own: a page, a nav item, a home card and a form checkbox, but no price.
- **Source-available, not open source.** The gateway and the chat are public on
  GitHub (`bespinian/keera-gateway`, `bespinian/keera-chat`) under the Keera
  Community Licence. Say the source can be _read_ and name the licence; never
  call either open source. Open source is the stack beneath: Kubernetes, vLLM,
  llm-d, the open-weight models. The footer's GitHub link points at the gateway
  repo, not the organisation.
- **Content, not record.** Wherever data handling comes up - the FAQs, the chat
  page, the terms - the prompt and the answer are never stored or trained on,
  while the request (who, when, which model, how many tokens, which decision) is
  kept in the customer's audit log. Never write "nothing is logged". Keera
  Agents is the one place content is kept, and says so: the agent's memory and
  files in its workspace, and each task's log for 90 days, so a person can check
  its work.
- **The docs** (`docs.keera.ch`, English, labelled _Docs_ everywhere) are the
  only links on the site that open in a new tab
  (`target="_blank" rel="noopener"`).

## Pages

What the markup does not already show.

- **`index.html`** - Four visuals, no more: the hero, the `.sprawl`, the
  `.stack` and comic page 1; the customer logos do not count. The hero is
  `figure.hero-art.intro`: Keera steps in ("Das ist Keera."), her gateway rises
  in front of her, and requests from an agent, the chat and an application go
  through its three checks to a Swiss open-weight model, a frontier model or a
  local LLM. The CSS outside its motion block is a still frame of the loop, so a
  still viewer sees the same figure; the checks follow `#control`'s labels where
  they share one. The `<img>` is the plain hero image, so its `sizes` and
  priority are unaffected. The customer row is a white band under the white hero, so the
  alternation from `#problem` down is untouched; for now it carries `hidden`,
  with its markup and CSS kept so it can come back. The sections follow the
  visitor's questions: `#problem` states the problem before naming the product,
  `#control` answers it straight after, `#platform` shows what comes with it,
  `#deploy` where it runs. `#platform` is the batteries: four cards, two-up,
  one per product, each leading with what it does for the customer rather than
  its technology. `#control` is the gateway seen from the platform, a six-row
  `.stack`: one endpoint, then budgets, data flow and the audit log, then the
  Swiss and the frontier models behind it. `#problem`'s middle fact (cost
  control) sets up its Budgets row; change the two together. `#control`'s names
  are independent of `gateway.html#features`, and it never says content is
  unstored without naming the gateway, since Keera Agents keeps some.
- **`gateway.html`** - `#security` is what the endpoint decides for the
  business, `#features` what the product is made of. The hero's second link
  goes to pricing: the gateway is the one product with a price. The six feature
  names are the gateway repo's own: check it before rewording one. German and
  English keep them in English, French translates. The second paragraph of `#web-ui` is the
  page's only observability claim and stays; the caption says the figures come
  from a demo instance.
- **`engine.html`** - `#models` opens on "any open model vLLM can serve". Its
  mono footnote is load-bearing: the hosted providers (three Swiss, Mistral,
  Hetzner and PeakPrivacy in the EU, Anthropic, OpenAI and Google in the USA,
  DeepSeek in China, all in `models.html`) run on their own infrastructure, are
  blocked by default and are opened per team and data class. It carries the month it was
  checked: update the stamp when the sentence changes, and the sentence when a
  provider comes or goes. The models column of `gateway.html#architecture` says the same.
- **`chat.html`** - Short, because the docs carry the detail. No form; its
  four-question `#faq` is the last section.
- **`agents.html`** - The facts are the keera-agents repo's README and
  `docs.keera.ch/use/agents/`: check them before adding a claim. `#how` is the page's one diagram, `.fleet`:
  one column from the top down - where work comes from, the agent in its
  sandbox, Keera Gateway, the models - with the agent's box in the accent and
  the services it works in branching off it, files and code on one side, the
  rest on the other (below 860px they fork under it, the accent line running
  between them). Grey lines where work arrives or a service is reached, accent
  lines where model calls travel. The service names follow `#features` and
  stay the same in every language. Keep it that simple. It runs top to bottom, deliberately not a `.flow`, so it does
  not repeat the gateway's picture. `#features` is where work comes from and
  the services it works in, `#security` why an agent is no loophole, its
  sandbox among the reasons, then `#workspaces` the engineers' machines with a
  coding agent: the safety question comes right after what agents do. The sandbox fact says where: a Swiss cloud
  provider, shared or on an instance of the customer's own, or the customer's
  existing Kubernetes cluster - the three plans of `pricing.html`, each of
  which includes Agents - with one sandboxed container or micro VM per agent.
  `privacy.html#agents` names the same three places.
- **`sovereignty.html`** - The argument is the gateway's; the engine is one
  backend behind it. The last column of `.layer-table` is in the accent because
  those cells are the argument. `#infrastructure` names no partner in its prose;
  the wordmarks do, so a new partner is one `<li>` in `.partners`. It claims
  only that the partners are Swiss and run data centres, GPUs and inference.
- **`pricing.html`** - Gateway only; Keera Engine has no price anywhere on the
  site. Three plans, in the order of `index.html#deploy`: Swiss Cloud (no base
  fee, a shared instance, model usage only), Dedicated (CHF 890 a month),
  Enterprise (on request, on the customer's infrastructure). Prices are per
  organisation and monthly; there is no yearly contract. Swiss Cloud alone is `.plan--start`, and its button and
  the hero's go to `gateway.keera.ch`; the other two go to `#contact`. In
  `.plan-table` a value several plans share is repeated in each column, never
  spanned. Plan names stay English in German and English; French says _Swiss
  Cloud_, _Dédié_, _Enterprise_. Numbers follow the language - `1’000`, `1,000`,
  `1&#x202F;000` - and the JSON-LD writes `1000`.
- **`models.html`** - The data is the gateway's. Regenerate the tables from
  `internal/catalog/providers.go` and the marks from `providerMarks` in
  `internal/webui/assets/ui.js` in the gateway repo, all three languages at
  once; never retype them. Prices are CHF exactly as the gateway bills, per
  million tokens or, for a transcription model, per minute of audio (the input
  cell carries its `CHF/min` unit, output is `–`): never round, convert or
  discount. The Swiss providers come first (stepping stone, Infomaniak), then
  PeakPrivacy, whose one band sits between Switzerland and the EU and takes
  each row's location from the model's `Location`, then Mistral and Hetzner in
  the EU, then Anthropic, OpenAI and Google in the USA, then DeepSeek in China. Phoeniqs and
  CSCS are in the gateway's catalogue but held off the page for now: drop their
  bands when regenerating, and the counts with them. A provider the gateway
  marks `CachedInput` gets the cached-input column and its note. Rows keep the
  gateway's order and use its `DisplayName`. A starred row costs more for long
  prompts, and every starred row in one table must share the note's threshold
  and factor. A context window in round thousands is written in thousands, any
  other multiple of 1,024 in k of 1,024 (131,072 is `128k`), a million or more
  in `M`.
- **`sustainability.html`** - Swiss hosting is a fact here, not the argument.
  The refusal of a climate-neutral claim survives every rewrite, here and in the
  story.
- **The legal pages** (`imprint`, `terms`, `privacy`) - The site's own pages in
  all three languages, linked from the footer only, with no artwork and no
  _Start for free_ button. Change the `Stand` / `Last updated` / `Version du`
  date with the text. The imprint mirrors `bespinian.io/de/imprint` plus the UID
  (_IDE_ in French).

## Change together

- **A price**: the plan cards, `.plan-table`, the pricing description and
  JSON-LD (Dedicated's `MON` specification), `llms.txt`, the Swiss
  Cloud line of `index.html#deploy`, and the payment band of `terms.html`.
- **A page description**: `<meta name="description">`, the JSON-LD and
  `llms.txt` share one string.
- **An FAQ**: the `FAQPage` node mirrors the prose on `gateway.html`,
  `engine.html`, `agents.html` and `chat.html` (their `#faq`) and
  `sovereignty.html` (its three question cards); regenerate it from the
  markup.
- **A feature name**: the gateway's six `#features` `<h3>`s are its
  `featureList`; the engine's `featureList` restates its four `#what` layers,
  and the agents' its four `#features` `<h3>`s.
- **Comic copy**: a re-render of the artwork in three languages, plus the
  transcript.
- **The IndexNow key file** and the deploy step that names it; **`CNAME`** and
  the custom domain under Settings -> Pages.

## Languages

German (`de-CH`, Swiss spelling: `ss`, never `ß`) at the root, English (`en`)
under `en/`, French (`fr`) under `fr/`, all with the same English filenames.
Between copies only the prose differs, plus `../assets/...` and the switcher
links. Every page carries a DE/FR/EN switcher, always in that order with the
current language unlinked, and `hreflang` links for `de`, `fr`, `en` and
`x-default` (the German page).

`language.js` negotiates the entry point on the German home page only: `fr` goes
to `/fr/`, `de` or `gsw` stays, anything else goes to `/en/`. No language, a
referrer from this site, or a second arrival in the session never redirects. A
crawler (`navigator.webdriver`, or a user agent matching `bot`, `crawl`,
`spider`, `slurp`, `google`, `headless`) never redirects either, or it would
index `/en/` in place of the German root; keep that guard ahead of the language
check.

French puts `&nbsp;` before `:`, `;`, `?`, `!` and inside `«&nbsp;…&nbsp;»`. The
description and the JSON-LD share one string and a `<script>` decodes no
entities, so there it is a literal U+00A0. Keep these French terms stable:
_souveraineté_, _durabilité_, _poids ouverts_, _codage agentique_, _dépôt_,
_tenant_, _masquage_, _groupe_ (Omnivor), and _nLPD_ for revDSG.

## Header and footer

The header: wordmark, the nav, the switcher, and the login to
`gateway.keera.ch`. The nav is Gateway, Agents, Chat, Inference, Models,
Pricing, _Docs_, and an _About_ `details.nav-group` holding Sovereignty,
Sustainability and the story. The nav names the products without the brand
(_Gateway_, _Inference_ / _Inférence_, _Agents_, _Chat_); everywhere else says
_Keera Gateway_, _Keera Engine_, _Keera Agents_, _Keera Chat_. The login is the
header's one button - no other CTA, no Contact link. It is in the markup twice,
`a.header-login` and the phone menu's `a.nav-login`, and exactly one is visible.

The phone menu is a hidden `.site-menu-state` checkbox and a `<label>`, so it
needs no JavaScript. The checkbox must be the `<nav>`'s preceding sibling, which
is why the switcher comes first in the DOM and `order` sets the visual order. It
is not a `<details>` because the same nav renders inline on wide screens.
The label's localised accessible name is a `.visually-hidden` span.

The footer is one line of prose, four labelled groups - Products, About Keera,
Resources, Legal - and `© 2026 bespinian · Bern`. A new page or profile goes
into one of the four groups; no fifth group, no loose link.

## Icons and logos

Eight line glyphs per language, twelve placements: inline `<svg class="icon">`,
24 viewBox, `stroke="currentColor"`, `aria-hidden`. The gateway (an arrow
through a gate), the engine (a chip), the agents (a robot head) and the chat (a
bubble) on their home card and their hero; cloud, rack and building on
`index.html#deploy`; the leaf in the `#partners` heading on the sustainability
pages, which takes its green from the theme. Nothing else gets an icon.

The Keera and Omnivor marks in `sustainability.html#omnivor` are a K open around
a square and an O sealed around it. The shapes must carry the contrast alone,
since red against green is the pair colour blindness flattens.

Partner wordmarks and customer logos are inline SVG with their brand fills,
`role="img"` and an `aria-label`, inside a link to the company. Their masters
are in `../artwork/`: crop the page copy to its path bounds and round to two
decimals. A dark-scheme rule turns partner paths to `--ink`. A logo, or part of
one, drawn white or black for a single ground carries `.partner--ink` or
`.customer-ink` and takes `--ink` in both schemes; nine also swaps its plate
(`.partner-plate`) and helmet (`.partner-cut`).

The provider marks on `models.html` are the gateway's `providerMarks`, filled
with `currentColor`, `aria-hidden`, beside the band's heading; marks flagged
`wide` get `.provider-mark--wide`. Phoeniqs is the only one, so while it is off
the page the rule is unused: keep it.

The `#partners` `<h2>` is the one heading that is a direct child of `.wrap`, so
it holds a line with the leaf. Do not move another heading out to match.

## Keera's story

`story.html` tells it in four acts, one rendered comic page each, 24 panels: I
the gift (01-05), II the quiet invasion (06-12), III what it doesn't pay for
(13-17), IV the gate (18-24). The home pages carry a teaser.

- **Keera is the protagonist**, there from the first panel. **Cache**, her cat,
  is male in every language (_un chat_) and _is_ the audit trail: he stares at
  the wall in 05, and Keera builds him a ledger in 22. **Omnivor is a company**,
  never a body - only its brand, colours and buildings. _Der Konzern_ (_er_),
  _un groupe_ (_il_), _it_. The footnote saying it is invented appears on the
  story, the home teaser and the sustainability page.
- Act IV pays off earlier panels by number in its captions (19 answers 12, 21
  recalls 05, 23 recalls 16), and 24 returns to 01-02 with _Dienstagmorgen_.
  Renumbering a panel means fixing those.
- The words are drawn into the artwork, `keera-story-<lang>-page-<1-4>.webp`.
  Each act's `<figure class="comic">` carries an `<ol class="script">`
  transcript (`start` 1, 6, 13, 18) for screen readers and crawlers; `alt`
  describes the drawing, not the narration. Renders have drifted before -
  dialect, flipped panels, old product names - so check a new page against the
  transcript panel by panel.
- The setting is an unnamed small city, not Bern.
- The home teaser stays a teaser: eyebrow, a headline that introduces _her_, one
  paragraph, a quiet button, the footnote, page 1 beside it.

## The FAQs

`#faq`, a list of `<details>`, is the last section before the form on
`gateway.html` (eight questions), `engine.html` (three) and `agents.html`
(four), and the last section of `chat.html` (four), nowhere else. Each
question names its product (_Does Keera Gateway add latency?_), because answer
engines quote it without the page.

The gateway's order is the argument: privacy, security and the AI Act first,
then the comparison and Claude Code, then latency, footprint and cloud-native.
The engine's: where the data goes, whether open models are good enough, how it
sits behind the gateway. The agents': what is kept, what an agent can reach, how
it sits on the gateway, how it differs from Hermes Agent and OpenClaw. The
chat's: where the chats are kept, which models it offers, what it costs -
nothing beyond model usage, and no figure - and how it differs from LibreChat.
Those two comparisons are the only answers that name another product; they
grant what it does well and never call Keera's own code open source. Do not
soften:

- the prompt answer: content is never stored, the request is (see Positioning);
- the AI Act answer: the gateway supplies evidence, not a certificate;
- the latency answer: the microsecond figure excludes Smart Filters and Smart
  Routers, which call a small model;
- the differentiator answer: it concedes that routing is free as open source,
  names no competitor, and never calls the gateway open source;
- the open-weight answer: the large proprietary models still lead on the hardest
  reasoning; the claim is choice, not victory.

## The stylesheet

`keera.css` runs: four `@font-face` rules, the tokens, base elements,
components.

- **Tokens**: thirteen colours on `:root`, each a `light-dark(light, dark)`
  pair, so the dark scheme needs no block of its own; `.theme-leaf`'s hover is
  the one other pair. `@media print` sets `color-scheme: light`, so paper takes
  the light halves, and only darkens `--muted` and `--line`. The one dark-scheme
  media query left is the partner wordmarks', screen only. `--omnivor` colours
  only the Omnivor mark, `--leaf` only `.theme-leaf`.
- **Contrast**: text on ground at least 5.5:1 in light and 6.7:1 in dark, button
  ink on the accent 6.5:1 / 8:1. Recheck after retuning a colour; `--muted`,
  `--accent` and `--leaf` have the least headroom.
- **Bands** alternate white and grey (`.band--alt`) down every page.
  `.card--quiet` is filled with `--surface`, so it only reads on a white band;
  `index.html#deploy` stays white and the home alternation is built around it.
- **Diagrams** are HTML and CSS so they reflow and read in order. `.sprawl`'s
  crossing paths are the one SVG, because the crossing is the argument, and the
  figure is hidden below 700px.
- **Grids** use `repeat(auto-fit, minmax(min(100%, Npx), 1fr))`; `.partners`
  alone uses `auto-fill`.
- **Breakpoints**, all of them: 1100px (the nav takes its own row), 860px (the
  flow turns into a column), 780px (splits stack), 700px (hamburger, the
  screenshot scrolls, the sprawl goes), 620px (the stack labels, `.facts--four`
  stack; the plan and model tables become one block
  per row). That restyle strips table semantics, so those tables spell out ARIA
  roles on every element.
- Inputs stay at 16px or more, or iOS Safari zooms.

## Contact form

The site's one call to action is the hero's filled _Start for free_ button
(_Kostenlos starten_, _Commencer gratuitement_) to `gateway.keera.ch` - at the
foot of the story, absent on the legal pages. The form is for everything else:
questions, comments, quotes.

It is `#contact` on the home, gateway, engine, agents and pricing pages, posting
to Formspree (`formspree.io/f/xvkobjyb`). Formspree mails the field names as
they are, so they are localised, except `email` and `message`. Interest is a
checkbox group for the four products in nav order, the page's own one checked
(the gateway on pricing, none on the home page); "at least one product" is the
only rule the script checks. `contact-form.js` submits with `fetch`, reads its
messages from `data-cf-*` attributes, and calls `gtag_report_conversion()` only
when Formspree accepts.

## Assets

- **Speculation rules**: one `<script type="speculationrules">` in every content
  head, just before `google-tag.js`, prefetches a same-site page once the
  visitor hovers or presses its link, so the click lands instantly. Prefetch
  only, never prerender: a prerendered page would run its Google tags for a
  page nobody opened. Keep the block identical everywhere; `404.html` has none.
- **`google-tag.js`** (Google Ads `AW-18327942303` and the Google Tag Manager
  container `GTM-KLJMRV64`, which runs Google Analytics) loads `defer`, last in
  the head, on every content page because an ad can land anywhere. It fetches
  gtag.js and gtm.js itself on `load`, after the paint; do not put a markup tag
  back. Its tags set the site's only cookies and have no consent gate, by
  decision.
- **`language.js`** loads without `defer`, ahead of the stylesheet, so the
  redirect happens before the page paints.
- **Fonts**: JetBrains Mono and Space Grotesk, variable, `latin` and
  `latin-ext`. Every head preloads the two `latin` cuts, with `crossorigin` or
  the preload is wasted.
- **Images**: masters in `../artwork/`. Encode with
  `magick <src> -resize <w>x\> -strip tmp.png && cwebp -q 82 -alpha_q 90 -m 6`;
  comic pages with `cwebp -q 82 -m 6 -sharp_yuv`, screenshots with
  `cwebp -q 92`. `width`/`height` come from the file, plus `alt` and
  `decoding="async"`; heroes get `fetchpriority="high"` and no preload (the
  `<img>` sits in the first few kilobytes of HTML, so the browser finds it as
  early), everything else `loading="lazy"`. `.hero-art` images
  also ship at `-400` and `-640` widths in `srcset`, with a `sizes` derived from
  the `.hero--split` grid - change the grid and every hero's `sizes` changes.
  The deploy mirrors the whole folder, so leave no unused files in it.
- **The live map screenshot** on the gateway page is a `<picture>`, dark only;
  below 700px its narrow capture is held at 700px and scrolls sideways, or the
  text would shrink to 5px. A new shot means re-reading the two paragraphs
  beside it.

## Metadata

Every content page has a `<title>`, description, canonical, `hreflang`, icons,
Open Graph tags, `twitter:card` (the only Twitter tag) and a JSON-LD `@graph`.

- Titles are written for search - what the page is and where, in the words
  people search with (LLM gateway, KI-Gateway, passerelle LLM) - and the `<h1>`
  for the reader. Keep titles under about 65 characters and descriptions between
  100 and 160.
- The product ledes open with a definition (_Keera Gateway is a Swiss LLM
  gateway._), and headings name their subject (_How Keera Gateway works_),
  because a passage gets quoted without its page.
- Metadata URLs are absolute: `https://keera.ch/`, `/en/`, `/fr/` for the home
  pages and no `.html` elsewhere (`https://keera.ch/gateway`). Internal links
  match: `href="./"`, `href="gateway"`. Preview with `npx serve`, which resolves
  them.
- JSON-LD: `Organization` and `WebSite` on the home pages, `BreadcrumbList`
  elsewhere, `SoftwareApplication` on the product pages and pricing (offers
  only), `FAQPage` where there are FAQs. The product nodes keep one `@id` across
  languages, `https://keera.ch/#gateway`, `#engine` and `#agents`. The
  Organization's `sameAs` lists `linkedin.com/showcase/keera-ai` and
  `youtube.com/@keera-ai`, the same profiles as the footer's Resources; add a
  profile only once it is real.
- Each page has its own 1200×630 Open Graph image, `keera-og-<page>.jpg`, on the
  navy of `keera-og-image.jpg`, which the home pages use. Pricing and the model
  catalogue borrow the gateway's; the legal pages borrow the home pages'.

## Root files

- **`sitemap.xml`** lists the thirty-nine content URLs with alternates and a
  `<lastmod>`. Touch a page's `<lastmod>` only when its own content changes, not
  for shared header, footer or form edits. No `<changefreq>`, no `<priority>`,
  no `404.html`.
- **`llms.txt`** is Markdown: H1, blockquote, `## Overview`, `## Products`,
  `## Background`, `## Optional`. English URLs only; the legal pages, the other
  home pages and the sitemap go under Optional; the GitHub repo (with its
  licence) and the docs follow the gateway under Products.
- **`404.html`** renders under whatever path was requested, so every URL in it
  is root-absolute (`/assets/...`). It is `noindex, follow`, with no canonical,
  `hreflang`, Open Graph, JSON-LD or scripts. Its three languages sit in the
  body, DE, FR, EN, each in a `<div lang>`; the chrome stays German.
