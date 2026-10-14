# INFO ID 2026 — Teacher-aligned learning roadmap

This revision contains **126 tasks**: 117 website implementation steps and 9 separate practice tasks drawn from the teacher's examples. It replaces the earlier 86-task draft. Existing GitHub issue numbers do not change. Tasks 001–015 keep their roadmap numbers; later tasks are expanded and reordered for beginners.

[Progress tracker #34](https://github.com/infoid26/Website/issues/34)

## Before starting

The teacher file references are paths inside **the teacher's copy**. They are not files that already exist in our website. Every task separately names **our files to edit or create**. Do not create a file from a later stage just because it exists in the teacher project.

Begin with our existing HTML/CSS/FAQ. Our first EJS template is created in **task 064**, and head.ejs is extracted in **task 066**. Earlier tasks use static HTML. Follow dependencies, not the presence of a file in the final archive. The order below is an order based on code prerequisites; the archive does not establish the teacher's exact lesson chronology.

Read our already implemented doctype/html/head/body, lang, charset, viewport, title, metadata, IDs/classes, basic menu and footer before the first task. Those existing pieces are learning prerequisites, not duplicate implementation issues. Reuse the current favicon, community links, .gitignore, node_modules exclusion and existing CI.

## Agreed subject mapping

| Teacher content | Class content |
|---|---|
| Product/cake | Subject |
| Ingredients | Concepts to learn |
| Price | Estimated study minutes |
| Calories | Pages to study |
| Weight | Chapters |
| Category | Subject domain |
| Product type | Semester |
| Product boolean | Availability of introductory material, using team-confirmed values |
| Image/date | Subject image/addition date |
| Saved basket IDs | Saved subject selection |

Use the subjects, concepts, notices, schedules and media supplied by the team. Clearly label practice values; the document does not invent official curriculum or exam content. New catalog schema names should be agreed and mapped to the teacher columns before implementation; existing variables and functions must not be renamed without agreement.

## How to use these tasks

1. Match the teacher's page and section structure. FAQ belongs only on the homepage; keep the separate subject overview, catalog, detail page and gallery roles that the teacher actually demonstrates.
2. Implement only the current step. Examples: do not copy the entire server before its dependencies exist; do not add a second menu when converting CSS to SCSS; do not duplicate the gallery when changing it to EJS.
3. Tasks marked **Practice in a separate local copy** cover supplied demonstrations/unused material. They do not add login, uploads, a calendar generator, MongoDB, QR generation or checkout to our site.
4. The teacher's mistakes are explained in the relevant steps: understand the source behavior first and correct the same feature when adapting it.
5. Each student performs the practice modification in the teacher project. One merged PR does not demonstrate that every student understands that code. These modifications are practice, not confirmed exam questions.
6. Click a numbered title to open its prefilled issue form. Review and click Create. A title linked to an existing issue opens that issue instead. Once a new issue exists, add its real reference to Roadmap #34 and change its action-link definition at the end of this wiki to the actual issue URL. No GitHub changes are made by copying this document locally.

## Learning stages

| Stage | Tasks | Count |
|---|---|---|
| HTML — existing static pages only | 001–015 | 15 |
| CSS — style the same static homepage | 016–050 | 35 |
| Browser JavaScript — events, theme and cookies | 051–058 | 8 |
| Node and EJS — introduce the server gradually | 059–071 | 13 |
| SCSS and Bootstrap — compile the existing styles | 072–080 | 9 |
| JSON errors — data, rendering and HTTP routes | 081–085 | 5 |
| JSON gallery and generated thumbnails | 086–091 | 6 |
| PostgreSQL — database, catalog and detail page | 092–107 | 16 |
| Catalog JavaScript — build each interaction separately | 108–120 | 13 |
| Remaining teacher examples — practice without new website features | 121–126 | 6 |

## Coverage of the supplied teacher project

These tasks cover the implemented pages, shared fragments, authored styles/scripts, server routes/helpers, JSON processing and SQL mechanisms in the supplied exemplu_cofetarie_19_oct copy, plus separate practice for its unused examples. The target is the same page/section structure and implemented functionality with the agreed class content. Generated files, duplicate copies and library internals are not separate features. The clickable class logo is the explicit requested addition. Source defects are studied and their corrections are stated in the relevant tasks; the target is not a byte-for-byte copy of those defects. This scope refers to this supplied project, not to unprovided later lessons or an unconfirmed exam syllabus. Task 120 includes the combined final implementation check; tasks 121–126 cover the remaining isolated examples.


## Task index

### HTML — existing static pages only

- [001. Organize static assets under the teacher's resource folders][roadmap-action-001]
- [002. Make the main logo link to the homepage][roadmap-action-002]
- [003. Build the welcome section using semantic headings][roadmap-action-003]
- [004. Build the class activities section with articles and text semantics][roadmap-action-004]
- [005. Add a subject overview with nested sections and lists][roadmap-action-005]
- [006. Represent the class schedule as an HTML table][roadmap-action-006]
- [007. Add dated class announcements with time elements][roadmap-action-007]
- [008. Move the existing FAQ into the homepage, matching the teacher's structure][roadmap-action-008]
- [009. Add presentation figures and a static gallery][roadmap-action-009]
- [010. Use picture and source for responsive presentation images][roadmap-action-010]
- [011. Add the local video example with alternate formats][roadmap-action-011]
- [012. Add bilingual timed video captions][roadmap-action-012]
- [013. Switch embedded study videos through a named iframe][roadmap-action-013]
- [014. Extend footer links with address and downloadable content][roadmap-action-014]
- [015. Complete the favicon family and web manifest][roadmap-action-015]

### CSS — style the same static homepage

- [016. Practice selectors, specificity and the CSS cascade][roadmap-action-016]
- [017. Separate shared, page-specific and responsive CSS][roadmap-action-017]
- [018. Apply the box model and relative text units][roadmap-action-018]
- [019. Define reusable CSS theme variables][roadmap-action-019]
- [020. Load fonts and style heading typography][roadmap-action-020]
- [021. Load the icon stylesheet used by the teacher][roadmap-action-021]
- [022. Layer a fixed background image and a gradient][roadmap-action-022]
- [023. Build the desktop homepage grid with named areas][roadmap-action-023]
- [024. Adapt the homepage grid at the medium breakpoint][roadmap-action-024]
- [025. Adapt the layout at the small breakpoint][roadmap-action-025]
- [026. Apply the teacher's decorative section border][roadmap-action-026]
- [027. Style nested overview sections with rounded borders and shadows][roadmap-action-027]
- [028. Style announcement dates with attribute and sibling selectors][roadmap-action-028]
- [029. Position the introductory text and picture using float][roadmap-action-029]
- [030. Fade the presentation image using nested gradient masks][roadmap-action-030]
- [031. Build the decorative separator with multiple repeating images][roadmap-action-031]
- [032. Build the wrapping subject strip inside the welcome section][roadmap-action-032]
- [033. Adapt the existing desktop menu to the teacher's sizing variables][roadmap-action-033]
- [034. Animate submenu opening with keyframes][roadmap-action-034]
- [035. Switch menu labels to icons at medium widths][roadmap-action-035]
- [036. Open and close the small-screen menu using a checkbox][roadmap-action-036]
- [037. Animate the small-screen menu opening][roadmap-action-037]
- [038. Create the back-to-top anchor and CSS triangle][roadmap-action-038]
- [039. Decorate the back-to-top control with a pseudo-element][roadmap-action-039]
- [040. Style the named iframe tabs using flex and gradients][roadmap-action-040]
- [041. Lay out the static gallery with grid][roadmap-action-041]
- [042. Number gallery captions with CSS counters][roadmap-action-042]
- [043. Style the native homepage FAQ summaries and answers][roadmap-action-043]
- [044. Generate the FAQ question numbers with CSS][roadmap-action-044]
- [045. Rotate the FAQ marker when a question opens][roadmap-action-045]
- [046. Style the existing schedule table][roadmap-action-046]
- [047. Generate schedule row codes with counters and nth-child][roadmap-action-047]
- [048. Position the local video inside its decorative wrapper][roadmap-action-048]
- [049. Add the video transformations, clipping and shadow][roadmap-action-049]
- [050. Style video captions with cue selectors][roadmap-action-050]

### Browser JavaScript — events, theme and cookies

- [051. Read the teacher's event handlers and practice basic DOM operations][roadmap-action-051]
- [052. Switch light and dark themes through a button event][roadmap-action-052]
- [053. Persist and restore the theme with localStorage][roadmap-action-053]
- [054. Create an expiring cookie with Date and document.cookie][roadmap-action-054]
- [055. Read a named cookie from the cookie string][roadmap-action-055]
- [056. Delete a cookie by expiring it][roadmap-action-056]
- [057. Hide the school-project banner when its button is clicked][roadmap-action-057]
- [058. Restore banner acceptance on the next page load][roadmap-action-058]

### Node and EJS — introduce the server gradually

- [059. Create the Node package and understand dependency installation][roadmap-action-059]
- [060. Start Express and serve the existing homepage][roadmap-action-060]
- [061. Serve static resources and the favicon through Express][roadmap-action-061]
- [062. Use __dirname, cwd and path helpers for server configuration][roadmap-action-062]
- [063. Create the server's required folders only when missing][roadmap-action-063]
- [064. Configure EJS and render a first template][roadmap-action-064]
- [065. Complete the HTML-to-EJS homepage migration][roadmap-action-065]
- [066. Extract the shared head fragment][roadmap-action-066]
- [067. Extract the shared navigation and header fragment][roadmap-action-067]
- [068. Extract the shared footer fragment][roadmap-action-068]
- [069. Pass locals to a simple secondary page][roadmap-action-069]
- [070. Serve the homepage through the teacher's URL aliases][roadmap-action-070]
- [071. Introduce the generic named-wildcard page route][roadmap-action-071]

### SCSS and Bootstrap — compile the existing styles

- [072. Resolve SCSS input and CSS output paths][roadmap-action-072]
- [073. Compile one SCSS source into CSS][roadmap-action-073]
- [074. Back up existing CSS before recompiling][roadmap-action-074]
- [075. Compile the SCSS sources when the server starts][roadmap-action-075]
- [076. Watch SCSS changes and recompile the changed source][roadmap-action-076]
- [077. Express the existing menu styles with SCSS nesting][roadmap-action-077]
- [078. Study SCSS placeholders and extend in the small example][roadmap-action-078]
- [079. Customize Bootstrap colors with Sass @use with][roadmap-action-079]
- [080. Load the customized Bootstrap and use its button example][roadmap-action-080]

### JSON errors — data, rendering and HTTP routes

- [081. Read and parse the error definitions][roadmap-action-081]
- [082. Compose the default and per-error image paths][roadmap-action-082]
- [083. Select an error definition with defaults and overrides][roadmap-action-083]
- [084. Render the shared error template][roadmap-action-084]
- [085. Handle invalid template requests and missing pages][roadmap-action-085]

### JSON gallery and generated thumbnails

- [086. Load the gallery filename, caption and month metadata][roadmap-action-086]
- [087. Build original-image paths and the thumbnail directory][roadmap-action-087]
- [088. Resize one gallery image to a WebP thumbnail][roadmap-action-088]
- [089. Generate all thumbnails and attach their browser URLs][roadmap-action-089]
- [090. Generate the existing gallery figures with an EJS loop][roadmap-action-090]
- [091. Filter gallery records by the current month][roadmap-action-091]

### PostgreSQL — database, catalog and detail page

- [092. Create the local PostgreSQL study database][roadmap-action-092]
- [093. Create the database application role and required grants][roadmap-action-093]
- [094. Define subject domains and semesters as PostgreSQL enums][roadmap-action-094]
- [095. Create the catalog table and its core constraints][roadmap-action-095]
- [096. Add concept arrays, boolean metadata and addition timestamps][roadmap-action-096]
- [097. Insert representative subject records][roadmap-action-097]
- [098. Query and inspect the inserted data in PostgreSQL][roadmap-action-098]
- [099. Connect Node to PostgreSQL with pg.Client][roadmap-action-099]
- [100. Query the subject rows from a catalog route][roadmap-action-100]
- [101. Render subject cards from the returned catalog rows][roadmap-action-101]
- [102. Read enum values to populate catalog options][roadmap-action-102]
- [103. Filter catalog routes by semester query parameters][roadmap-action-103]
- [104. Read a subject ID from a path parameter][roadmap-action-104]
- [105. Render the complete subject detail template][roadmap-action-105]
- [106. Style catalog cards and selection controls][roadmap-action-106]
- [107. Style the subject detail page and alternating rows][roadmap-action-107]

### Catalog JavaScript — build each interaction separately

- [108. Build the catalog filter controls without filtering logic yet][roadmap-action-108]
- [109. Display the range value when it changes][roadmap-action-109]
- [110. Filter subject names by normalized prefix][roadmap-action-110]
- [111. Read radio intervals and filter numeric page counts][roadmap-action-111]
- [112. Filter subjects by the minimum study-minute value][roadmap-action-112]
- [113. Add domain matching and combine all filter predicates][roadmap-action-113]
- [114. Reset all filter controls and restore catalog visibility][roadmap-action-114]
- [115. Sort existing subject cards by study minutes][roadmap-action-115]
- [116. Break sort ties by name and support descending order][roadmap-action-116]
- [117. Handle Alt+C and sum the visible subjects][roadmap-action-117]
- [118. Insert one temporary total and remove it with a timer][roadmap-action-118]
- [119. Save selected subject IDs in localStorage][roadmap-action-119]
- [120. Restore selected checkboxes and tolerate absent IDs][roadmap-action-120]

### Remaining teacher examples — practice without new website features

- [121. Study the unconnected calendar stylesheet with a small isolated fixture][roadmap-action-121]
- [122. Compare the teacher's alternative CSS layout][roadmap-action-122]
- [123. Practice the delayed heading animation in the alternate CSS][roadmap-action-123]
- [124. Study the unused ingredient JSON as grouped and indexed concept data][roadmap-action-124]
- [125. Read the supplied roles and user-table schema][roadmap-action-125]
- [126. Read the access-log table and its foreign-key relationship][roadmap-action-126]

## Complete issue descriptions

<a id="issue-001"></a>

### [001. Organize static assets under the teacher's resource folders][roadmap-action-001]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit existing index.html and faq.html; move existing css/, js/ and images/ into resurse/.

**Prerequisites:** The existing class website and a personal local copy of the teacher project.

**Steps**

1. Locate index.html, faq.html, css/, js/ and images/ in our current website. Open both pages before moving anything and record which files each page loads.
2. Move the existing asset folders into resurse/css, resurse/js and resurse/imagini. Keep filenames, variable names and function names; do not create EJS files. Keep orar.pdf where it is unless its move is explicitly included in this PR.
3. Update href and src paths in index.html and faq.html. Also check url(...) references inside moved CSS; image paths there are relative to the stylesheet.
4. Open both pages over the same kind of preview you used before the move and check styles, favicon, images and FAQ search. Fix missing asset requests.

**Acceptance criteria**

- [ ] The two current pages retain their behavior and every moved asset resolves. No views/, head.ejs, Express server or database is needed.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one relative asset path, inspect the failed request, then restore it.

---

<a id="issue-002"></a>

### [002. Make the main logo link to the homepage][roadmap-action-002]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html and the current faq.html header; reuse the existing logo.

**Prerequisites:** [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Wrap the existing main logo in a homepage anchor in the site header. This is the user's explicit addition; the teacher's header does not implement a clickable logo.

**Acceptance criteria**

- [ ] The logo links to the homepage; once secondary pages exist, clicking it there returns to the homepage. After EJS migration, the shared header owns this link.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain the difference between href, src and alt; change the destination and restore it.

---

<a id="issue-003"></a>

### [003. Build the welcome section using semantic headings][roadmap-action-003]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html only: create the welcome section inside its existing main.

**Prerequisites:** [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Replace the homepage construction placeholder with one welcome section, using hgroup, h2, a subtitle and introductory paragraphs. Retain the existing page h1.

**Acceptance criteria**

- [ ] The heading hierarchy follows the teacher's welcome example and the content describes our class without fabricated institutional claims.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the subtitle and explain the role of h1, h2, hgroup and p.

---

<a id="issue-004"></a>

### [004. Build the class activities section with articles and text semantics][roadmap-action-004]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html: add article elements inside the class-activities section.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Adapt the teacher's promotions articles into class study activities or opportunities supplied by the team. Use article, h3, ordered lists, b/strong, i with lang, abbr with title, and s/ins only where their meaning is justified.

**Acceptance criteria**

- [ ] Each article has a heading; a genuine correction can demonstrate s/ins. No invented dates, discounts, scholarships or official facts are published.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain the semantic differences between b/strong and s/ins; modify one list and abbreviation.

---

<a id="issue-005"></a>

### [005. Add a subject overview with nested sections and lists][roadmap-action-005]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html: add a short nested subject overview; the database catalog comes later.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Adapt the homepage product overview into a short overview of subjects and concepts. Use nested sections, h3 and unordered lists. This is an overview, distinct from the later full database catalog, as in the teacher's homepage and products page.

**Acceptance criteria**

- [ ] The overview groups team-confirmed content and does not duplicate the complete catalog or the FAQ.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add a concept to one subject list and explain nested headings.

---

<a id="issue-006"></a>

### [006. Represent the class schedule as an HTML table][roadmap-action-006]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html: add the class schedule table; reuse the existing orar.pdf link.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Use the teacher's thead/tbody, th/td, br and rowspan structure to show a team-confirmed class schedule. Keep the existing PDF link. Choose merged cells that reflect the real schedule.

**Acceptance criteria**

- [ ] The table is readable before styling, row spans align correctly, and schedule entries are supplied or verified by the team.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change a rowspan and repair the resulting row alignment.

---

<a id="issue-007"></a>

### [007. Add dated class announcements with time elements][roadmap-action-007]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html: add the dated announcements section.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Adapt the announcements section into class notices. Use time with machine-readable datetime, strong and adjacent span elements as in the example.

**Acceptance criteria**

- [ ] Dates and notice text come from the team; the markup supports the teacher's later date attribute selectors.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change a datetime independently of visible text and explain why both must agree.

---

<a id="issue-008"></a>

### [008. Move the existing FAQ into the homepage, matching the teacher's structure][roadmap-action-008]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html; transfer content from faq.html; remove the obsolete dedicated page and its unused search script after transfer.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Read only the index-intrebari section of the teacher's index.html: it contains native details/summary questions in the homepage.
2. Move agreed questions and answers from our faq.html into one section with id index-intrebari in index.html. Preserve native open/close behavior.
3. Replace the separate FAQ destination in the navigation with the homepage section anchor. Remove the FAQ search panel, category controls, sidebar and faq.js inclusion from the target page, since the teacher does not implement them.
4. After all intended FAQ content is transferred and links are updated, remove the obsolete standalone faq.html and unused FAQ-only search script. Do not rename reused functions as a substitute for removing unused features.

**Acceptance criteria**

- [ ] Questions appear exactly once, on index.html, and work without a custom FAQ script. A FAQ anchor scrolls to them.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one details/summary pair inside index-intrebari and change its answer; explain why no separate page or JavaScript handler is required.

---

<a id="issue-009"></a>

### [009. Add presentation figures and a static gallery][roadmap-action-009]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html; add supplied presentation and gallery images under resurse/imagini/.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Use figure, img and figcaption for presentation images and one static gallery. The teacher has three explicitly placed figures plus a fourth unassigned figure in the current version; study that distinction. Use supplied class-related images.

**Acceptance criteria**

- [ ] Each meaningful image has suitable alt text and a caption. The presentation and gallery reuse images only when intentional; no second gallery page is created.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change a caption and explain why the fourth figure does not have a named grid area.

---

<a id="issue-010"></a>

### [010. Use picture and source for responsive presentation images][roadmap-action-010]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit the presentation picture in index.html; add its actual image variants under resurse/imagini/.

**Prerequisites:** [009. Add presentation figures and a static gallery](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-009).

**Steps**

1. Create suitable versions of one supplied presentation image. Add picture with ordered source elements and the teacher's 700px and 1200px media conditions, followed by an img fallback.

**Acceptance criteria**

- [ ] Narrow, medium and wide viewports select the expected source; fallback alt text remains meaningful.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Swap source order, observe which rule wins, then restore it.

---

<a id="issue-011"></a>

### [011. Add the local video example with alternate formats][roadmap-action-011]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html; add the supplied clip and available formats under resurse/video/.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Use a team-supplied presentation or study clip to reproduce video, multiple source formats, playsinline, autoplay, loop and muted. Keep the markup separate from the later video decoration styles.

**Acceptance criteria**

- [ ] Available formats load; the muted loop behaves as intended in a browser that permits autoplay. The media type matches the actual file format.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain why muted matters for autoplay and change loop behavior.

---

<a id="issue-012"></a>

### [012. Add bilingual timed video captions][roadmap-action-012]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`; `resurse/video/tracks/captions-ciocolata.vtt`; `resurse/video/tracks/captions-ciocolata-en.vtt`.

**Our files for this step:** Create captions for the supplied clip under resurse/video/tracks/ and connect them in index.html.

**Prerequisites:** [011. Add the local video example with alternate formats](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-011).

**Steps**

1. Write Romanian and English WebVTT captions for the chosen clip and connect them through track, kind, srclang, label and default. Study the embedded caption data URLs in the teacher's EJS page as an alternate representation.
2. Compare the Romanian cue setting line:0 with the English track. Change cue placement in the personal teacher copy, and inspect how the same captions are represented as external WebVTT and embedded data URLs.

**Acceptance criteria**

- [ ] Both tracks have valid timings and can be enabled during a temporary controls-enabled browser check. Avoid copying the teacher's image/png MIME label for WebVTT data.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Move one cue boundary and explain the relationship between track and a VTT file.

---

<a id="issue-013"></a>

### [013. Switch embedded study videos through a named iframe][roadmap-action-013]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html: add one named iframe and its study-video links.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. Adapt the recipe links into team-selected study video links. Use one iframe with a name and multiple anchors whose target matches it; preserve the teacher's mechanism without JavaScript.

**Acceptance criteria**

- [ ] Each link changes the same embedded player; no extra video page or player is added.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change an anchor target and explain why it no longer updates the iframe.

---

<a id="issue-014"></a>

### [014. Extend footer links with address and downloadable content][roadmap-action-014]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit the footer of index.html; reuse community links, copyright and the approved downloadable asset.

**Prerequisites:** [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Retain our existing community links and copyright. Add a legitimate contact address/mailto or tel link where the team supplies one, and a same-origin download example using our existing schedule or an approved asset. Study the teacher's character entities.

**Acceptance criteria**

- [ ] The footer uses address appropriately; download has a meaningful filename; no fictitious email or phone is published. Correct tel syntax rather than copying the teacher's bare phone href.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the download filename; explain mailto, tel, download, &lt; and &copy;.

---

<a id="issue-015"></a>

### [015. Complete the favicon family and web manifest][roadmap-action-015]

**Type:** Website implementation.

**Stage:** HTML — existing static pages only.

**Teacher files — references only:** `index.html`; `resurse/imagini/favicon/site.webmanifest`.

**Our files for this step:** Edit index.html head; add the available favicon family and site.webmanifest under resurse/imagini/favicon/.

**Prerequisites:** [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Extend the already completed favicon issue #12 with the teacher's PNG/SVG/ICO links, apple-touch-icon and manifest where generated formats are available. Set our site's name and matching icon paths.
2. Read manifest name, short_name, icon sizes/type/purpose, theme_color, background_color and display. Explain these actual fields without adding a service worker or offline feature.

**Acceptance criteria**

- [ ] Existing favicon work is reused; every declared format exists and manifest paths resolve. A manifest does not imply an offline application.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one manifest icon path and locate the resulting failed request.

---

<a id="issue-016"></a>

### [016. Practice selectors, specificity and the CSS cascade][roadmap-action-016]

**Type:** Practice in a separate local copy.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`.

**Our files for this step:** Practice in a copy of index.html and our existing stylesheet; no new page or component.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. In a separate copy, inspect the teacher's commented h1, #t and !important examples in index.html and its loaded general.css. Identify selector, property and value.
2. Use the existing homepage heading to compare type, class and ID selectors, inheritance and two rules of equal specificity. Keep this a practice modification of the same heading.
3. Explain which declaration wins before viewing the result, including the difference between inline styles, linked CSS, source order and !important. Apply the intended heading rule to our existing stylesheet without blanket !important overrides.

**Acceptance criteria**

- [ ] The learner can identify the winning declaration and show its source in browser developer tools.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Create two conflicting declarations for the same heading, predict the winner using specificity/source order, then toggle an inline declaration and !important in the personal copy.

---

<a id="issue-017"></a>

### [017. Separate shared, page-specific and responsive CSS][roadmap-action-017]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`.

**Our files for this step:** Edit index.html and resurse/css/style.css; create or reuse component stylesheets for nav, orar, faq, galerie-statica and video.

**Prerequisites:** [016. Practice selectors, specificity and the CSS cascade](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-016); [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Separate navigation, schedule, homepage FAQ, gallery and video styles following the teacher's stylesheet responsibilities. Preserve existing names where they are reused. Use CSS imports and linked responsive files as in the teacher's project; record load order before moving rules.

**Acceptance criteria**

- [ ] The homepage, including its FAQ section, renders correctly. No stylesheet is renamed solely to match the teacher; the folder roles and CSS cascade are understood.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Disable one import and identify the affected component; explain why later rules can override earlier ones.

---

<a id="issue-018"></a>

### [018. Apply the box model and relative text units][roadmap-action-018]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css and existing homepage wrappers.

**Prerequisites:** [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017).

**Steps**

1. Inspect the teacher's html font-size, h1 size in rem, body padding, minimum width and the commented #oarecare box example.
2. Apply margin, padding, border, width/min-width and box-sizing to our existing page wrappers. Calculate one total element width.
3. Use em and rem in a practice copy and change the root font size to explain which dimensions change. Keep the actual page values suitable for the same responsive structure.

**Acceptance criteria**

- [ ] Spacing is intentional and the author can explain the rendered width and the unit calculations.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain inheritance and rem versus em; calculate the rendered size of one element.

---

<a id="issue-019"></a>

### [019. Define reusable CSS theme variables][roadmap-action-019]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css.

**Prerequisites:** [018. Apply the box model and relative text units](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-018).

**Steps**

1. Find custom properties defined on body and how var(...) is used in the teacher's general.css.
2. Define the class site's repeated colors, outer padding and internal spacing as variables in its current global stylesheet. Reuse existing custom-property names where present.
3. Replace repeated literal values with those variables and explain inheritance into nested sections. Give the base text color a real value; do not copy the circular --cl-text:var(--cl-text) declaration.

**Acceptance criteria**

- [ ] Changing one variable updates all intended existing components without invalid computed values.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one inherited custom color on a wrapper and predict which descendants change; demonstrate and repair the circular text-color variable in the teacher copy.

---

<a id="issue-020"></a>

### [020. Load fonts and style heading typography][roadmap-action-020]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`.

**Our files for this step:** Edit index.html head and resurse/css/style.css.

**Prerequisites:** [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Inspect preconnect and Google Fonts links in the teacher's static index.html and font-family/weight/size/text-shadow in general.css.
2. Load the selected font in our static head and use a family that the link actually requests. Set the introductory text and heading typography using the same mechanisms.
3. Reproduce the heading's multiple text-shadow mechanism on the class title; inspect its fallback when the remote font is unavailable.
4. Inspect p.intro and its responsive text-align/text-align-last rules as part of the same typography component.

**Acceptance criteria**

- [ ] Fonts and fallback behavior are explained; font size/weight and layered text shadows are visible on existing headings.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Temporarily remove the font link and explain the fallback font.

---

<a id="issue-021"></a>

### [021. Load the icon stylesheet used by the teacher][roadmap-action-021]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`.

**Our files for this step:** Edit index.html head and its existing navigation.

**Prerequisites:** [020. Load fonts and style heading typography](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-020).

**Steps**

1. Find the Font Awesome stylesheet link and icon spans in the teacher's static menu.
2. Add that stylesheet mechanism to our static head and add the needed icon spans to the existing menu, retaining meaningful destinations.
3. Explain the difference between a CSS icon class and our existing img-based community links. Do not introduce another icon system.

**Acceptance criteria**

- [ ] A menu icon displays and the author can identify the resource that renders it.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Disable only the Font Awesome stylesheet and compare its menu icon with an ordinary img; restore the stylesheet.

---

<a id="issue-022"></a>

### [022. Layer a fixed background image and a gradient][roadmap-action-022]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css; use approved background assets already under resurse/imagini/.

**Prerequisites:** [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Adapt the teacher's multiple background-image layers, repeat, size, fixed attachment and translucent main background to approved class visuals.

**Acceptance criteria**

- [ ] The gradient and image are both visible and content remains readable; their layer order is explained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Reverse the background layers and change one gradient stop.

---

<a id="issue-023"></a>

### [023. Build the desktop homepage grid with named areas][roadmap-action-023]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`.

**Our files for this step:** Edit index.html and resurse/css/style.css: place the existing homepage sections in one grid wrapper.

**Prerequisites:** [004. Build the class activities section with articles and text semantics](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-004); [005. Add a subject overview with nested sections and lists](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-005); [006. Represent the class schedule as an HTML table](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-006); [007. Add dated class announcements with time elements](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-007); [008. Move the existing FAQ into the homepage, matching the teacher's structure](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-008); [009. Add presentation figures and a static gallery](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-009); [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Use three columns, grid-template-areas, grid-area and gaps for our homepage sections. Place the actual FAQ section in the index-intrebari named area, as in the teacher's homepage; do not substitute a link to a separate page. Account for the fourth figure's automatic placement.

**Acceptance criteria**

- [ ] Every included section has a deliberate position; no duplicated FAQ content is added. The author can map each child to the grid.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Move announcements by editing only the grid area map.

---

<a id="issue-024"></a>

### [024. Adapt the homepage grid at the medium breakpoint][roadmap-action-024]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general1000.css`.

**Our files for this step:** Create resurse/css/general1000.css and link it in index.html with the teacher's media condition.

**Prerequisites:** [023. Build the desktop homepage grid with named areas](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-023).

**Steps**

1. Add the teacher's 1000px responsive stylesheet mechanism: two columns, rearranged areas, reduced root font size and outer padding; include the circular presentation-image treatment.

**Acceptance criteria**

- [ ] At medium width the sections rearrange without changes to their HTML; the circular image styles apply only where intended.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Move the schedule row and explain why media-specific CSS wins.

---

<a id="issue-025"></a>

### [025. Adapt the layout at the small breakpoint][roadmap-action-025]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general700.css`; `resurse/css/galerie-statica-500.css`.

**Our files for this step:** Create resurse/css/general700.css and link it from index.html; adjust existing homepage responsive rules.

**Prerequisites:** [024. Adapt the homepage grid at the medium breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-024).

**Steps**

1. Create and link the teacher's 700px homepage stylesheet. Change the main section flow to block and adjust the root text size and spacing.
2. Keep the teacher's illustrated hiding of the decorated video/iframe area at the corresponding breakpoints. Check the existing FAQ as part of the same homepage.
3. Test just above/below 1000px and 700px and inspect the minimum page width. The gallery-specific 500px layout will be implemented with the gallery stylesheet in its own task.

**Acceptance criteria**

- [ ] The same homepage follows the teacher's medium/small layout mechanisms without a separate mobile page or duplicated FAQ.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one breakpoint and predict which styles now apply.

---

<a id="issue-026"></a>

### [026. Apply the teacher's decorative section border][roadmap-action-026]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css and reuse an approved decorative image.

**Prerequisites:** [023. Build the desktop homepage grid with named areas](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-023).

**Steps**

1. Inspect the section selector and border-image declaration in general.css.
2. Give our existing grid sections the corresponding ordinary border setup and an approved border image, using the teacher's slice/repeat mechanism.
3. Change the slice or repeat setting in a practice copy and identify the effect without changing the section content.

**Acceptance criteria**

- [ ] The section border demonstrates border-image and falls back to an ordinary border when appropriate.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Replace a border-image with a normal border and explain the difference.

---

<a id="issue-027"></a>

### [027. Style nested overview sections with rounded borders and shadows][roadmap-action-027]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css.

**Prerequisites:** [026. Apply the teacher's decorative section border](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-026); [005. Add a subject overview with nested sections and lists](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-005).

**Steps**

1. Inspect #produse section in the teacher's general.css.
2. Override the outer decorative border for nested subject-overview sections; add ordinary border, radius, spacing and box-shadow to those existing sections.
3. Check which selector applies to the outer section versus its nested sections.

**Acceptance criteria**

- [ ] The two section levels have the intended distinct styles without adding duplicate content.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change only the nested-section border override and explain why border-image must be disabled there.

---

<a id="issue-028"></a>

### [028. Style announcement dates with attribute and sibling selectors][roadmap-action-028]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css and inspect existing time/span markup in index.html.

**Prerequisites:** [007. Add dated class announcements with time elements](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-007); [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Apply datetime attribute substring selectors and adjacent-sibling selectors to selected announcement months. Use descendant and direct-child selectors where illustrated.

**Acceptance criteria**

- [ ] Only matching dates and their intended adjacent spans receive the styles. No JavaScript date filter is added.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change a datetime month and explain why the neighboring span changes color.

---

<a id="issue-029"></a>

### [029. Position the introductory text and picture using float][roadmap-action-029]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css and the existing introduction wrappers in index.html.

**Prerequisites:** [010. Use picture and source for responsive presentation images](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-010); [022. Layer a fixed background image and a gradient](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-022).

**Steps**

1. Inspect the teacher's announcement and picture wrappers with float:left/right and percentage widths.
2. Apply the corresponding floats and widths to our existing introduction and presentation image. Observe how text flows around the floated box.
3. Check the following separator and demonstrate why clear is needed. Keep the already built picture element.

**Acceptance criteria**

- [ ] The introduction flows around the picture and the author can explain float versus ordinary document flow.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Disable clear on the following separator and change one float width; explain the effect on document flow.

---

<a id="issue-030"></a>

### [030. Fade the presentation image using nested gradient masks][roadmap-action-030]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css and existing presentation wrappers.

**Prerequisites:** [029. Position the introductory text and picture using float](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-029).

**Steps**

1. Inspect #dv-prezentare and #dv-prezentare-1: the teacher uses two wrapper masks in different directions.
2. Add the same mask-image, mask-repeat and mask-size mechanisms to the existing presentation wrappers. Keep the floats from the preceding task.
3. Disable each mask separately in a practice copy to explain why both wrappers exist.

**Acceptance criteria**

- [ ] The same image fades at the intended edges; no second presentation image or section is added.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Disable the horizontal and vertical masks separately and compare which image edges stop fading.

---

<a id="issue-031"></a>

### [031. Build the decorative separator with multiple repeating images][roadmap-action-031]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit the existing separator in index.html and its CSS; use approved decorative images.

**Prerequisites:** [030. Fade the presentation image using nested gradient masks](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-030).

**Steps**

1. Adapt hr.prajituri with two approved images, independent background sizes, repeat-x/space and clear:both.

**Acceptance criteria**

- [ ] The separator is decorative, repeats as intended and clears the preceding floated content.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one background repeat mode and explain clear:both.

---

<a id="issue-032"></a>

### [032. Build the wrapping subject strip inside the welcome section][roadmap-action-032]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`; `resurse/css/general1000.css`.

**Our files for this step:** Edit the existing welcome section, resurse/css/style.css and resurse/css/general1000.css.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003); [024. Adapt the homepage grid at the medium breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-024).

**Steps**

1. Find .intro-oferte in the teacher's index.html, general.css and general1000.css.
2. Add the corresponding short subject labels to our existing welcome section and use display:flex with flex-wrap, label widths, margins and line-height.
3. Reduce the label sizes at the medium breakpoint as in the teacher's example. Keep these as introductory labels, not another full catalog.

**Acceptance criteria**

- [ ] The strip wraps and changes size with the existing breakpoint, demonstrating a distinct flex example present in the teacher's homepage.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Disable flex-wrap, narrow the viewport and then restore wrapping; explain the medium-width label sizing.

---

<a id="issue-033"></a>

### [033. Adapt the existing desktop menu to the teacher's sizing variables][roadmap-action-033]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/nav.css`.

**Our files for this step:** Edit the existing navigation in index.html and resurse/css/nav.css.

**Prerequisites:** [021. Load the icon stylesheet used by the teacher](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-021); [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017); [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Reshape our existing navigation to follow the teacher's arrangement: navigation before the header, a homepage submenu with section anchors including FAQ, a secondary-page menu, and a catalog menu. Use the teacher's width/height variables, line-height, list reset and flex arrangement. Community URLs remain footer content; no separate FAQ menu destination remains.
2. Preserve the navigation-before-header order, menu/submenu nesting and placeholder-versus-working-link distinction. Do not turn the registration/contact placeholders or missing about-section anchors into invented application pages.

**Acceptance criteria**

- [ ] Menu groups follow the teacher's page/section organization, the homepage FAQ link targets its section, and shared variables control sizing.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the button height and explain why line-height also matters.

---

<a id="issue-034"></a>

### [034. Animate submenu opening with keyframes][roadmap-action-034]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/nav.css`.

**Our files for this step:** Edit resurse/css/nav.css only; animate the existing submenu.

**Prerequisites:** [033. Adapt the existing desktop menu to the teacher's sizing variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-033).

**Steps**

1. Add scaleY, transform-origin, opacity, animation duration and transitions from the teacher's submenu example to our existing submenus.

**Acceptance criteria**

- [ ] Opening a submenu animates from its top edge and layers correctly above page content.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change transform-origin and duration, then distinguish animation from transition.

---

<a id="issue-035"></a>

### [035. Switch menu labels to icons at medium widths][roadmap-action-035]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/nav1000.css`.

**Our files for this step:** Edit index.html menu text/icon wrappers; create resurse/css/nav1000.css and link it from the static head.

**Prerequisites:** [021. Load the icon stylesheet used by the teacher](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-021); [033. Adapt the existing desktop menu to the teacher's sizing variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-033).

**Steps**

1. Use separate text/icon representations and the teacher's 1000px stylesheet rules; reuse existing labels and destinations.

**Acceptance criteria**

- [ ] At medium widths the intended icons replace text while their destination and accessible meaning remain clear.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain display:none and change the medium menu width variable.

---

<a id="issue-036"></a>

### [036. Open and close the small-screen menu using a checkbox][roadmap-action-036]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/nav700.css`.

**Our files for this step:** Edit index.html; create/link resurse/css/nav700.css.

**Prerequisites:** [035. Switch menu labels to icons at medium widths](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-035); [025. Adapt the layout at the small breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-025).

**Steps**

1. Inspect label for=ch-menu, input#ch-menu and the following ul.meniu in the teacher's static index.html.
2. Add the same checkbox/label mechanism around our existing menu. Use the 700px stylesheet to display the hamburger and hide the menu by default.
3. Use the :checked + ul selector to reveal the menu and position it over the page, without JavaScript.

**Acceptance criteria**

- [ ] Clicking the hamburger opens/closes the same menu at small width; DOM order and label association are explained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain how label toggles the checkbox and why DOM order matters for the + selector.

---

<a id="issue-037"></a>

### [037. Animate the small-screen menu opening][roadmap-action-037]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/nav700.css`; `resurse/css/nav.css`.

**Our files for this step:** Edit resurse/css/nav700.css.

**Prerequisites:** [036. Open and close the small-screen menu using a checkbox](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-036); [034. Animate submenu opening with keyframes](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-034).

**Steps**

1. Inspect afis_meniu in nav700.css and the separate afis_submeniu animation.
2. Add scale(0,0) to scale(1,1), opacity, transform-origin, duration and iteration settings to our existing mobile menu.
3. Compare the whole-menu animation with the submenu's scaleY animation in a practice copy.

**Acceptance criteria**

- [ ] The checkbox menu still works and the author can explain both distinct animations.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain how label toggles the checkbox and why DOM order matters for the + selector.

---

<a id="issue-038"></a>

### [038. Create the back-to-top anchor and CSS triangle][roadmap-action-038]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/general.css`.

**Our files for this step:** Edit index.html footer and resurse/css/style.css.

**Prerequisites:** [014. Extend footer links with address and downloadable content](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-014); [018. Apply the box model and relative text units](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-018).

**Steps**

1. Inspect #link-top and #triunghi in the teacher's static homepage and general.css.
2. Add one top anchor to our footer, position its box with fixed, and position its zero-sized triangle with absolute and borders.
3. Explain how fixed placement differs from absolute placement and test the link while scrolling.

**Acceptance criteria**

- [ ] The existing page has one working back-to-top control and its border triangle is understood.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the triangle borders and explain fixed versus absolute positioning.

---

<a id="issue-039"></a>

### [039. Decorate the back-to-top control with a pseudo-element][roadmap-action-039]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css.

**Prerequisites:** [038. Create the back-to-top anchor and CSS triangle](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-038).

**Steps**

1. Inspect #triunghi::after, the inset box shadow, opacity and hover rules.
2. Add the teacher's pseudo-element image decoration and corresponding visual treatment to the control already built.
3. Change pseudo-element placement and hover opacity in a practice copy without adding another control.

**Acceptance criteria**

- [ ] The same control demonstrates generated content, positioning, background clipping and hover styling.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the triangle borders and explain fixed versus absolute positioning.

---

<a id="issue-040"></a>

### [040. Style the named iframe tabs using flex and gradients][roadmap-action-040]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/general.css`.

**Our files for this step:** Edit resurse/css/style.css for the existing iframe container and its links.

**Prerequisites:** [013. Switch embedded study videos through a named iframe](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-013); [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Use flex-direction, block links, rounded top corners, gradient backgrounds and hover transitions for the existing named-iframe links.

**Acceptance criteria**

- [ ] The tabs still switch the same iframe and exhibit the teacher's visual mechanisms; small-screen behavior follows the responsive issue.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change flex-direction and explain the visual order without changing HTML.

---

<a id="issue-041"></a>

### [041. Lay out the static gallery with grid][roadmap-action-041]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/galerie-statica.css`; `resurse/css/galerie-statica-500.css`.

**Our files for this step:** Create/edit resurse/css/galerie-statica.css and galerie-statica-500.css; link them from index.html.

**Prerequisites:** [009. Add presentation figures and a static gallery](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-009); [025. Adapt the layout at the small breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-025).

**Steps**

1. Inspect galerie-statica.css and its 500px override.
2. Put our existing gallery figures in a three-column grid with row/column gaps and responsive image widths.
3. Switch the same gallery to block flow at the teacher's small breakpoint and inspect CSS loading order.

**Acceptance criteria**

- [ ] One gallery changes layout at the defined breakpoint without duplicate figure content.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Predict the first two caption prefixes; change the counter style.

---

<a id="issue-042"></a>

### [042. Number gallery captions with CSS counters][roadmap-action-042]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/galerie-statica.css`.

**Our files for this step:** Edit resurse/css/galerie-statica.css.

**Prerequisites:** [041. Lay out the static gallery with grid](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-041).

**Steps**

1. Inspect the teacher's counter reset of 3, increment of 2 and upper-alpha figcaption::before content.
2. Add the same counter mechanism to our existing gallery captions, without adding numbers to the HTML.
3. Predict the first two labels and experiment with decimal and alphabetic styles in a practice copy.

**Acceptance criteria**

- [ ] Caption labels come from CSS counters and the unusual start/increment values can be explained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Predict the first two caption prefixes; change the counter style.

---

<a id="issue-043"></a>

### [043. Style the native homepage FAQ summaries and answers][roadmap-action-043]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/faq.css`.

**Our files for this step:** Edit resurse/css/faq.css and its import/link; reuse the FAQ section in index.html.

**Prerequisites:** [008. Move the existing FAQ into the homepage, matching the teacher's structure](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-008); [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017).

**Steps**

1. Inspect the teacher's FAQ summary border, spacing, marker removal and answer border.
2. Replace obsolete dedicated-page FAQ styles with rules scoped to our homepage section. Keep the native details/summary elements.
3. Check the homepage at all existing widths; there is no FAQ search or separate FAQ layout.

**Acceptance criteria**

- [ ] Questions remain on the homepage and the native disclosure interaction works without a custom script.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change counter placement and explain why hidden questions may affect numbering.

---

<a id="issue-044"></a>

### [044. Generate the FAQ question numbers with CSS][roadmap-action-044]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/faq.css`.

**Our files for this step:** Edit resurse/css/faq.css.

**Prerequisites:** [043. Style the native homepage FAQ summaries and answers](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-043).

**Steps**

1. Inspect counter-reset on #index-intrebari and counter-increment/content on summary::after.
2. Add positioned generated number badges to the summaries already styled. Remove any duplicate hardcoded question numbering.
3. Change the reset value in a practice copy and predict the badges.

**Acceptance criteria**

- [ ] The same FAQ is numbered once through CSS.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change counter placement and explain why hidden questions may affect numbering.

---

<a id="issue-045"></a>

### [045. Rotate the FAQ marker when a question opens][roadmap-action-045]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/faq.css`.

**Our files for this step:** Edit resurse/css/faq.css.

**Prerequisites:** [044. Generate the FAQ question numbers with CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-044).

**Steps**

1. Inspect summary::before, its background image and the details[open] selector.
2. Add the image marker and rotateZ state change to our existing summaries.
3. Explain ::before versus ::after and the role of the open attribute by toggling one question.

**Acceptance criteria**

- [ ] Opening a question rotates its existing marker and leaves generated numbering intact.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change counter placement and explain why hidden questions may affect numbering.

---

<a id="issue-046"></a>

### [046. Style the existing schedule table][roadmap-action-046]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/orar.css`.

**Our files for this step:** Create/edit resurse/css/orar.css and link/import it.

**Prerequisites:** [006. Represent the class schedule as an HTML table](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-006); [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017).

**Steps**

1. Inspect #orar flex centering, border-collapse, cell borders, padding and alignment.
2. Apply those mechanisms to our actual HTML schedule table, preserving its row spans and real values.
3. Check which cells are shared by rowspan before changing borders or widths.

**Acceptance criteria**

- [ ] The schedule is readable and properly aligned without replacing its HTML table with an image.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the reset position and predict the resulting row codes.

---

<a id="issue-047"></a>

### [047. Generate schedule row codes with counters and nth-child][roadmap-action-047]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/orar.css`.

**Our files for this step:** Edit resurse/css/orar.css.

**Prerequisites:** [046. Style the existing schedule table](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-046).

**Steps**

1. Inspect the row counter, first-child generated content, reset at row six and prefix variable changes.
2. Implement generated codes for the grouping that our real schedule uses. In a practice copy reproduce the teacher's weekday/weekend reset exactly.
3. Explain why rowspan does not change the count of tr elements and test a reset boundary.

**Acceptance criteria**

- [ ] The code column is generated in CSS and both reset and grouping conditions can be explained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the reset position and predict the resulting row codes.

---

<a id="issue-048"></a>

### [048. Position the local video inside its decorative wrapper][roadmap-action-048]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `index.html`; `resurse/css/video.css`.

**Our files for this step:** Edit existing video wrappers in index.html; create/edit resurse/css/video.css.

**Prerequisites:** [011. Add the local video example with alternate formats](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-011); [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017).

**Steps**

1. Inspect the relative container, absolute centering wrapper and flex centering in video.css.
2. Use the teacher's wrapper structure around our existing local video and approved decorative image.
3. Explain each wrapper's positioning reference and inspect its size before adding transformations.

**Acceptance criteria**

- [ ] The original single video is centered in the intended composition.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change rotateX and explain the stacking and positioning of each wrapper.

---

<a id="issue-049"></a>

### [049. Add the video transformations, clipping and shadow][roadmap-action-049]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/video.css`; `resurse/css/general1000.css`.

**Our files for this step:** Edit resurse/css/video.css and the existing responsive stylesheet.

**Prerequisites:** [048. Position the local video inside its decorative wrapper](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-048); [025. Adapt the layout at the small breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-025).

**Steps**

1. Inspect rotateX on the decorative image, overflow clipping, radius, pseudo-element shadow and the 1000px rule.
2. Apply those mechanisms to the already positioned composition; retain the existing responsive hiding behavior.
3. Adjust rotateX and disable overflow in a practice copy to explain their effects.

**Acceptance criteria**

- [ ] One video composition demonstrates transforms, clipping, stacking and the teacher's width-dependent treatment.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change rotateX and explain the stacking and positioning of each wrapper.

---

<a id="issue-050"></a>

### [050. Style video captions with cue selectors][roadmap-action-050]

**Type:** Website implementation.

**Stage:** CSS — style the same static homepage.

**Teacher files — references only:** `resurse/css/video.css`.

**Our files for this step:** Edit resurse/css/video.css; enable captions during the manual check.

**Prerequisites:** [012. Add bilingual timed video captions](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-012); [049. Add the video transformations, clipping and shadow](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-049).

**Steps**

1. Use ::cue to style caption background, color and font size, including the teacher's 1000px media variation.

**Acceptance criteria**

- [ ] When captions are enabled, both language tracks use the intended cue style.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change only caption text color and explain why an ordinary p selector cannot style the cues.

---

<a id="issue-051"></a>

### [051. Read the teacher's event handlers and practice basic DOM operations][roadmap-action-051]

**Type:** Practice in a separate local copy.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`; `resurse/js/schimba_tema.js`.

**Our files for this step:** Use a separate local practice copy of our heading and the teacher's script; do not add a demo page to the published website.

**Prerequisites:** [003. Build the welcome section using semantic headings](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-003).

**Steps**

1. In a personal practice copy, read the beginning of resurse/js/produse.js: the two assignments, a function assigned to window.onload, getElementById and the innerHTML heading change. Use the actual file resurse/js/produse.js, not a new library.
2. Explain variables, strings, function bodies, object properties and function calls on this small excerpt. Run only the excerpt against a minimal copy of the existing heading, not the entire catalog script on a page without catalog controls.
3. Compare window.onload assignment with two addEventListener handlers, then load versus DOMContentLoaded. Compare innerHTML with textContent and keep the demonstration heading change out of the published homepage.

**Acceptance criteria**

- [ ] The learner can explain when a handler runs, why two onload assignments overwrite each other and why missing DOM elements cause errors.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Register two onload assignments, then two listeners, and describe the result.

---

<a id="issue-052"></a>

### [052. Switch light and dark themes through a button event][roadmap-action-052]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/schimba_tema.js`; `resurse/css/general.css`.

**Our files for this step:** Edit index.html to add the theme button; create the theme event script under resurse/js/ and load it at a suitable time.

**Prerequisites:** [051. Read the teacher's event handlers and practice basic DOM operations](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-051); [019. Define reusable CSS theme variables](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-019).

**Steps**

1. Add one theme button and a DOMContentLoaded handler. Use getElementById and classList.toggle on body.dark, starting with event handling and conditions before persistence.

**Acceptance criteria**

- [ ] The button toggles both color and background variables. One listener owns the button; it coexists with the teacher's other page scripts.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain browser versus server JavaScript; change one dark-theme variable.

---

<a id="issue-053"></a>

### [053. Persist and restore the theme with localStorage][roadmap-action-053]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/tema.js`; `resurse/js/schimba_tema.js`; `resurse/lectiile_urmatoare/js/tema.js`.

**Our files for this step:** Edit our theme script and its loading location in index.html.

**Prerequisites:** [052. Switch light and dark themes through a button event](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-052).

**Steps**

1. Save the dark preference using setItem/removeItem and restore it when the body exists. Compare the teacher's active split scripts with the alternate combined script, using only one implementation in our site.

**Acceptance criteria**

- [ ] Theme choice survives reload and navigation. Stored strings and CSS body classes are distinguished; no duplicate click handlers are installed.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Delete the stored preference in browser tools and predict the next load.

---

<a id="issue-054"></a>

### [054. Create an expiring cookie with Date and document.cookie][roadmap-action-054]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/cookies.js`.

**Our files for this step:** Create resurse/js/cookies.js; load it from index.html for the practice check.

**Prerequisites:** [051. Read the teacher's event handlers and practice basic DOM operations](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-051).

**Steps**

1. Read setCookie in the teacher's cookies.js. Explain function parameters, milliseconds, Date.getTime/setTime and toUTCString.
2. Create the same named helper in our cookies.js and use one temporary practice cookie to inspect the browser's cookie storage over HTTP.
3. Explain that document.cookie writes a cookie rather than replacing all cookies. For our shared pages, keep cookie path behavior consistent across routes.

**Acceptance criteria**

- [ ] A short-lived cookie appears with its expected value and expiry; no banner is added in this step.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Create a cookie with a different duration and calculate its expiry from Date.getTime before checking storage.

---

<a id="issue-055"></a>

### [055. Read a named cookie from the cookie string][roadmap-action-055]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/cookies.js`.

**Our files for this step:** Edit resurse/js/cookies.js.

**Prerequisites:** [054. Create an expiring cookie with Date and document.cookie](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-054).

**Steps**

1. Read getCookie in the teacher's cookies.js. Split the cookie string at semicolons and explain leading spaces.
2. Implement name matching with trim and startsWith, split name/value, return the found value and return null if absent.
3. Use two cookies in a local practice check so finding the second one cannot accidentally depend on ordering.

**Acceptance criteria**

- [ ] Reading an existing name returns its value and an absent name returns null.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Retrieve the second of two cookies and then an absent name; explain trim, startsWith and return null.

---

<a id="issue-056"></a>

### [056. Delete a cookie by expiring it][roadmap-action-056]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/cookies.js`.

**Our files for this step:** Edit resurse/js/cookies.js.

**Prerequisites:** [055. Read a named cookie from the cookie string](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-055).

**Steps**

1. Read deleteCookie and explain why a past/current expiry removes a matching cookie.
2. Implement the same helper and remove the practice cookie using matching name/path scope.
3. Compare clearing localStorage with expiring a cookie, and explain why merely hiding a banner does not remove either stored value.

**Acceptance criteria**

- [ ] The practice cookie is removed and missing-cookie reads still return null.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Expire one practice cookie with matching path and explain why a different path can leave another cookie unaffected.

---

<a id="issue-057"></a>

### [057. Hide the school-project banner when its button is clicked][roadmap-action-057]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/cookies.js`.

**Our files for this step:** Edit index.html footer and resurse/js/cookies.js.

**Prerequisites:** [056. Delete a cookie by expiring it](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-056); [014. Extend footer links with address and downloadable content](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-014).

**Steps**

1. Find banner and ok_cookies in the teacher footer and its click handler in cookies.js. Only inspect their HTML markup; do not create an EJS footer yet.
2. Add one school-project banner and button to our existing static footer. Attach the click handler when those elements exist.
3. On click, call setCookie with the teacher's 60000ms example and hide the existing banner with style.display.

**Acceptance criteria**

- [ ] Clicking the button stores acceptance and hides the one banner on the homepage.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the button handler to hide the banner temporarily without saving acceptance; reload to explain the difference.

---

<a id="issue-058"></a>

### [058. Restore banner acceptance on the next page load][roadmap-action-058]

**Type:** Website implementation.

**Stage:** Browser JavaScript — events, theme and cookies.

**Teacher files — references only:** `resurse/js/cookies.js`.

**Our files for this step:** Edit resurse/js/cookies.js; inspect the existing static footer.

**Prerequisites:** [057. Hide the school-project banner when its button is clicked](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-057).

**Steps**

1. Read the load handler and getCookie check in the teacher's cookies.js.
2. On startup, check acceptance and hide the banner only while the cookie remains valid. Keep the existing click handler.
3. Reload before expiry, wait past expiry and reload again. Later verify the same behavior on the shared EJS pages.

**Acceptance criteria**

- [ ] The banner stays hidden while acceptance is valid and returns after expiry.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Observe one reload before acceptance expires and another after expiry; explain why a page reload reruns the cookie check.

---

<a id="issue-059"></a>

### [059. Create the Node package and understand dependency installation][roadmap-action-059]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `package.json`; `package-lock.json`.

**Our files for this step:** Create package.json/package-lock.json in our website root. No views files exist yet.

**Prerequisites:** [001. Organize static assets under the teacher's resource folders](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-001).

**Steps**

1. Create our package.json for the server stage and initially install Express and EJS. Inspect the teacher's remaining dependencies, installing them in their own later tasks. Keep node_modules excluded by the existing .gitignore.

**Acceptance criteria**

- [ ] package.json and the lockfile are versioned; node_modules is not. The author can explain require, dependency versions and why the teacher's test script is a placeholder.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain what npm install restores from a clean checkout and why node_modules is not a source file.

---

<a id="issue-060"></a>

### [060. Start Express and serve the existing homepage][roadmap-action-060]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Create index.js; reuse index.html.

**Prerequisites:** [059. Create the Node package and understand dependency installation](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-059).

**Steps**

1. Install the Express dependency used by the teacher and create our root index.js. Require express and path, create the application and register a GET handler for /.
2. Respond with our current index.html using res.sendFile and an absolute path, then listen on port 8080. This is the intermediate HTML version, not EJS yet.
3. Start the process locally, load the HTTP homepage and explain request, handler, response and listening port. Do not paste the teacher's full index.js with pg/Sharp/Sass initialization before those stages exist.

**Acceptance criteria**

- [ ] The existing HTML homepage is returned by Express; missing static assets are handled in the next step.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the local listening port and update the browser URL; explain the request/response handler.

---

<a id="issue-061"></a>

### [061. Serve static resources and the favicon through Express][roadmap-action-061]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js and the existing resource references in index.html.

**Prerequisites:** [060. Start Express and serve the existing homepage](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-060).

**Steps**

1. Read the /resurse express.static middleware and /favicon.ico sendFile route in the teacher's index.js.
2. Mount only our resurse directory at /resurse and add the favicon route using a real icon. Update page references for HTTP root-relative paths where needed.
3. Load CSS, JavaScript and an image directly through HTTP and identify the difference between a disk path and a browser URL. Do not serve the entire source root as static files.

**Acceptance criteria**

- [ ] The HTTP homepage loads its assets, theme and banner, and the favicon route returns its file.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Request one stylesheet directly through its resource URL, then request the favicon route and explain static middleware versus sendFile.

---

<a id="issue-062"></a>

### [062. Use __dirname, cwd and path helpers for server configuration][roadmap-action-062]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js configuration; use a local practice copy for path demonstrations.

**Prerequisites:** [061. Serve static resources and the favicon through Express](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-061).

**Steps**

1. Inspect __dirname, __filename, process.cwd and the teacher's path.join calls and obGlobal path fields.
2. Build our own shared path configuration for resurse/css, resurse/scss and backup while preserving any existing names. Inspect basename, extname and isAbsolute on practice strings.
3. Run a small path demonstration from a different working directory and explain why asset disk paths should not depend on cwd.
4. Inspect path.parse in the teacher comments as well as basename/extname/isAbsolute. Identify each obGlobal property, distinguishing actively used error/image/compiler state from unused menu/domain/Mongo placeholders.

**Acceptance criteria**

- [ ] The author can distinguish server filenames, directories, absolute paths and browser URLs.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Compare __dirname and process.cwd from another working directory and inspect basename, extname and path.parse on one sample path.

---

<a id="issue-063"></a>

### [063. Create the server's required folders only when missing][roadmap-action-063]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js startup initialization.

**Prerequisites:** [062. Use __dirname, cwd and path helpers for server configuration](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-062).

**Steps**

1. Inspect vect_foldere, existsSync and mkdirSync in the teacher's startup code.
2. Add folder initialization for the directories needed by the copied server mechanisms, using path.join. Explain the additional temp/temp1/poze_uploadate placeholders without inventing upload routes.
3. Start twice and explain why the second start must not fail because folders already exist. Identify which folders are used by later compilation and thumbnail tasks.

**Acceptance criteria**

- [ ] Required directories exist and repeated startup works; no upload or MongoDB feature is claimed.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Remove one empty practice output directory, initialize twice and explain existsSync and mkdirSync.

---

<a id="issue-064"></a>

### [064. Configure EJS and render a first template][roadmap-action-064]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`; `views/pagini/index.ejs`.

**Our files for this step:** Create views/pagini/index.ejs; edit index.js. This is the first step requiring EJS files in our project.

**Prerequisites:** [063. Create the server's required folders only when missing](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-063).

**Steps**

1. Install the teacher's EJS dependency if it was not installed with the package setup. Set Express's view engine to ejs.
2. Create views/pagini/index.ejs using our current homepage markup, initially preserving the static gallery and FAQ in the homepage. Replace the homepage sendFile response with res.render.
3. Load the page through HTTP and distinguish the template file on disk from the generated HTML received by the browser.

**Acceptance criteria**

- [ ] The same homepage is now rendered by EJS; no PostgreSQL or gallery JSON is needed for this first render.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one literal in index.ejs and inspect the returned HTML; explain why the browser does not receive EJS instructions.

---

<a id="issue-065"></a>

### [065. Complete the HTML-to-EJS homepage migration][roadmap-action-065]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.html`; `views/pagini/index.ejs`.

**Our files for this step:** Edit views/pagini/index.ejs and index.js; retire the obsolete duplicate static homepage when the route is verified.

**Prerequisites:** [064. Configure EJS and render a first template](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-064).

**Steps**

1. Compare our rendered homepage with the previous index.html and the teacher's static/EJS homepage pair.
2. Correct resource URLs and section navigation for server routes. Keep FAQ, figures, iframe and local video in the same corresponding positions.
3. Stop treating the old static HTML file as a second homepage source; keep an earlier version through Git history rather than maintaining two edited copies. Explain why opening an EJS file directly cannot replace server rendering.

**Acceptance criteria**

- [ ] One actively maintained EJS homepage preserves the intended static content and browser interactions.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Trace a homepage section link from the secondary URL and repair a deliberately incorrect relative resource URL.

---

<a id="issue-066"></a>

### [066. Extract the shared head fragment][roadmap-action-066]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `views/fragmente/head.ejs`; `views/pagini/index.ejs`.

**Our files for this step:** Create views/fragmente/head.ejs and include it in views/pagini/index.ejs.

**Prerequisites:** [065. Complete the HTML-to-EJS homepage migration](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-065); [015. Complete the favicon family and web manifest](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-015); [017. Separate shared, page-specific and responsive CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-017).

**Steps**

1. Move shared charset, viewport, favicon, CSS, font and script references into views/fragmente/head.ejs. Keep page-specific title, description and script/style needs at the appropriate page level.

**Acceptance criteria**

- [ ] The homepage includes the head fragment and keeps one correct set of required references. Asset paths are root-relative under Express.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one shared resource link in head.ejs and identify the resulting request in the rendered page.

---

<a id="issue-067"></a>

### [067. Extract the shared navigation and header fragment][roadmap-action-067]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `views/fragmente/header.ejs`; `views/pagini/index.ejs`.

**Our files for this step:** Create views/fragmente/header.ejs; edit views/pagini/index.ejs.

**Prerequisites:** [066. Extract the shared head fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-066).

**Steps**

1. Read the teacher's header.ejs and its include in index.ejs.
2. Create our header fragment with the navigation first and header next, preserving current element IDs and the existing logo/theme behavior. Replace that markup in the homepage with one include.
3. Explain relative include resolution, <%- include(...) %> and why a shared component should have one maintained source.

**Acceptance criteria**

- [ ] The homepage renders one navigation/header with working anchors, logo and theme button.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain why <%- include(...) %> inserts markup; change one footer phrase.

---

<a id="issue-068"></a>

### [068. Extract the shared footer fragment][roadmap-action-068]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `views/fragmente/footer.ejs`; `views/pagini/index.ejs`.

**Our files for this step:** Create views/fragmente/footer.ejs; edit views/pagini/index.ejs.

**Prerequisites:** [067. Extract the shared navigation and header fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-067); [058. Restore banner acceptance on the next page load](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-058); [039. Decorate the back-to-top control with a pseudo-element](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-039).

**Steps**

1. Read the teacher's footer.ejs and its include.
2. Create our footer fragment with the existing contact/community content, back-to-top control and school-project banner. Include it in the homepage.
3. Verify script loading still happens when the footer elements exist; keep one banner and one back-to-top control.

**Acceptance criteria**

- [ ] Changing the shared footer changes the rendered homepage and preserves theme/cookie behavior.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one footer sentence and verify it on two rendered pages after the secondary page exists.

---

<a id="issue-069"></a>

### [069. Pass locals to a simple secondary page][roadmap-action-069]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `views/pagini/despre.ejs`; `index.js`.

**Our files for this step:** Create views/pagini/despre.ejs with the same three fragments and a small class-related locals demonstration; edit its route in index.js.

**Prerequisites:** [068. Extract the shared footer fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-068).

**Steps**

1. Use the teacher's minimal despre page to learn res.render locals and include reuse. Supply a small confirmed class description or welcome value. Study <% code %>, escaped <%= value %> and raw <%- markup %>.

**Acceptance criteria**

- [ ] The supplied value appears in the page; changing the server value changes the render. Do not invent history/motivation/gallery sections just because incomplete menu anchors mention them.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Pass a string containing <b> and compare escaped and raw output without publishing untrusted HTML.

---

<a id="issue-070"></a>

### [070. Serve the homepage through the teacher's URL aliases][roadmap-action-070]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`; `views/fragmente/header.ejs`.

**Our files for this step:** Edit index.js and views/fragmente/header.ejs.

**Prerequisites:** [069. Pass locals to a simple secondary page](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-069).

**Steps**

1. Find the GET handler with /, /index and /home in the teacher server.
2. Use those aliases for our one homepage template. Ensure the shared section links point at that homepage when clicked from the secondary page.
3. Test the FAQ anchor from the secondary page without introducing a dedicated FAQ route.

**Acceptance criteria**

- [ ] All aliases render the same homepage and section links work across pages.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Request each homepage alias and explain why they render one template; follow the FAQ anchor from the secondary page.

---

<a id="issue-071"></a>

### [071. Introduce the generic named-wildcard page route][roadmap-action-071]

**Type:** Website implementation.

**Stage:** Node and EJS — introduce the server gradually.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; reuse the EJS pages already created.

**Prerequisites:** [070. Serve the homepage through the teacher's URL aliases](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-070).

**Steps**

1. Read /*pagina, res.render with a callback and res.send in the teacher's final handler.
2. Register our generic page lookup after all current specific routes, keeping the root aliases separate. Render only the intended pages directory.
3. For now return a simple 404 on missing pages; the common JSON error renderer is introduced in its own later stage. Explain callback errors separately from synchronous try/catch.

**Acceptance criteria**

- [ ] The secondary page can be rendered through the fallback and specific routes still win.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Move the wildcard before a specific route in a practice copy and explain the effect.

---

<a id="issue-072"></a>

### [072. Resolve SCSS input and CSS output paths][roadmap-action-072]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; create resurse/scss if it does not exist.

**Prerequisites:** [063. Create the server's required folders only when missing](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-063); [071. Introduce the generic named-wildcard page route](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-071).

**Steps**

1. Read the beginning of compileazaScss: optional output argument, basename, split, isAbsolute and path.join.
2. Install Sass and create the named compilation helper with the teacher's input/output path resolution. Use the configured SCSS/CSS folders already introduced.
3. Trace relative and absolute arguments and the output name when the optional CSS argument is missing, before adding file writes.

**Acceptance criteria**

- [ ] The learner can predict each resolved input/output path and understands which directories are source and output.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Predict the CSS filename for omitted and explicit output arguments, then compare relative and absolute SCSS paths.

---

<a id="issue-073"></a>

### [073. Compile one SCSS source into CSS][roadmap-action-073]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`; `resurse/scss/exemplu.scss`.

**Our files for this step:** Edit index.js; create one small SCSS practice source and its generated CSS.

**Prerequisites:** [072. Resolve SCSS input and CSS output paths](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-072).

**Steps**

1. Read sass.compile and writeFileSync inside compileazaScss.
2. Add compilation and output writing to the path helper. Start with the teacher's small exemplu.scss source in a practice copy.
3. Inspect generated CSS and explain the sourceMap option versus actually writing a map file. Do not hand-edit the generated output as the primary source.

**Acceptance criteria**

- [ ] A deliberate SCSS edit produces the expected CSS and both optional and explicit output paths work.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one SCSS declaration, compile and locate its generated CSS; explain why sourceMap:true alone does not save a map file.

---

<a id="issue-074"></a>

### [074. Back up existing CSS before recompiling][roadmap-action-074]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`; `backup/resurse/css/exemplu.css`.

**Our files for this step:** Edit compileazaScss in index.js; generated backups go under backup/resurse/css/.

**Prerequisites:** [073. Compile one SCSS source into CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-073).

**Steps**

1. Extend the compilation function with existsSync, recursive mkdirSync and copyFileSync before replacing an existing CSS file.

**Acceptance criteria**

- [ ] The previous output is saved under backup/resurse/css. Explain that the teacher overwrites one backup file rather than keeping timestamped history.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Compile twice and compare current CSS with the single backup.

---

<a id="issue-075"></a>

### [075. Compile the SCSS sources when the server starts][roadmap-action-075]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js startup; reuse the existing compiler helper.

**Prerequisites:** [074. Back up existing CSS before recompiling](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-074).

**Steps**

1. Read readdirSync and extname filtering in the teacher's startup loop.
2. Enumerate our SCSS directory and call the existing compilation helper only for SCSS sources.
3. Place a non-SCSS file in a practice directory and explain why it is ignored. Start again and check the backup behavior.

**Acceptance criteria**

- [ ] Each intended SCSS source is compiled on startup without treating output CSS as a source.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add a non-SCSS file to the practice source directory and show that the startup extension filter skips it.

---

<a id="issue-076"></a>

### [076. Watch SCSS changes and recompile the changed source][roadmap-action-076]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; use a disposable SCSS source for rename/deletion checks.

**Prerequisites:** [075. Compile the SCSS sources when the server starts](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-075).

**Steps**

1. Read fs.watch change/rename events and the existence check in the teacher's server.
2. Add a watcher that resolves the changed file and calls the compiler only when the source still exists.
3. Edit, rename and delete a practice source, then explain event names and the difference between recompiling and browser live reload.
4. Inspect what the original watcher does for a null filename or a non-SCSS directory change. Guard these cases in our equivalent watcher instead of accidentally compiling an unrelated file; explain the original code before correcting it.

**Acceptance criteria**

- [ ] A saved source edit updates CSS and a deletion does not try to compile the missing file.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Rename a practice SCSS file and observe the watcher events.

---

<a id="issue-077"></a>

### [077. Express the existing menu styles with SCSS nesting][roadmap-action-077]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `resurse/scss/nav1.scss`; `resurse/css/nav1.css`; `resurse/css/nav.css`; `resurse/lectiile_urmatoare/scss/nav.scss`.

**Our files for this step:** Translate the existing navigation stylesheet into resurse/scss/nav1.scss; compile to the CSS file the pages actually load.

**Prerequisites:** [076. Watch SCSS changes and recompile the changed source](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-076); [034. Animate submenu opening with keyframes](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-034); [037. Animate the small-screen menu opening](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-037).

**Steps**

1. Translate our existing menu rules into nested SCSS with & hover selectors, preserving selectors. Inspect the teacher's nav1.scss versus linked nav.css mismatch and deliberately choose the output the page loads.

**Acceptance criteria**

- [ ] Compiled CSS preserves the menu behavior; the page references the generated file that actually changes. Do not maintain two competing editable menu implementations.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Expand one nested selector by hand and check the compiled result.

---

<a id="issue-078"></a>

### [078. Study SCSS placeholders and extend in the small example][roadmap-action-078]

**Type:** Practice in a separate local copy.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `resurse/scss/exemplu.scss`; `resurse/css/exemplu.css`; `resurse/scss/output.css`.

**Our files for this step:** Use a separate practice source for %grup-util/@extend; do not add its arbitrary #box to the class homepage.

**Prerequisites:** [073. Compile one SCSS source into CSS](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-073).

**Steps**

1. Use the teacher's %grup-util and @extend example in an isolated practice copy. Explain reusable declarations and the generated #box rules; no arbitrary extra box is added to the class homepage.

**Acceptance criteria**

- [ ] The exercise compiles and the author can match source declarations to generated selectors. Generated duplicates and map references are recorded as outputs, not separate features.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one declaration to the placeholder and predict which rules receive it.

---

<a id="issue-079"></a>

### [079. Customize Bootstrap colors with Sass @use with][roadmap-action-079]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `package.json`; `resurse/scss/customizare_bootstrap.scss`; `resurse/lectiile_urmatoare/scss/customizare_bootstrap.scss`; `resurse/css/customizare_bootstrap.css`.

**Our files for this step:** Create resurse/scss/customizare_bootstrap.scss and its generated CSS; update dependencies.

**Prerequisites:** [076. Watch SCSS changes and recompile the changed source](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-076).

**Steps**

1. Read the teacher's Bootstrap dependency and customizare_bootstrap.scss.
2. Install Bootstrap and add the corresponding SCSS customization source using primary/secondary overrides. Compile it through our existing mechanism.
3. Change one override and inspect the generated CSS; explain why that output contains many library classes although our example uses one button.
4. Compare the alternate customizare_bootstrap.scss: its relative Bootstrap import is resolved from the alternate directory, not the active SCSS directory. Resolve the import against the installed dependency and compare the generated outputs, rather than copying an invalid path.

**Acceptance criteria**

- [ ] The customized Bootstrap CSS is generated from source and variable overrides can be traced.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one Bootstrap color, recompile and find its effect.

---

<a id="issue-080"></a>

### [080. Load the customized Bootstrap and use its button example][roadmap-action-080]

**Type:** Website implementation.

**Stage:** SCSS and Bootstrap — compile the existing styles.

**Teacher files — references only:** `index.js`; `views/fragmente/head.ejs`; `views/pagini/index.ejs`.

**Our files for this step:** Edit index.js, views/fragmente/head.ejs and the existing welcome section.

**Prerequisites:** [079. Customize Bootstrap colors with Sass @use with](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-079); [066. Extract the shared head fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-066).

**Steps**

1. Inspect /dist static serving, the Bootstrap script/CSS references and the btn btn-primary btn-lg example in the teacher's EJS homepage.
2. Expose the Bootstrap dist directory at /dist, load the compiled custom stylesheet and the matching script as in the example. Add the same single example button to the existing welcome section.
3. Explain the cascade with our own styles and verify a primary-color change after compilation. Do not add unimplemented modals, carousels or other Bootstrap flows.

**Acceptance criteria**

- [ ] The single button uses the customized color and all linked Bootstrap resources resolve.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one Bootstrap color, recompile and find its effect.

---

<a id="issue-081"></a>

### [081. Read and parse the error definitions][roadmap-action-081]

**Type:** Website implementation.

**Stage:** JSON errors — data, rendering and HTTP routes.

**Teacher files — references only:** `resurse/json/erori.json`; `index.js`; `resurse/lectiile_urmatoare/json/erori.json`.

**Our files for this step:** Create resurse/json/erori.json; edit index.js.

**Prerequisites:** [071. Introduce the generic named-wildcard page route](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-071).

**Steps**

1. Read the teacher's erori.json object, default record and info_erori array.
2. Create our corresponding JSON definitions using class-related text and approved images. Implement the file-read/UTF-8/JSON.parse part of initErori.
3. Explain objects, arrays, strings, booleans and numeric IDs on this actual data file; initialize it before routes need it.
4. Compare the alternate erori.json with the active definitions; formatting differences do not introduce another error feature. Keep the active IDs and status flags represented once.

**Acceptance criteria**

- [ ] The definitions load into server memory and a malformed JSON practice copy produces an understandable parse error.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Break a comma in a disposable error JSON file, observe JSON.parse failure and restore valid syntax.

---

<a id="issue-082"></a>

### [082. Compose the default and per-error image paths][roadmap-action-082]

**Type:** Website implementation.

**Stage:** JSON errors — data, rendering and HTTP routes.

**Teacher files — references only:** `index.js`; `resurse/json/erori.json`.

**Our files for this step:** Edit index.js; add the corresponding images under resurse/imagini/erori/.

**Prerequisites:** [081. Read and parse the error definitions](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-081).

**Steps**

1. Read cale_baza and the two image-path loops in initErori.
2. Complete path composition for both the default definition and every error entry, using our actual image names.
3. Explain which composed paths are sent to the browser and ensure they point to the served resource location.

**Acceptance criteria**

- [ ] Known and default error images resolve through /resurse with no missing prefix or duplicated directory.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the base error image path and predict the default and per-record URLs before checking them.

---

<a id="issue-083"></a>

### [083. Select an error definition with defaults and overrides][roadmap-action-083]

**Type:** Website implementation.

**Stage:** JSON errors — data, rendering and HTTP routes.

**Teacher files — references only:** `index.js`; `resurse/json/erori.json`.

**Our files for this step:** Edit index.js; reuse loaded error definitions.

**Prerequisites:** [082. Compose the default and per-error image paths](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-082).

**Steps**

1. Read afisareEroare: find, status flag, fallback record and optional title/text/image arguments.
2. Implement the same selection mechanism and explain the distinction between HTTP IDs 400/403/404 and application IDs 1/2/3.
3. Use local practice calls to predict all selected values before wiring the EJS page. Explain the truthiness behavior of the || overrides.

**Acceptance criteria**

- [ ] Known and unknown identifiers resolve to the correct values and application ID 2 is not sent as an HTTP status.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Trace a known HTTP error, application error 2 and unknown ID with and without custom text/image overrides.

---

<a id="issue-084"></a>

### [084. Render the shared error template][roadmap-action-084]

**Type:** Website implementation.

**Stage:** JSON errors — data, rendering and HTTP routes.

**Teacher files — references only:** `views/pagini/eroare.ejs`; `resurse/css/eroare.css`; `index.js`.

**Our files for this step:** Create views/pagini/eroare.ejs and resurse/css/eroare.css; complete the existing helper in index.js.

**Prerequisites:** [083. Select an error definition with defaults and overrides](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-083); [068. Extract the shared footer fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-068).

**Steps**

1. Read the teacher's eroare.ejs and eroare.css, including the image/text columns and shared includes.
2. Create our error template and stylesheet and finish the helper's res.render call with title, text and image locals. Use valid closing syntax for the stylesheet link.
3. Render a known error and an unknown/default case through a practice route, then remove that temporary route.
4. Reproduce the error image container background as well as its foreground error image, percentage width, flex columns and relative em text sizing; use approved replacement assets for both image layers.

**Acceptance criteria**

- [ ] The common layout, status selection and optional text/image overrides work without duplicating pages per error.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change foreground and background error images independently and compare the two visual layers.

---

<a id="issue-085"></a>

### [085. Handle invalid template requests and missing pages][roadmap-action-085]

**Type:** Website implementation.

**Stage:** JSON errors — data, rendering and HTTP routes.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit the generic fallback in index.js to use the shared error helper for the teacher's 400/403/404 cases.

**Prerequisites:** [084. Render the shared error template](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-084); [071. Introduce the generic named-wildcard page route](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-071).

**Steps**

1. Connect the error renderer to the named wildcard: reject direct .ejs URLs with 400, resource-folder URLs with 403 and missing views with 404. Study callback errors separately from synchronous try/catch.
2. Trace both the asynchronous render callback (including Failed to lookup view) and synchronous catch branches (including Cannot find module and default error). Explicitly handle other callback rendering errors; distinguish our correction from the original branch that otherwise attempts res.send(rezRandare).

**Acceptance criteria**

- [ ] The teacher's defined requests display the intended error pages and statuses. Explain that the resource check is specific to these routes, not a general access-control system.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Trigger all three cases and distinguish a render callback error from a thrown exception.

---

<a id="issue-086"></a>

### [086. Load the gallery filename, caption and month metadata][roadmap-action-086]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `resurse/json/galerie.json`; `index.js`; `resurse/lectiile_urmatoare/json/galerie.json`.

**Our files for this step:** Create resurse/json/galerie.json; edit index.js.

**Prerequisites:** [082. Compose the default and per-error image paths](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-082); [009. Add presentation figures and a static gallery](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-009).

**Steps**

1. Read galerie.json and the beginning of initImagini.
2. Create our gallery JSON using supplied class-related images, then load/parse it into the shared image configuration. Keep optional month lists as actual optional properties.
3. Inspect the array and one record on the server before changing the static gallery markup.
4. Compare the alternate gallery JSON as a different data set for the same mechanism. Test records with and without month metadata without adding a second gallery.

**Acceptance criteria**

- [ ] The source gallery data is loaded once and filenames/captions no longer need a second data definition.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one disposable gallery record and explain its filename, caption and optional month list.

---

<a id="issue-087"></a>

### [087. Build original-image paths and the thumbnail directory][roadmap-action-087]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; add supplied originals under resurse/imagini/galerie/.

**Prerequisites:** [086. Load the gallery filename, caption and month metadata](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-086); [063. Create the server's required folders only when missing](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-063).

**Steps**

1. Read caleAbs, caleAbsMediu and the directory existence check in initImagini.
2. Resolve the original gallery directory and create mediu when missing. Split the source filename as the teacher does and predict the future WebP filename.
3. Keep file-system paths separate from URLs, and verify original files exist before introducing image processing.

**Acceptance criteria**

- [ ] Each source image has a correct disk path and output filename; the output directory exists.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Predict original, medium disk path and browser URL for one filename; explain their different purposes.

---

<a id="issue-088"></a>

### [088. Resize one gallery image to a WebP thumbnail][roadmap-action-088]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `index.js`; `package.json`.

**Our files for this step:** Edit the image-initialization helper in index.js; write outputs only to the mediu folder.

**Prerequisites:** [087. Build original-image paths and the thumbnail directory](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-087).

**Steps**

1. Read sharp(caleFisAbs).resize(300).toFile(caleFisMediuAbs).
2. Install Sharp and apply the same operation to one of our supplied gallery images. Explain width, format, output filename and preserved aspect ratio.
3. Inspect the output dimensions and compare the original with its thumbnail without resizing the source destructively.

**Acceptance criteria**

- [ ] A 300px-wide WebP thumbnail is generated from the original image.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Generate a 300px-wide thumbnail and calculate the expected height from the original aspect ratio.

---

<a id="issue-089"></a>

### [089. Generate all thumbnails and attach their browser URLs][roadmap-action-089]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit initImagini and its initialization sequence in index.js.

**Prerequisites:** [088. Resize one gallery image to a WebP thumbnail](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-088).

**Steps**

1. Apply the existing resize operation to every gallery record and add original/medium URL fields to each record as in the teacher loop.
2. Explain that toFile is asynchronous: the teacher launches it without waiting. Arrange the same startup so pages do not rely on unfinished thumbnail writes, and handle a missing-image failure without claiming success.
3. Restart twice and distinguish regenerated output from the unchanged original source images.

**Acceptance criteria**

- [ ] All promised thumbnail files exist when the gallery is served and their URLs resolve through /resurse.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Temporarily reference a missing image in a personal copy and explain the asynchronous failure before restoring the data.

---

<a id="issue-090"></a>

### [090. Generate the existing gallery figures with an EJS loop][roadmap-action-090]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `views/pagini/index.ejs`; `index.js`.

**Our files for this step:** Edit index.js homepage handler and views/pagini/index.ejs gallery section.

**Prerequisites:** [089. Generate all thumbnails and attach their browser URLs](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-089); [042. Number gallery captions with CSS counters](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-042); [065. Complete the HTML-to-EJS homepage migration](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-065).

**Steps**

1. Pass the gallery image array through the homepage render locals.
2. Replace only the repeated static gallery figures with the teacher's loop, picture source, thumbnail/original paths and figcaption output. Keep presentation figures outside this gallery unchanged.
3. Explain server-side iteration and escaped text versus trusted markup while checking that the existing CSS grid/counter still applies.

**Acceptance criteria**

- [ ] The same gallery is driven by JSON and uses its medium source at the teacher's 1000px condition.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change one JSON caption and inspect the generated figure; compare escaped text output and raw markup output.

---

<a id="issue-091"></a>

### [091. Filter gallery records by the current month][roadmap-action-091]

**Type:** Website implementation.

**Stage:** JSON gallery and generated thumbnails.

**Teacher files — references only:** `views/pagini/index.ejs`; `resurse/json/galerie.json`.

**Our files for this step:** Edit the existing gallery loop and month metadata.

**Prerequisites:** [090. Generate the existing gallery figures with an EJS loop](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-090).

**Steps**

1. Read Date.getMonth, vLuni, optional chaining and includes inside the teacher gallery loop.
2. Apply month availability to our existing data-driven gallery. Explain that records without luni are excluded by the demonstrated condition.
3. Test January, October, November and December in a practice copy. Correct the ten-entry month lookup to cover all twelve months while preserving the same selection feature.

**Acceptance criteria**

- [ ] Month selection has documented behavior for every month and optional properties do not crash rendering.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Test October, November and December in a practice copy; add one month to an image.

---

<a id="issue-092"></a>

### [092. Create the local PostgreSQL study database][roadmap-action-092]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `readme-bd.txt`; `index.js`.

**Our files for this step:** Create a local study database in PostgreSQL; no website route is added.

**Prerequisites:** [059. Create the Node package and understand dependency installation](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-059).

**Steps**

1. Read readme-bd.txt and the teacher's database/host/port connection fields. Explain PostgreSQL server versus a database and versus the Node process.
2. Create our own UTF-8 study database through pgAdmin, using values agreed by the team. Do not connect to an assumed existing database or reuse the teacher's credentials.
3. Open a query window on that database, check the selected database and verify Romanian characters in a small disposable value. Treat the source's encoding explanation as environment-dependent, not a universal property of every shell.

**Acceptance criteria**

- [ ] The learner can open the intended database and distinguish its connection parameters.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the database name in a practice connection and identify the resulting failure.

---

<a id="issue-093"></a>

### [093. Create the database application role and required grants][roadmap-action-093]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `readme-bd.txt`.

**Our files for this step:** Configure the PostgreSQL application role; document local connection setup in the existing README issue.

**Prerequisites:** [092. Create the local PostgreSQL study database](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-092).

**Steps**

1. Read the teacher's CREATE USER and separate database/table/sequence GRANT statements.
2. Create our application role and grant the intended database connection privileges now. Table and sequence grants are applied after those objects are created in the table-completion task, not before nonexistent tables exist.
3. Explain the roles of the database owner and the application account using team-chosen local credentials; keep passwords out of shared issue descriptions.

**Acceptance criteria**

- [ ] The dedicated role can connect to the intended database and the learner can explain which object privileges will be needed after table creation.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the database name in a practice connection and identify the resulting failure.

---

<a id="issue-094"></a>

### [094. Define subject domains and semesters as PostgreSQL enums][roadmap-action-094]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `prajituri.sql`.

**Our files for this step:** Create the schema SQL file for our catalog; execute its enum statements in our study database.

**Prerequisites:** [093. Create the database application role and required grants](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-093).

**Steps**

1. Read the two CREATE TYPE ... AS ENUM statements and their different values.
2. Define equivalent domain and semester enums for the class catalog using the confirmed mapping and team-supplied values.
3. Explain the difference between a subject's domain and semester and test one valid/invalid enum literal in a disposable query.
4. Run type creation in the disposable study database. Inspect the teacher's DROP TYPE IF EXISTS lines and explain why re-running them against a type used by existing tables can fail; do not drop shared class data.

**Acceptance criteria**

- [ ] Both enum roles are represented without inventing an official curriculum.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one practice enum value and explain where dropdown and server filtering consume it.

---

<a id="issue-095"></a>

### [095. Create the catalog table and its core constraints][roadmap-action-095]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `prajituri.sql`.

**Our files for this step:** Edit and execute our catalog schema SQL file in the study database.

**Prerequisites:** [094. Define subject domains and semesters as PostgreSQL enums](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-094).

**Steps**

1. Read the teacher's id, name, description, numeric price, integer counts and enum columns. Map them to subject ID/name/description, estimated minutes, page/chapter counts, domain and semester.
2. Create our catalog table with the corresponding SQL types, primary key, UNIQUE, NOT NULL, nonnegative CHECK conditions and enum defaults. Choose names for these new fields once and document the mapping to the teacher's columns; do not rename existing functions.
3. Use disposable queries to explain a duplicate unique value, a missing required value and a negative count.

**Acceptance criteria**

- [ ] The core table enforces the same demonstrated integrity mechanisms.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Attempt one duplicate name, negative count and omitted defaulted value; explain each result.

---

<a id="issue-096"></a>

### [096. Add concept arrays, boolean metadata and addition timestamps][roadmap-action-096]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `prajituri.sql`.

**Our files for this step:** Complete the same schema SQL file; use the local study database.

**Prerequisites:** [095. Create the catalog table and its core constraints](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-095).

**Steps**

1. Read the teacher's VARCHAR[] ingredients, BOOLEAN flag, image filename and timestamp default.
2. Complete our table with concept arrays, the agreed class boolean equivalent, image filenames and insertion timestamp defaults. Explain NULL, empty array and a default value separately.
3. Query one disposable row omitting defaulted values and inspect the stored result; do not build a new calculator, login or upload feature from these columns.
4. Now that the table and its sequence exist, apply the corresponding application-role grants and confirm it can read the table; do not confuse connection privileges with table privileges.

**Acceptance criteria**

- [ ] All teacher data-type roles are represented and optional/defaulted values are understood.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Compare an omitted defaulted field, explicit NULL and an empty concept array on disposable rows.

---

<a id="issue-097"></a>

### [097. Insert representative subject records][roadmap-action-097]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `prajituri.sql`.

**Our files for this step:** Edit our catalog seed SQL and add the approved images under resurse/imagini/produse/.

**Prerequisites:** [096. Add concept arrays, boolean metadata and addition timestamps](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-096).

**Steps**

1. Read the teacher's multi-row INSERT and array literals.
2. Populate our table with team-supplied or clearly marked practice subjects, concepts and images. Include multiple domains/semesters, decimal minute values, equal-minute names and relevant page-count boundaries for later filters.
3. Verify encoding and filenames. Do not present practice estimates or example concepts as an official exam syllabus.

**Acceptance criteria**

- [ ] The data supports the existing catalog mechanisms and includes the cases needed to learn filtering and sorting.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one practice row and explain array, boolean, NULL and default values.

---

<a id="issue-098"></a>

### [098. Query and inspect the inserted data in PostgreSQL][roadmap-action-098]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`; `prajituri.sql`.

**Our files for this step:** Use a local query window; keep actual schema/seed files as the source of our study data.

**Prerequisites:** [097. Insert representative subject records](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-097).

**Steps**

1. Run SELECT * on our table and locate columns/defaults/arrays in the returned rows.
2. Practice WHERE conditions for semester and ID before writing the equivalent server route; compare one result row, multiple rows and no rows.
3. Change a practice record's numeric value, query again and roll back or restore the practice change.

**Acceptance criteria**

- [ ] The learner can identify the rows that the future Node queries should return.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Query a matching ID and nonexistent ID, then compare those results with a semester returning multiple rows.

---

<a id="issue-099"></a>

### [099. Connect Node to PostgreSQL with pg.Client][roadmap-action-099]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js and dependencies; use local configuration values.

**Prerequisites:** [098. Query and inspect the inserted data in PostgreSQL](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-098); [071. Introduce the generic named-wildcard page route](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-071).

**Steps**

1. Install pg and read the teacher's pg.Client configuration and connect call.
2. Connect our Node application to the already created study database using its own role values. Run a read query and inspect err, result and rows.
3. Explain asynchronous query callbacks and distinguish connection failure, failed query and an empty successful result.

**Acceptance criteria**

- [ ] The application reads the intended table and query result shapes can be explained before adding catalog rendering.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change a connection parameter in a practice copy and read the resulting error.

---

<a id="issue-100"></a>

### [100. Query the subject rows from a catalog route][roadmap-action-100]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; reuse the existing database client and error helper.

**Prerequisites:** [099. Connect Node to PostgreSQL with pg.Client](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-099); [085. Handle invalid template requests and missing pages](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-085).

**Steps**

1. Read the /produse handler and its inner database query in the teacher server.
2. Add the equivalent catalog handler for our table, after the specific homepage routes and before the generic fallback. Query all catalog rows.
3. Handle a query error with the existing shared error definition. For this step inspect successful rows in a local development response/log before moving on to the catalog template.

**Acceptance criteria**

- [ ] The route obtains the expected rows, distinguishes an error from an empty list and does not fall through to generic lookup.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Temporarily query a missing table in the personal copy and trace the database error to the shared error response.

---

<a id="issue-101"></a>

### [101. Render subject cards from the returned catalog rows][roadmap-action-101]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `views/pagini/produse.ejs`; `index.js`.

**Our files for this step:** Create views/pagini/produse.ejs; edit its handler in index.js.

**Prerequisites:** [100. Query the subject rows from a catalog route](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-100); [068. Extract the shared footer fragment](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-068).

**Steps**

1. Read the teacher's EJS article loop, value spans, figure, selection checkbox and ID-based name/image links.
2. Create views/pagini/produse.ejs with our shared fragments and corresponding subject labels. Pass the returned rows from the catalog handler; create an initially empty options list until the enum task.
3. Render numeric and category fields, images and stable IDs; explain the path from query rows through locals to generated HTML. Use escaped output for literal data.

**Acceptance criteria**

- [ ] The same source row appears as a subject card and database edits affect the generated catalog. Links can be prepared for the detail route introduced next.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Trace one field from SQL to rez.rows to an EJS span.

---

<a id="issue-102"></a>

### [102. Read enum values to populate catalog options][roadmap-action-102]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`; `views/pagini/produse.ejs`.

**Our files for this step:** Edit index.js and views/pagini/produse.ejs; create the domain select if absent.

**Prerequisites:** [101. Render subject cards from the returned catalog rows](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-101); [094. Define subject domains and semesters as PostgreSQL enums](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-094).

**Steps**

1. Read enum_range, unnest and the result field named unnest in the teacher's category query.
2. Query our domain enum, handle that query's error as well as the catalog query's error, and pass the returned options to the existing catalog template.
3. Add the teacher's domain select and EJS option loop to that page. Other filter controls and client-side behavior come in the next catalog stage.

**Acceptance criteria**

- [ ] Domain options come from the enum instead of a second handwritten list.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add a domain in the practice database and inspect the corresponding option.

---

<a id="issue-103"></a>

### [103. Filter catalog routes by semester query parameters][roadmap-action-103]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`; `views/fragmente/header.ejs`.

**Our files for this step:** Edit index.js and views/fragmente/header.ejs.

**Prerequisites:** [102. Read enum values to populate catalog options](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-102).

**Steps**

1. Read req.query.tip and the teacher's optional WHERE clause, then inspect the submenu URLs.
2. Add semester-specific query URLs and the full-catalog URL to our existing catalog menu, using the same template and route.
3. Use a parameterized WHERE value instead of inserting request text directly into SQL. Explain that server filtering decides which rows reach the browser before its later filters run.

**Acceptance criteria**

- [ ] The full catalog and each valid semester URL return the expected rows with handled query errors.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Compare a URL query parameter with a browser-only dropdown filter.

---

<a id="issue-104"></a>

### [104. Read a subject ID from a path parameter][roadmap-action-104]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `index.js`.

**Our files for this step:** Edit index.js; reuse existing database and error helpers.

**Prerequisites:** [103. Filter catalog routes by semester query parameters](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-103).

**Steps**

1. Read /produs/:id, req.params, query callbacks and rowCount in the teacher server.
2. Add the same ID-based detail route for our catalog. Validate the ID form and pass it as a SQL parameter.
3. Return the shared 404 for no matching row and the existing database-error page for a failed query. Explain the difference from query-string semester filtering.

**Acceptance criteria**

- [ ] Existing and nonexistent IDs follow the intended route branches.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the requested ID and explain req.params versus req.query.

---

<a id="issue-105"></a>

### [105. Render the complete subject detail template][roadmap-action-105]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `views/pagini/produs.ejs`; `views/pagini/produse.ejs`; `index.js`.

**Our files for this step:** Create views/pagini/produs.ejs; finish res.render in its ID route.

**Prerequisites:** [104. Read a subject ID from a path parameter](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-104).

**Steps**

1. Read the teacher's detail locals and every displayed field, including description, array, boolean, timestamp and image.
2. Create views/pagini/produs.ejs using the shared fragments and valid document markup. Render the matched row using the agreed subject labels and fields.
3. Verify both the catalog name link and image link open the corresponding detail record. Explain how each displayed value maps back to a database column.

**Acceptance criteria**

- [ ] A detail page displays all corresponding teacher fields and the catalog links identify the same record.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Trace one concept array, boolean and timestamp from a database row to the detail template.

---

<a id="issue-106"></a>

### [106. Style catalog cards and selection controls][roadmap-action-106]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `resurse/css/produse.css`; `resurse/lectiile_urmatoare/css/produse.css`.

**Our files for this step:** Create/link resurse/css/produse.css on the catalog page.

**Prerequisites:** [101. Render subject cards from the returned catalog rows](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-101); [105. Render the complete subject detail template](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-105).

**Steps**

1. Inspect the teacher's product grid, heading, image, flex info row and positioned selection label styles.
2. Style our existing catalog elements with the same grid, radius, clipping, shadow, border and positioning mechanisms.
3. Check that page-specific CSS affects the catalog instead of restyling the homepage overview with a similar ID.
4. Inspect .info-produse and .selectat even though the active catalog markup does not use them. Exercise these existing declarations on a temporary practice element; do not invent selection-highlighting JavaScript or a new panel from unused CSS. Compare the alternate product stylesheet, which omits .selectat.

**Acceptance criteria**

- [ ] The existing catalog cards demonstrate all corresponding teacher layout mechanisms.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the info row's flex sizing and the selection label's absolute offset.

---

<a id="issue-107"></a>

### [107. Style the subject detail page and alternating rows][roadmap-action-107]

**Type:** Website implementation.

**Stage:** PostgreSQL — database, catalog and detail page.

**Teacher files — references only:** `resurse/css/produs.css`.

**Our files for this step:** Create/link resurse/css/produs.css on the detail page.

**Prerequisites:** [105. Render the complete subject detail template](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-105).

**Steps**

1. Inspect the centered detail article, label/value weights, odd/even paragraphs, image size and 700px width rule.
2. Apply the same mechanisms to the existing subject detail template.
3. Add a temporary paragraph in a practice copy and predict how nth-of-type styling shifts; restore the intended fields.

**Acceptance criteria**

- [ ] All detail fields remain readable with the teacher's alternating-row and responsive behavior.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Add one paragraph in a practice copy and predict how the alternating colors shift.

---

<a id="issue-108"></a>

### [108. Build the catalog filter controls without filtering logic yet][roadmap-action-108]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `views/pagini/produse.ejs`.

**Our files for this step:** Edit views/pagini/produse.ejs; reuse existing catalog cards and domain select.

**Prerequisites:** [102. Read enum values to populate catalog options](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-102); [106. Style catalog cards and selection controls](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-106).

**Steps**

1. Read the catalog form controls in the teacher's produse.ejs. Reuse the domain select already added from the enum query.
2. Add the text input, page-count radio group with All, minimum-minute range and value label, filter/reset buttons, sort buttons and shortcut instruction using corresponding labels and identifiers.
3. Explain value versus checked, shared radio name and select options before attaching behavior. Leave unavailable actions clearly in their staged implementation state.

**Acceptance criteria**

- [ ] Every teacher control role is represented once and controls are wired to stable DOM IDs/classes for the next steps.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Explain input.value, checked, shared name, min/max and the All options.

---

<a id="issue-109"></a>

### [109. Display the range value when it changes][roadmap-action-109]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`; `views/pagini/produse.ejs`.

**Our files for this step:** Create resurse/js/produse.js; include it in views/pagini/produse.ejs.

**Prerequisites:** [108. Build the catalog filter controls without filtering logic yet](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-108); [051. Read the teacher's event handlers and practice basic DOM operations](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-051).

**Steps**

1. Load our catalog script only on the catalog page and attach its initialization when the required DOM exists.
2. Read the range value in an onchange handler and update the adjacent span, using the teacher's callback/this/template-literal mechanism.
3. Change the range and explain that updating the label does not itself filter cards.

**Acceptance criteria**

- [ ] The label reflects the current range value without errors on unrelated pages.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Replace the displayed label formatting and explain this.value.

---

<a id="issue-110"></a>

### [110. Filter subject names by normalized prefix][roadmap-action-110]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js; reuse existing catalog controls and value spans.

**Prerequisites:** [109. Display the range value when it changes](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-109).

**Steps**

1. Read the filter button handler and normalized name comparison in the teacher script.
2. Get the input value, trim and lowercase it; iterate the card collection and compare each normalized name with startsWith.
3. Show/hide cards for this first condition. Test empty input and a mixed-case prefix; compare includes only in a practice copy.

**Acceptance criteria**

- [ ] Name filtering uses the same prefix mechanism as the teacher and does not introduce FAQ search.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Replace startsWith with includes in a practice copy and explain the difference.

---

<a id="issue-111"></a>

### [111. Read radio intervals and filter numeric page counts][roadmap-action-111]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`.

**Our files for this step:** Edit the existing catalog script and, only if needed, its radio values.

**Prerequisites:** [110. Filter subject names by normalized prefix](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-110).

**Steps**

1. Read the named radio collection and checked loop, including break and the All case.
2. Split the selected range into bounds, convert to numbers, read each card's page count and apply lower-inclusive/upper-exclusive interval logic.
3. Combine that predicate with the existing name condition and test exact boundary values.

**Acceptance criteria**

- [ ] All and each interval behave as documented, including values equal to the bounds.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Test values exactly at both boundaries and change one range.

---

<a id="issue-112"></a>

### [112. Filter subjects by the minimum study-minute value][roadmap-action-112]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js.

**Prerequisites:** [111. Read radio intervals and filter numeric page counts](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-111).

**Steps**

1. Read the source's price parsing and >= comparison against the range.
2. Parse our displayed study minutes with parseFloat and compare to the selected minimum. Combine with the current name/page conditions.
3. Test a decimal value and an item exactly equal to the threshold; compare the alternate lesson's strict > only in a practice copy.
4. Inspect the type returned by input.value and distinguish explicit numeric parsing from implicit comparison coercion in the original script.

**Acceptance criteria**

- [ ] The threshold includes equality as in the active teacher script and preserves decimals.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Use a value equal to the threshold and explain why >= differs from >.

---

<a id="issue-113"></a>

### [113. Add domain matching and combine all filter predicates][roadmap-action-113]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js; reuse the enum-backed select.

**Prerequisites:** [112. Filter subjects by the minimum study-minute value](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-112); [103. Filter catalog routes by semester query parameters](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-103).

**Steps**

1. Read the select value, normalized category comparison and four conditions joined with &&.
2. Add domain/All matching to our existing name, page-interval and minimum-minute predicates.
3. Test one subject satisfying every condition, one failing each individual condition, and no matches. Explain why this does not fetch new rows outside the server-filtered semester.

**Acceptance criteria**

- [ ] Only cards matching every active browser condition remain visible.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Choose four cases that each fail a different predicate and explain the combined && result.

---

<a id="issue-114"></a>

### [114. Reset all filter controls and restore catalog visibility][roadmap-action-114]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js.

**Prerequisites:** [113. Add domain matching and combine all filter predicates](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-113).

**Steps**

1. Compare the active source's partial reset with the alternate lesson's reset of all controls and label.
2. Reset our text, radio, range, displayed range value and domain select, then show all current catalog cards.
3. Verify a second filter after reset and preserve selected-subject state.

**Acceptance criteria**

- [ ] Reset restores a consistent initial control state rather than leaving a hidden category/minimum active.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Leave a domain selected in a practice reset and demonstrate the inconsistent next filter.

---

<a id="issue-115"></a>

### [115. Sort existing subject cards by study minutes][roadmap-action-115]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js; reuse existing sort controls.

**Prerequisites:** [114. Reset all filter controls and restore catalog visibility](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-114).

**Steps**

1. Read getElementsByClassName, Array.from, sort, numeric comparison and appendChild in the teacher's sort helper.
2. Convert the current card collection to an array, compare parsed numeric minute values and append existing nodes in ascending order. Wire the ascending button.
3. Explain why appendChild moves the same nodes and why a live collection should not be reordered naively during traversal. Test decimals.

**Acceptance criteria**

- [ ] Ascending numeric order is correct, no cards are duplicated and existing filtering/checkbox DOM state is retained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Move existing card nodes after numeric sorting and verify that a checked checkbox remains the same DOM node.

---

<a id="issue-116"></a>

### [116. Break sort ties by name and support descending order][roadmap-action-116]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js.

**Prerequisites:** [115. Sort existing subject cards by study minutes](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-115).

**Steps**

1. Read the numeric inequality branch, localeCompare and semn direction argument.
2. Extend the existing comparator with normalized subject-name ordering when minutes are equal and reuse the same helper for descending order.
3. Test equal-minute names and decimal values; compare the lesson variant's parseInt conversion and explain its loss of fractions.

**Acceptance criteria**

- [ ] Both directions and the secondary name criterion work through the same helper, without a second card list.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Reverse the direction and explain why the alternate version's parseInt can lose decimal precision.

---

<a id="issue-117"></a>

### [117. Handle Alt+C and sum the visible subjects][roadmap-action-117]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js.

**Prerequisites:** [116. Break sort ties by name and support descending order](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-116).

**Steps**

1. Read the teacher's keyboard event fields and sum loop.
2. Handle the shortcut and sum the numeric minute values for visible cards. First inspect the value in a local development check.
3. Compare inline style.display with getComputedStyle in the alternate script and test after filtering/sorting. Account for browser/OS shortcut interception when testing.

**Acceptance criteria**

- [ ] The computed sum includes exactly the visible cards and keyboard event conditions can be explained.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** After filtering, calculate the visible-card sum manually and compare inline display with getComputedStyle.

---

<a id="issue-118"></a>

### [118. Insert one temporary total and remove it with a timer][roadmap-action-118]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse.js`.

**Our files for this step:** Edit resurse/js/produse.js; reuse the existing shortcut instruction element.

**Prerequisites:** [117. Handle Alt+C and sum the visible subjects](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-117).

**Steps**

1. Read createElement, innerHTML/text value assignment, ID guard, insertBefore and setTimeout/remove in the teacher's shortcut code.
2. Display the already computed total in a newly created paragraph at the corresponding location. Avoid adding another result while the current one exists.
3. Remove it after 2000ms and test repeated shortcut presses. Explain parentNode, nextElementSibling and the callback delay.

**Acceptance criteria**

- [ ] Only one temporary result exists at a time and it is removed without disturbing the original instruction or cards.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Filter the cards, calculate the expected total, and change the timeout.

---

<a id="issue-119"></a>

### [119. Save selected subject IDs in localStorage][roadmap-action-119]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse-cos.js`; `views/pagini/produse.ejs`.

**Our files for this step:** Create resurse/js/produse-cos.js; include it on views/pagini/produse.ejs.

**Prerequisites:** [118. Insert one temporary total and remove it with a timer](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-118); [053. Persist and restore the theme with localStorage](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-053).

**Steps**

1. Read the checkbox onchange handlers in produse-cos.js and the comma-separated ID representation.
2. Create the separate selection script on the catalog page. For each selection change, read/split the saved IDs, add with push or remove with indexOf/splice, and save with join.
3. Use stable checkbox values from database IDs and inspect the stored string while selecting/deselecting. This is not a checkout or a quantity system.

**Acceptance criteria**

- [ ] Selecting and deselecting updates the intended ID list without replacing unrelated preferences.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Select two IDs, remove one and explain the exact stored string.

---

<a id="issue-120"></a>

### [120. Restore selected checkboxes and tolerate absent IDs][roadmap-action-120]

**Type:** Website implementation.

**Stage:** Catalog JavaScript — build each interaction separately.

**Teacher files — references only:** `resurse/js/produse-cos.js`.

**Our files for this step:** Edit resurse/js/produse-cos.js.

**Prerequisites:** [119. Save selected subject IDs in localStorage](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-119).

**Steps**

1. Read the source's load listener, ternary default, split and attribute querySelector lookup.
2. On load, restore the boxes for saved IDs visible on the current catalog page. Guard lookups for IDs absent because of server-side semester filtering.
3. Reload, navigate between semester URLs and deselect an item to verify persistence. Keep this handler independent from the catalog script's own initialization.
4. Complete a combined check of the finished website against the active teacher templates: homepage section order and one FAQ, shared header/footer/head, secondary page, full and semester-filtered catalogs, every detail field, and defined error responses. Check desktop/1000px/700px/500px behavior, both media-caption languages, theme/cookie persistence, gallery sources/month rules, combined filters/reset/sort/temporary sum, and saved IDs across reload and semester navigation. Record the corresponding existing task for any mismatch and fix it before calling the implementation complete; do not add another feature or duplicate page.

**Acceptance criteria**

- [ ] Selections survive reload/navigation and absent IDs do not throw an error.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Save an ID absent from the current semester view, reload and explain the null querySelector guard.

---

<a id="issue-121"></a>

### [121. Study the unconnected calendar stylesheet with a small isolated fixture][roadmap-action-121]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `resurse/css/calendar.css`.

**Our files for this step:** Use an isolated local fixture; no class website feature or extra page.

**Prerequisites:** [023. Build the desktop homepage grid with named areas](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-023); [028. Style announcement dates with attribute and sibling selectors](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-028).

**Steps**

1. Inspect calendar.css and verify that the active teacher templates do not contain its calendar markup.
2. In a personal practice fixture, supply seven header cells and the .zi/.eveniment class combinations to exercise the seven-column grid and nth-child(n+8) conditions.
3. Change the header-cell count and explain the selector consequence. Do not publish a new calendar generator or event system.

**Acceptance criteria**

- [ ] The existing CSS example is understood without adding behavior absent from the teacher application.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change the first seven header cells and explain how the n+8 selector changes its targets.

---

<a id="issue-122"></a>

### [122. Compare the teacher's alternative CSS layout][roadmap-action-122]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `resurse/lectiile_urmatoare/css/general-v.css`; `resurse/lectiile_urmatoare/css/general1000-v.css`.

**Our files for this step:** Use a personal practice copy of the existing homepage and alternate stylesheets.

**Prerequisites:** [025. Adapt the layout at the small breakpoint](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-025); [039. Decorate the back-to-top control with a pseudo-element](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-039); [040. Style the named iframe tabs using flex and gradients](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-040); [047. Generate schedule row codes with counters and nth-child](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-047).

**Steps**

1. Read general-v.css and general1000-v.css from lectiile_urmatoare, which the active head does not load.
2. In a practice copy compare the two grid maps, spacing variables, Roman row-counter output, circular back-to-top control and row-reversed iframe layout.
3. Switch one stylesheet version at a time and explain what changes; keep one chosen active layout in the class website rather than adding a second homepage.

**Acceptance criteria**

- [ ] The unique mechanisms of the alternate source are exercised and identified as alternatives.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Swap only the alternate layout stylesheet and compare its grid map, Roman counter, circular top control and iframe direction.

---

<a id="issue-123"></a>

### [123. Practice the delayed heading animation in the alternate CSS][roadmap-action-123]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `resurse/lectiile_urmatoare/css/general-v.css`.

**Our files for this step:** Use the existing heading in a personal practice copy.

**Prerequisites:** [122. Compare the teacher's alternative CSS layout](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-122); [034. Animate submenu opening with keyframes](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-034).

**Steps**

1. Inspect misca_titlu, animation-delay, animation-fill-mode, opacity and translateX in general-v.css.
2. Exercise this animation on the existing heading in a personal copy. Predict its appearance before the delay, during the animation and after completion.
3. Change delay/fill-mode and explain how the initial hidden/translated state relates to the keyframe. Do not add a second title or page to our site.

**Acceptance criteria**

- [ ] The learner can modify every timing/state part of this source animation.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Change animation-delay and fill-mode; predict the heading before and after the animation.

---

<a id="issue-124"></a>

### [124. Study the unused ingredient JSON as grouped and indexed concept data][roadmap-action-124]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `resurse/lectiile_urmatoare/json/ingrediente.json`; `resurse/lectiile_urmatoare/json/anunturi.json`.

**Our files for this step:** Use a separate practice copy of the supplied JSON files.

**Prerequisites:** [086. Load the gallery filename, caption and month metadata](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-086); [096. Add concept arrays, boolean metadata and addition timestamps](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-096).

**Steps**

1. Read the groups array and ingredient-name dictionary in ingrediente.json.
2. In a practice copy map the same structures to concept groups and per-concept properties; retrieve a dictionary entry using a name from a group and change one nested number.
3. Inspect the empty anunturi.json and explain why no announcement loader, calculator or other feature can be inferred from these files alone.

**Acceptance criteria**

- [ ] Arrays, nested objects, keyed lookup and numeric values are understood without inventing a data-consuming feature.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Retrieve one dictionary entry through a group member's name and modify one nested value.

---

<a id="issue-125"></a>

### [125. Read the supplied roles and user-table schema][roadmap-action-125]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `utilizatori.sql`; `index.js`.

**Our files for this step:** Use a disposable database and a copy of utilizatori.sql; do not connect a new account system to the class site.

**Prerequisites:** [096. Add concept arrays, boolean metadata and addition timestamps](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-096).

**Steps**

1. In a disposable study database, read the roles enum and utilizatori table, including unique username, required fields, defaults, timestamp and nullable metadata.
2. Identify each constraint and compare its role with the catalog schema already implemented. Use clearly disposable values if testing constraints.
3. Confirm there are no active registration/login/mail-confirmation/session handlers in index.js. Do not build those flows from placeholder columns or menu links.

**Acceptance criteria**

- [ ] The supplied user schema is understood without pretending the archive contains working authentication.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Use disposable user rows to compare duplicate username, a missing required field and an omitted default role.

---

<a id="issue-126"></a>

### [126. Read the access-log table and its foreign-key relationship][roadmap-action-126]

**Type:** Practice in a separate local copy.

**Stage:** Remaining teacher examples — practice without new website features.

**Teacher files — references only:** `utilizatori.sql`; `index.js`.

**Our files for this step:** Use the same disposable database and supplied SQL file.

**Prerequisites:** [125. Read the supplied roles and user-table schema](https://github.com/infoid26/Website/wiki/Tehnici-Web-INFO-ID-2026#issue-125).

**Steps**

1. Read accesari and its nullable user_id REFERENCES utilizatori(id).
2. In the same disposable database, compare an anonymous row, a row referencing an existing user and a row referencing a nonexistent user.
3. Explain the timestamp default and why a table definition alone does not implement live visitor tracking. Inspect unused MongoDB/upload placeholders as preparatory code, not finished features.

**Acceptance criteria**

- [ ] Nullability and referential integrity are explained without adding tracking, MongoDB or uploads to our website.
- [ ] Explain the edited lines and complete the practice modification below on a personal copy of the teacher source.

**Practice modification in the teacher's project:** Attempt an access row with a nonexistent user ID and explain the foreign-key failure.

---

## Sources

The file paths in every task refer to the supplied exemplu_cofetarie_19_oct source. Generated Bootstrap CSS, backup outputs and the encoded file-URL HTML copy are outputs/earlier variants; their mechanisms are studied through their actual source tasks, not counted as new application features.

Implementation references for the same mechanisms: [node-postgres parameterized queries](https://node-postgres.com/features/queries), [Express 5 route matching](https://expressjs.com/en/guide/migrating-5/), [EJS](https://ejs.co/), [GitHub prefilled issue forms](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue#creating-an-issue-from-a-url-query).

<!-- roadmap-action-links:start -->
[roadmap-action-001]: https://github.com/infoid26/Website/issues/new?title=001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20001%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20existing%20index.html%20and%20faq.html%3B%20move%20existing%20css%2F%2C%20js%2F%20and%20images%2F%20into%20resurse%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20The%20existing%20class%20website%20and%20a%20personal%20local%20copy%20of%20the%20teacher%20project.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Locate%20index.html%2C%20faq.html%2C%20css%2F%2C%20js%2F%20and%20images%2F%20in%20our%20current%20website.%20Open%20both%20pages%20before%20moving%20anything%20and%20record%20which%20files%20each%20page%20loads.%0A2.%20Move%20the%20existing%20asset%20folders%20into%20resurse%2Fcss%2C%20resurse%2Fjs%20and%20resurse%2Fimagini.%20Keep%20filenames%2C%20variable%20names%20and%20function%20names%3B%20do%20not%20create%20EJS%20files.%20Keep%20orar.pdf%20where%20it%20is%20unless%20its%20move%20is%20explicitly%20included%20in%20this%20PR.%0A3.%20Update%20href%20and%20src%20paths%20in%20index.html%20and%20faq.html.%20Also%20check%20url%28...%29%20references%20inside%20moved%20CSS%3B%20image%20paths%20there%20are%20relative%20to%20the%20stylesheet.%0A4.%20Open%20both%20pages%20over%20the%20same%20kind%20of%20preview%20you%20used%20before%20the%20move%20and%20check%20styles%2C%20favicon%2C%20images%20and%20FAQ%20search.%20Fix%20missing%20asset%20requests.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20two%20current%20pages%20retain%20their%20behavior%20and%20every%20moved%20asset%20resolves.%20No%20views%2F%2C%20head.ejs%2C%20Express%20server%20or%20database%20is%20needed.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20relative%20asset%20path%2C%20inspect%20the%20failed%20request%2C%20then%20restore%20it.%0A
[roadmap-action-002]: https://github.com/infoid26/Website/issues/28
[roadmap-action-003]: https://github.com/infoid26/Website/issues/new?title=003.%20Build%20the%20welcome%20section%20using%20semantic%20headings&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20003%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20only%3A%20create%20the%20welcome%20section%20inside%20its%20existing%20main.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Replace%20the%20homepage%20construction%20placeholder%20with%20one%20welcome%20section%2C%20using%20hgroup%2C%20h2%2C%20a%20subtitle%20and%20introductory%20paragraphs.%20Retain%20the%20existing%20page%20h1.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20heading%20hierarchy%20follows%20the%20teacher%27s%20welcome%20example%20and%20the%20content%20describes%20our%20class%20without%20fabricated%20institutional%20claims.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20subtitle%20and%20explain%20the%20role%20of%20h1%2C%20h2%2C%20hgroup%20and%20p.%0A
[roadmap-action-004]: https://github.com/infoid26/Website/issues/new?title=004.%20Build%20the%20class%20activities%20section%20with%20articles%20and%20text%20semantics&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20004%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-004%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3A%20add%20article%20elements%20inside%20the%20class-activities%20section.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20the%20teacher%27s%20promotions%20articles%20into%20class%20study%20activities%20or%20opportunities%20supplied%20by%20the%20team.%20Use%20article%2C%20h3%2C%20ordered%20lists%2C%20b%2Fstrong%2C%20i%20with%20lang%2C%20abbr%20with%20title%2C%20and%20s%2Fins%20only%20where%20their%20meaning%20is%20justified.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20article%20has%20a%20heading%3B%20a%20genuine%20correction%20can%20demonstrate%20s%2Fins.%20No%20invented%20dates%2C%20discounts%2C%20scholarships%20or%20official%20facts%20are%20published.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20the%20semantic%20differences%20between%20b%2Fstrong%20and%20s%2Fins%3B%20modify%20one%20list%20and%20abbreviation.%0A
[roadmap-action-005]: https://github.com/infoid26/Website/issues/new?title=005.%20Add%20a%20subject%20overview%20with%20nested%20sections%20and%20lists&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20005%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-005%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3A%20add%20a%20short%20nested%20subject%20overview%3B%20the%20database%20catalog%20comes%20later.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20the%20homepage%20product%20overview%20into%20a%20short%20overview%20of%20subjects%20and%20concepts.%20Use%20nested%20sections%2C%20h3%20and%20unordered%20lists.%20This%20is%20an%20overview%2C%20distinct%20from%20the%20later%20full%20database%20catalog%2C%20as%20in%20the%20teacher%27s%20homepage%20and%20products%20page.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20overview%20groups%20team-confirmed%20content%20and%20does%20not%20duplicate%20the%20complete%20catalog%20or%20the%20FAQ.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20concept%20to%20one%20subject%20list%20and%20explain%20nested%20headings.%0A
[roadmap-action-006]: https://github.com/infoid26/Website/issues/36
[roadmap-action-007]: https://github.com/infoid26/Website/issues/new?title=007.%20Add%20dated%20class%20announcements%20with%20time%20elements&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20007%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3A%20add%20the%20dated%20announcements%20section.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20the%20announcements%20section%20into%20class%20notices.%20Use%20time%20with%20machine-readable%20datetime%2C%20strong%20and%20adjacent%20span%20elements%20as%20in%20the%20example.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Dates%20and%20notice%20text%20come%20from%20the%20team%3B%20the%20markup%20supports%20the%20teacher%27s%20later%20date%20attribute%20selectors.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20datetime%20independently%20of%20visible%20text%20and%20explain%20why%20both%20must%20agree.%0A
[roadmap-action-008]: https://github.com/infoid26/Website/issues/new?title=008.%20Move%20the%20existing%20FAQ%20into%20the%20homepage%2C%20matching%20the%20teacher%27s%20structure&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20008%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3B%20transfer%20content%20from%20faq.html%3B%20remove%20the%20obsolete%20dedicated%20page%20and%20its%20unused%20search%20script%20after%20transfer.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20only%20the%20index-intrebari%20section%20of%20the%20teacher%27s%20index.html%3A%20it%20contains%20native%20details%2Fsummary%20questions%20in%20the%20homepage.%0A2.%20Move%20agreed%20questions%20and%20answers%20from%20our%20faq.html%20into%20one%20section%20with%20id%20index-intrebari%20in%20index.html.%20Preserve%20native%20open%2Fclose%20behavior.%0A3.%20Replace%20the%20separate%20FAQ%20destination%20in%20the%20navigation%20with%20the%20homepage%20section%20anchor.%20Remove%20the%20FAQ%20search%20panel%2C%20category%20controls%2C%20sidebar%20and%20faq.js%20inclusion%20from%20the%20target%20page%2C%20since%20the%20teacher%20does%20not%20implement%20them.%0A4.%20After%20all%20intended%20FAQ%20content%20is%20transferred%20and%20links%20are%20updated%2C%20remove%20the%20obsolete%20standalone%20faq.html%20and%20unused%20FAQ-only%20search%20script.%20Do%20not%20rename%20reused%20functions%20as%20a%20substitute%20for%20removing%20unused%20features.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Questions%20appear%20exactly%20once%2C%20on%20index.html%2C%20and%20work%20without%20a%20custom%20FAQ%20script.%20A%20FAQ%20anchor%20scrolls%20to%20them.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20details%2Fsummary%20pair%20inside%20index-intrebari%20and%20change%20its%20answer%3B%20explain%20why%20no%20separate%20page%20or%20JavaScript%20handler%20is%20required.%0A
[roadmap-action-009]: https://github.com/infoid26/Website/issues/new?title=009.%20Add%20presentation%20figures%20and%20a%20static%20gallery&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20009%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3B%20add%20supplied%20presentation%20and%20gallery%20images%20under%20resurse%2Fimagini%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20figure%2C%20img%20and%20figcaption%20for%20presentation%20images%20and%20one%20static%20gallery.%20The%20teacher%20has%20three%20explicitly%20placed%20figures%20plus%20a%20fourth%20unassigned%20figure%20in%20the%20current%20version%3B%20study%20that%20distinction.%20Use%20supplied%20class-related%20images.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20meaningful%20image%20has%20suitable%20alt%20text%20and%20a%20caption.%20The%20presentation%20and%20gallery%20reuse%20images%20only%20when%20intentional%3B%20no%20second%20gallery%20page%20is%20created.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20caption%20and%20explain%20why%20the%20fourth%20figure%20does%20not%20have%20a%20named%20grid%20area.%0A
[roadmap-action-010]: https://github.com/infoid26/Website/issues/new?title=010.%20Use%20picture%20and%20source%20for%20responsive%20presentation%20images&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20010%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-010%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20presentation%20picture%20in%20index.html%3B%20add%20its%20actual%20image%20variants%20under%20resurse%2Fimagini%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B009.%20Add%20presentation%20figures%20and%20a%20static%20gallery%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Create%20suitable%20versions%20of%20one%20supplied%20presentation%20image.%20Add%20picture%20with%20ordered%20source%20elements%20and%20the%20teacher%27s%20700px%20and%201200px%20media%20conditions%2C%20followed%20by%20an%20img%20fallback.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Narrow%2C%20medium%20and%20wide%20viewports%20select%20the%20expected%20source%3B%20fallback%20alt%20text%20remains%20meaningful.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Swap%20source%20order%2C%20observe%20which%20rule%20wins%2C%20then%20restore%20it.%0A
[roadmap-action-011]: https://github.com/infoid26/Website/issues/new?title=011.%20Add%20the%20local%20video%20example%20with%20alternate%20formats&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20011%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3B%20add%20the%20supplied%20clip%20and%20available%20formats%20under%20resurse%2Fvideo%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20a%20team-supplied%20presentation%20or%20study%20clip%20to%20reproduce%20video%2C%20multiple%20source%20formats%2C%20playsinline%2C%20autoplay%2C%20loop%20and%20muted.%20Keep%20the%20markup%20separate%20from%20the%20later%20video%20decoration%20styles.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Available%20formats%20load%3B%20the%20muted%20loop%20behaves%20as%20intended%20in%20a%20browser%20that%20permits%20autoplay.%20The%20media%20type%20matches%20the%20actual%20file%20format.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20why%20muted%20matters%20for%20autoplay%20and%20change%20loop%20behavior.%0A
[roadmap-action-012]: https://github.com/infoid26/Website/issues/new?title=012.%20Add%20bilingual%20timed%20video%20captions&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20012%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-012%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fvideo%2Ftracks%2Fcaptions-ciocolata.vtt%60%3B%20%60resurse%2Fvideo%2Ftracks%2Fcaptions-ciocolata-en.vtt%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20captions%20for%20the%20supplied%20clip%20under%20resurse%2Fvideo%2Ftracks%2F%20and%20connect%20them%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B011.%20Add%20the%20local%20video%20example%20with%20alternate%20formats%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Write%20Romanian%20and%20English%20WebVTT%20captions%20for%20the%20chosen%20clip%20and%20connect%20them%20through%20track%2C%20kind%2C%20srclang%2C%20label%20and%20default.%20Study%20the%20embedded%20caption%20data%20URLs%20in%20the%20teacher%27s%20EJS%20page%20as%20an%20alternate%20representation.%0A2.%20Compare%20the%20Romanian%20cue%20setting%20line%3A0%20with%20the%20English%20track.%20Change%20cue%20placement%20in%20the%20personal%20teacher%20copy%2C%20and%20inspect%20how%20the%20same%20captions%20are%20represented%20as%20external%20WebVTT%20and%20embedded%20data%20URLs.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20tracks%20have%20valid%20timings%20and%20can%20be%20enabled%20during%20a%20temporary%20controls-enabled%20browser%20check.%20Avoid%20copying%20the%20teacher%27s%20image%2Fpng%20MIME%20label%20for%20WebVTT%20data.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20one%20cue%20boundary%20and%20explain%20the%20relationship%20between%20track%20and%20a%20VTT%20file.%0A
[roadmap-action-013]: https://github.com/infoid26/Website/issues/new?title=013.%20Switch%20embedded%20study%20videos%20through%20a%20named%20iframe&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20013%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-013%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3A%20add%20one%20named%20iframe%20and%20its%20study-video%20links.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20the%20recipe%20links%20into%20team-selected%20study%20video%20links.%20Use%20one%20iframe%20with%20a%20name%20and%20multiple%20anchors%20whose%20target%20matches%20it%3B%20preserve%20the%20teacher%27s%20mechanism%20without%20JavaScript.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20link%20changes%20the%20same%20embedded%20player%3B%20no%20extra%20video%20page%20or%20player%20is%20added.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20an%20anchor%20target%20and%20explain%20why%20it%20no%20longer%20updates%20the%20iframe.%0A
[roadmap-action-014]: https://github.com/infoid26/Website/issues/new?title=014.%20Extend%20footer%20links%20with%20address%20and%20downloadable%20content&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20014%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20footer%20of%20index.html%3B%20reuse%20community%20links%2C%20copyright%20and%20the%20approved%20downloadable%20asset.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Retain%20our%20existing%20community%20links%20and%20copyright.%20Add%20a%20legitimate%20contact%20address%2Fmailto%20or%20tel%20link%20where%20the%20team%20supplies%20one%2C%20and%20a%20same-origin%20download%20example%20using%20our%20existing%20schedule%20or%20an%20approved%20asset.%20Study%20the%20teacher%27s%20character%20entities.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20footer%20uses%20address%20appropriately%3B%20download%20has%20a%20meaningful%20filename%3B%20no%20fictitious%20email%20or%20phone%20is%20published.%20Correct%20tel%20syntax%20rather%20than%20copying%20the%20teacher%27s%20bare%20phone%20href.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20download%20filename%3B%20explain%20mailto%2C%20tel%2C%20download%2C%20%26lt%3B%20and%20%26copy%3B.%0A
[roadmap-action-015]: https://github.com/infoid26/Website/issues/new?title=015.%20Complete%20the%20favicon%20family%20and%20web%20manifest&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20015%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-015%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20HTML%20%E2%80%94%20existing%20static%20pages%20only.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fimagini%2Ffavicon%2Fsite.webmanifest%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20head%3B%20add%20the%20available%20favicon%20family%20and%20site.webmanifest%20under%20resurse%2Fimagini%2Ffavicon%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Extend%20the%20already%20completed%20favicon%20issue%20%2312%20with%20the%20teacher%27s%20PNG%2FSVG%2FICO%20links%2C%20apple-touch-icon%20and%20manifest%20where%20generated%20formats%20are%20available.%20Set%20our%20site%27s%20name%20and%20matching%20icon%20paths.%0A2.%20Read%20manifest%20name%2C%20short_name%2C%20icon%20sizes%2Ftype%2Fpurpose%2C%20theme_color%2C%20background_color%20and%20display.%20Explain%20these%20actual%20fields%20without%20adding%20a%20service%20worker%20or%20offline%20feature.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Existing%20favicon%20work%20is%20reused%3B%20every%20declared%20format%20exists%20and%20manifest%20paths%20resolve.%20A%20manifest%20does%20not%20imply%20an%20offline%20application.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20manifest%20icon%20path%20and%20locate%20the%20resulting%20failed%20request.%0A
[roadmap-action-016]: https://github.com/infoid26/Website/issues/new?title=016.%20Practice%20selectors%2C%20specificity%20and%20the%20CSS%20cascade&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20016%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Practice%20in%20a%20copy%20of%20index.html%20and%20our%20existing%20stylesheet%3B%20no%20new%20page%20or%20component.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20In%20a%20separate%20copy%2C%20inspect%20the%20teacher%27s%20commented%20h1%2C%20%23t%20and%20%21important%20examples%20in%20index.html%20and%20its%20loaded%20general.css.%20Identify%20selector%2C%20property%20and%20value.%0A2.%20Use%20the%20existing%20homepage%20heading%20to%20compare%20type%2C%20class%20and%20ID%20selectors%2C%20inheritance%20and%20two%20rules%20of%20equal%20specificity.%20Keep%20this%20a%20practice%20modification%20of%20the%20same%20heading.%0A3.%20Explain%20which%20declaration%20wins%20before%20viewing%20the%20result%2C%20including%20the%20difference%20between%20inline%20styles%2C%20linked%20CSS%2C%20source%20order%20and%20%21important.%20Apply%20the%20intended%20heading%20rule%20to%20our%20existing%20stylesheet%20without%20blanket%20%21important%20overrides.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20identify%20the%20winning%20declaration%20and%20show%20its%20source%20in%20browser%20developer%20tools.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Create%20two%20conflicting%20declarations%20for%20the%20same%20heading%2C%20predict%20the%20winner%20using%20specificity%2Fsource%20order%2C%20then%20toggle%20an%20inline%20declaration%20and%20%21important%20in%20the%20personal%20copy.%0A
[roadmap-action-017]: https://github.com/infoid26/Website/issues/new?title=017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20017%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20and%20resurse%2Fcss%2Fstyle.css%3B%20create%20or%20reuse%20component%20stylesheets%20for%20nav%2C%20orar%2C%20faq%2C%20galerie-statica%20and%20video.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B016.%20Practice%20selectors%2C%20specificity%20and%20the%20CSS%20cascade%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%29%3B%20%5B001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Separate%20navigation%2C%20schedule%2C%20homepage%20FAQ%2C%20gallery%20and%20video%20styles%20following%20the%20teacher%27s%20stylesheet%20responsibilities.%20Preserve%20existing%20names%20where%20they%20are%20reused.%20Use%20CSS%20imports%20and%20linked%20responsive%20files%20as%20in%20the%20teacher%27s%20project%3B%20record%20load%20order%20before%20moving%20rules.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%2C%20including%20its%20FAQ%20section%2C%20renders%20correctly.%20No%20stylesheet%20is%20renamed%20solely%20to%20match%20the%20teacher%3B%20the%20folder%20roles%20and%20CSS%20cascade%20are%20understood.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20one%20import%20and%20identify%20the%20affected%20component%3B%20explain%20why%20later%20rules%20can%20override%20earlier%20ones.%0A
[roadmap-action-018]: https://github.com/infoid26/Website/issues/new?title=018.%20Apply%20the%20box%20model%20and%20relative%20text%20units&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20018%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-018%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20and%20existing%20homepage%20wrappers.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20teacher%27s%20html%20font-size%2C%20h1%20size%20in%20rem%2C%20body%20padding%2C%20minimum%20width%20and%20the%20commented%20%23oarecare%20box%20example.%0A2.%20Apply%20margin%2C%20padding%2C%20border%2C%20width%2Fmin-width%20and%20box-sizing%20to%20our%20existing%20page%20wrappers.%20Calculate%20one%20total%20element%20width.%0A3.%20Use%20em%20and%20rem%20in%20a%20practice%20copy%20and%20change%20the%20root%20font%20size%20to%20explain%20which%20dimensions%20change.%20Keep%20the%20actual%20page%20values%20suitable%20for%20the%20same%20responsive%20structure.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Spacing%20is%20intentional%20and%20the%20author%20can%20explain%20the%20rendered%20width%20and%20the%20unit%20calculations.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20inheritance%20and%20rem%20versus%20em%3B%20calculate%20the%20rendered%20size%20of%20one%20element.%0A
[roadmap-action-019]: https://github.com/infoid26/Website/issues/new?title=019.%20Define%20reusable%20CSS%20theme%20variables&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20019%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B018.%20Apply%20the%20box%20model%20and%20relative%20text%20units%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-018%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Find%20custom%20properties%20defined%20on%20body%20and%20how%20var%28...%29%20is%20used%20in%20the%20teacher%27s%20general.css.%0A2.%20Define%20the%20class%20site%27s%20repeated%20colors%2C%20outer%20padding%20and%20internal%20spacing%20as%20variables%20in%20its%20current%20global%20stylesheet.%20Reuse%20existing%20custom-property%20names%20where%20present.%0A3.%20Replace%20repeated%20literal%20values%20with%20those%20variables%20and%20explain%20inheritance%20into%20nested%20sections.%20Give%20the%20base%20text%20color%20a%20real%20value%3B%20do%20not%20copy%20the%20circular%20--cl-text%3Avar%28--cl-text%29%20declaration.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20one%20variable%20updates%20all%20intended%20existing%20components%20without%20invalid%20computed%20values.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20inherited%20custom%20color%20on%20a%20wrapper%20and%20predict%20which%20descendants%20change%3B%20demonstrate%20and%20repair%20the%20circular%20text-color%20variable%20in%20the%20teacher%20copy.%0A
[roadmap-action-020]: https://github.com/infoid26/Website/issues/new?title=020.%20Load%20fonts%20and%20style%20heading%20typography&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20020%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20head%20and%20resurse%2Fcss%2Fstyle.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20preconnect%20and%20Google%20Fonts%20links%20in%20the%20teacher%27s%20static%20index.html%20and%20font-family%2Fweight%2Fsize%2Ftext-shadow%20in%20general.css.%0A2.%20Load%20the%20selected%20font%20in%20our%20static%20head%20and%20use%20a%20family%20that%20the%20link%20actually%20requests.%20Set%20the%20introductory%20text%20and%20heading%20typography%20using%20the%20same%20mechanisms.%0A3.%20Reproduce%20the%20heading%27s%20multiple%20text-shadow%20mechanism%20on%20the%20class%20title%3B%20inspect%20its%20fallback%20when%20the%20remote%20font%20is%20unavailable.%0A4.%20Inspect%20p.intro%20and%20its%20responsive%20text-align%2Ftext-align-last%20rules%20as%20part%20of%20the%20same%20typography%20component.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Fonts%20and%20fallback%20behavior%20are%20explained%3B%20font%20size%2Fweight%20and%20layered%20text%20shadows%20are%20visible%20on%20existing%20headings.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Temporarily%20remove%20the%20font%20link%20and%20explain%20the%20fallback%20font.%0A
[roadmap-action-021]: https://github.com/infoid26/Website/issues/new?title=021.%20Load%20the%20icon%20stylesheet%20used%20by%20the%20teacher&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20021%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-021%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20head%20and%20its%20existing%20navigation.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B020.%20Load%20fonts%20and%20style%20heading%20typography%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Find%20the%20Font%20Awesome%20stylesheet%20link%20and%20icon%20spans%20in%20the%20teacher%27s%20static%20menu.%0A2.%20Add%20that%20stylesheet%20mechanism%20to%20our%20static%20head%20and%20add%20the%20needed%20icon%20spans%20to%20the%20existing%20menu%2C%20retaining%20meaningful%20destinations.%0A3.%20Explain%20the%20difference%20between%20a%20CSS%20icon%20class%20and%20our%20existing%20img-based%20community%20links.%20Do%20not%20introduce%20another%20icon%20system.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20menu%20icon%20displays%20and%20the%20author%20can%20identify%20the%20resource%20that%20renders%20it.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20only%20the%20Font%20Awesome%20stylesheet%20and%20compare%20its%20menu%20icon%20with%20an%20ordinary%20img%3B%20restore%20the%20stylesheet.%0A
[roadmap-action-022]: https://github.com/infoid26/Website/issues/new?title=022.%20Layer%20a%20fixed%20background%20image%20and%20a%20gradient&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20022%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%3B%20use%20approved%20background%20assets%20already%20under%20resurse%2Fimagini%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20the%20teacher%27s%20multiple%20background-image%20layers%2C%20repeat%2C%20size%2C%20fixed%20attachment%20and%20translucent%20main%20background%20to%20approved%20class%20visuals.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20gradient%20and%20image%20are%20both%20visible%20and%20content%20remains%20readable%3B%20their%20layer%20order%20is%20explained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Reverse%20the%20background%20layers%20and%20change%20one%20gradient%20stop.%0A
[roadmap-action-023]: https://github.com/infoid26/Website/issues/new?title=023.%20Build%20the%20desktop%20homepage%20grid%20with%20named%20areas&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20023%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-023%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20and%20resurse%2Fcss%2Fstyle.css%3A%20place%20the%20existing%20homepage%20sections%20in%20one%20grid%20wrapper.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B004.%20Build%20the%20class%20activities%20section%20with%20articles%20and%20text%20semantics%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-004%29%3B%20%5B005.%20Add%20a%20subject%20overview%20with%20nested%20sections%20and%20lists%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-005%29%3B%20%5B006.%20Represent%20the%20class%20schedule%20as%20an%20HTML%20table%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-006%29%3B%20%5B007.%20Add%20dated%20class%20announcements%20with%20time%20elements%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%29%3B%20%5B008.%20Move%20the%20existing%20FAQ%20into%20the%20homepage%2C%20matching%20the%20teacher%27s%20structure%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%29%3B%20%5B009.%20Add%20presentation%20figures%20and%20a%20static%20gallery%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29%3B%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20three%20columns%2C%20grid-template-areas%2C%20grid-area%20and%20gaps%20for%20our%20homepage%20sections.%20Place%20the%20actual%20FAQ%20section%20in%20the%20index-intrebari%20named%20area%2C%20as%20in%20the%20teacher%27s%20homepage%3B%20do%20not%20substitute%20a%20link%20to%20a%20separate%20page.%20Account%20for%20the%20fourth%20figure%27s%20automatic%20placement.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Every%20included%20section%20has%20a%20deliberate%20position%3B%20no%20duplicated%20FAQ%20content%20is%20added.%20The%20author%20can%20map%20each%20child%20to%20the%20grid.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20announcements%20by%20editing%20only%20the%20grid%20area%20map.%0A
[roadmap-action-024]: https://github.com/infoid26/Website/issues/new?title=024.%20Adapt%20the%20homepage%20grid%20at%20the%20medium%20breakpoint&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20024%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-024%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral1000.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fcss%2Fgeneral1000.css%20and%20link%20it%20in%20index.html%20with%20the%20teacher%27s%20media%20condition.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B023.%20Build%20the%20desktop%20homepage%20grid%20with%20named%20areas%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-023%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Add%20the%20teacher%27s%201000px%20responsive%20stylesheet%20mechanism%3A%20two%20columns%2C%20rearranged%20areas%2C%20reduced%20root%20font%20size%20and%20outer%20padding%3B%20include%20the%20circular%20presentation-image%20treatment.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20At%20medium%20width%20the%20sections%20rearrange%20without%20changes%20to%20their%20HTML%3B%20the%20circular%20image%20styles%20apply%20only%20where%20intended.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20the%20schedule%20row%20and%20explain%20why%20media-specific%20CSS%20wins.%0A
[roadmap-action-025]: https://github.com/infoid26/Website/issues/new?title=025.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20025%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral700.css%60%3B%20%60resurse%2Fcss%2Fgalerie-statica-500.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fcss%2Fgeneral700.css%20and%20link%20it%20from%20index.html%3B%20adjust%20existing%20homepage%20responsive%20rules.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B024.%20Adapt%20the%20homepage%20grid%20at%20the%20medium%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-024%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Create%20and%20link%20the%20teacher%27s%20700px%20homepage%20stylesheet.%20Change%20the%20main%20section%20flow%20to%20block%20and%20adjust%20the%20root%20text%20size%20and%20spacing.%0A2.%20Keep%20the%20teacher%27s%20illustrated%20hiding%20of%20the%20decorated%20video%2Fiframe%20area%20at%20the%20corresponding%20breakpoints.%20Check%20the%20existing%20FAQ%20as%20part%20of%20the%20same%20homepage.%0A3.%20Test%20just%20above%2Fbelow%201000px%20and%20700px%20and%20inspect%20the%20minimum%20page%20width.%20The%20gallery-specific%20500px%20layout%20will%20be%20implemented%20with%20the%20gallery%20stylesheet%20in%20its%20own%20task.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20homepage%20follows%20the%20teacher%27s%20medium%2Fsmall%20layout%20mechanisms%20without%20a%20separate%20mobile%20page%20or%20duplicated%20FAQ.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20breakpoint%20and%20predict%20which%20styles%20now%20apply.%0A
[roadmap-action-026]: https://github.com/infoid26/Website/issues/new?title=026.%20Apply%20the%20teacher%27s%20decorative%20section%20border&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20026%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-026%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20and%20reuse%20an%20approved%20decorative%20image.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B023.%20Build%20the%20desktop%20homepage%20grid%20with%20named%20areas%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-023%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20section%20selector%20and%20border-image%20declaration%20in%20general.css.%0A2.%20Give%20our%20existing%20grid%20sections%20the%20corresponding%20ordinary%20border%20setup%20and%20an%20approved%20border%20image%2C%20using%20the%20teacher%27s%20slice%2Frepeat%20mechanism.%0A3.%20Change%20the%20slice%20or%20repeat%20setting%20in%20a%20practice%20copy%20and%20identify%20the%20effect%20without%20changing%20the%20section%20content.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20section%20border%20demonstrates%20border-image%20and%20falls%20back%20to%20an%20ordinary%20border%20when%20appropriate.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20a%20border-image%20with%20a%20normal%20border%20and%20explain%20the%20difference.%0A
[roadmap-action-027]: https://github.com/infoid26/Website/issues/new?title=027.%20Style%20nested%20overview%20sections%20with%20rounded%20borders%20and%20shadows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20027%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-027%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B026.%20Apply%20the%20teacher%27s%20decorative%20section%20border%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-026%29%3B%20%5B005.%20Add%20a%20subject%20overview%20with%20nested%20sections%20and%20lists%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-005%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%23produse%20section%20in%20the%20teacher%27s%20general.css.%0A2.%20Override%20the%20outer%20decorative%20border%20for%20nested%20subject-overview%20sections%3B%20add%20ordinary%20border%2C%20radius%2C%20spacing%20and%20box-shadow%20to%20those%20existing%20sections.%0A3.%20Check%20which%20selector%20applies%20to%20the%20outer%20section%20versus%20its%20nested%20sections.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20two%20section%20levels%20have%20the%20intended%20distinct%20styles%20without%20adding%20duplicate%20content.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20only%20the%20nested-section%20border%20override%20and%20explain%20why%20border-image%20must%20be%20disabled%20there.%0A
[roadmap-action-028]: https://github.com/infoid26/Website/issues/new?title=028.%20Style%20announcement%20dates%20with%20attribute%20and%20sibling%20selectors&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20028%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20and%20inspect%20existing%20time%2Fspan%20markup%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B007.%20Add%20dated%20class%20announcements%20with%20time%20elements%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%29%3B%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Apply%20datetime%20attribute%20substring%20selectors%20and%20adjacent-sibling%20selectors%20to%20selected%20announcement%20months.%20Use%20descendant%20and%20direct-child%20selectors%20where%20illustrated.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Only%20matching%20dates%20and%20their%20intended%20adjacent%20spans%20receive%20the%20styles.%20No%20JavaScript%20date%20filter%20is%20added.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20datetime%20month%20and%20explain%20why%20the%20neighboring%20span%20changes%20color.%0A
[roadmap-action-029]: https://github.com/infoid26/Website/issues/new?title=029.%20Position%20the%20introductory%20text%20and%20picture%20using%20float&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20029%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-029%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20and%20the%20existing%20introduction%20wrappers%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B010.%20Use%20picture%20and%20source%20for%20responsive%20presentation%20images%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-010%29%3B%20%5B022.%20Layer%20a%20fixed%20background%20image%20and%20a%20gradient%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20teacher%27s%20announcement%20and%20picture%20wrappers%20with%20float%3Aleft%2Fright%20and%20percentage%20widths.%0A2.%20Apply%20the%20corresponding%20floats%20and%20widths%20to%20our%20existing%20introduction%20and%20presentation%20image.%20Observe%20how%20text%20flows%20around%20the%20floated%20box.%0A3.%20Check%20the%20following%20separator%20and%20demonstrate%20why%20clear%20is%20needed.%20Keep%20the%20already%20built%20picture%20element.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20introduction%20flows%20around%20the%20picture%20and%20the%20author%20can%20explain%20float%20versus%20ordinary%20document%20flow.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20clear%20on%20the%20following%20separator%20and%20change%20one%20float%20width%3B%20explain%20the%20effect%20on%20document%20flow.%0A
[roadmap-action-030]: https://github.com/infoid26/Website/issues/new?title=030.%20Fade%20the%20presentation%20image%20using%20nested%20gradient%20masks&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20030%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-030%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20and%20existing%20presentation%20wrappers.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B029.%20Position%20the%20introductory%20text%20and%20picture%20using%20float%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-029%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%23dv-prezentare%20and%20%23dv-prezentare-1%3A%20the%20teacher%20uses%20two%20wrapper%20masks%20in%20different%20directions.%0A2.%20Add%20the%20same%20mask-image%2C%20mask-repeat%20and%20mask-size%20mechanisms%20to%20the%20existing%20presentation%20wrappers.%20Keep%20the%20floats%20from%20the%20preceding%20task.%0A3.%20Disable%20each%20mask%20separately%20in%20a%20practice%20copy%20to%20explain%20why%20both%20wrappers%20exist.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20image%20fades%20at%20the%20intended%20edges%3B%20no%20second%20presentation%20image%20or%20section%20is%20added.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20the%20horizontal%20and%20vertical%20masks%20separately%20and%20compare%20which%20image%20edges%20stop%20fading.%0A
[roadmap-action-031]: https://github.com/infoid26/Website/issues/new?title=031.%20Build%20the%20decorative%20separator%20with%20multiple%20repeating%20images&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20031%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-031%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20existing%20separator%20in%20index.html%20and%20its%20CSS%3B%20use%20approved%20decorative%20images.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B030.%20Fade%20the%20presentation%20image%20using%20nested%20gradient%20masks%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-030%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Adapt%20hr.prajituri%20with%20two%20approved%20images%2C%20independent%20background%20sizes%2C%20repeat-x%2Fspace%20and%20clear%3Aboth.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20separator%20is%20decorative%2C%20repeats%20as%20intended%20and%20clears%20the%20preceding%20floated%20content.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20background%20repeat%20mode%20and%20explain%20clear%3Aboth.%0A
[roadmap-action-032]: https://github.com/infoid26/Website/issues/new?title=032.%20Build%20the%20wrapping%20subject%20strip%20inside%20the%20welcome%20section&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20032%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-032%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60%3B%20%60resurse%2Fcss%2Fgeneral1000.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20existing%20welcome%20section%2C%20resurse%2Fcss%2Fstyle.css%20and%20resurse%2Fcss%2Fgeneral1000.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29%3B%20%5B024.%20Adapt%20the%20homepage%20grid%20at%20the%20medium%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-024%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Find%20.intro-oferte%20in%20the%20teacher%27s%20index.html%2C%20general.css%20and%20general1000.css.%0A2.%20Add%20the%20corresponding%20short%20subject%20labels%20to%20our%20existing%20welcome%20section%20and%20use%20display%3Aflex%20with%20flex-wrap%2C%20label%20widths%2C%20margins%20and%20line-height.%0A3.%20Reduce%20the%20label%20sizes%20at%20the%20medium%20breakpoint%20as%20in%20the%20teacher%27s%20example.%20Keep%20these%20as%20introductory%20labels%2C%20not%20another%20full%20catalog.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20strip%20wraps%20and%20changes%20size%20with%20the%20existing%20breakpoint%2C%20demonstrating%20a%20distinct%20flex%20example%20present%20in%20the%20teacher%27s%20homepage.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20flex-wrap%2C%20narrow%20the%20viewport%20and%20then%20restore%20wrapping%3B%20explain%20the%20medium-width%20label%20sizing.%0A
[roadmap-action-033]: https://github.com/infoid26/Website/issues/new?title=033.%20Adapt%20the%20existing%20desktop%20menu%20to%20the%20teacher%27s%20sizing%20variables&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20033%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-033%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fnav.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20existing%20navigation%20in%20index.html%20and%20resurse%2Fcss%2Fnav.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B021.%20Load%20the%20icon%20stylesheet%20used%20by%20the%20teacher%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-021%29%3B%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29%3B%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Reshape%20our%20existing%20navigation%20to%20follow%20the%20teacher%27s%20arrangement%3A%20navigation%20before%20the%20header%2C%20a%20homepage%20submenu%20with%20section%20anchors%20including%20FAQ%2C%20a%20secondary-page%20menu%2C%20and%20a%20catalog%20menu.%20Use%20the%20teacher%27s%20width%2Fheight%20variables%2C%20line-height%2C%20list%20reset%20and%20flex%20arrangement.%20Community%20URLs%20remain%20footer%20content%3B%20no%20separate%20FAQ%20menu%20destination%20remains.%0A2.%20Preserve%20the%20navigation-before-header%20order%2C%20menu%2Fsubmenu%20nesting%20and%20placeholder-versus-working-link%20distinction.%20Do%20not%20turn%20the%20registration%2Fcontact%20placeholders%20or%20missing%20about-section%20anchors%20into%20invented%20application%20pages.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Menu%20groups%20follow%20the%20teacher%27s%20page%2Fsection%20organization%2C%20the%20homepage%20FAQ%20link%20targets%20its%20section%2C%20and%20shared%20variables%20control%20sizing.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20button%20height%20and%20explain%20why%20line-height%20also%20matters.%0A
[roadmap-action-034]: https://github.com/infoid26/Website/issues/new?title=034.%20Animate%20submenu%20opening%20with%20keyframes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20034%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-034%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fnav.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fnav.css%20only%3B%20animate%20the%20existing%20submenu.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B033.%20Adapt%20the%20existing%20desktop%20menu%20to%20the%20teacher%27s%20sizing%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-033%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Add%20scaleY%2C%20transform-origin%2C%20opacity%2C%20animation%20duration%20and%20transitions%20from%20the%20teacher%27s%20submenu%20example%20to%20our%20existing%20submenus.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Opening%20a%20submenu%20animates%20from%20its%20top%20edge%20and%20layers%20correctly%20above%20page%20content.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20transform-origin%20and%20duration%2C%20then%20distinguish%20animation%20from%20transition.%0A
[roadmap-action-035]: https://github.com/infoid26/Website/issues/new?title=035.%20Switch%20menu%20labels%20to%20icons%20at%20medium%20widths&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20035%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-035%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fnav1000.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20menu%20text%2Ficon%20wrappers%3B%20create%20resurse%2Fcss%2Fnav1000.css%20and%20link%20it%20from%20the%20static%20head.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B021.%20Load%20the%20icon%20stylesheet%20used%20by%20the%20teacher%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-021%29%3B%20%5B033.%20Adapt%20the%20existing%20desktop%20menu%20to%20the%20teacher%27s%20sizing%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-033%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20separate%20text%2Ficon%20representations%20and%20the%20teacher%27s%201000px%20stylesheet%20rules%3B%20reuse%20existing%20labels%20and%20destinations.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20At%20medium%20widths%20the%20intended%20icons%20replace%20text%20while%20their%20destination%20and%20accessible%20meaning%20remain%20clear.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20display%3Anone%20and%20change%20the%20medium%20menu%20width%20variable.%0A
[roadmap-action-036]: https://github.com/infoid26/Website/issues/new?title=036.%20Open%20and%20close%20the%20small-screen%20menu%20using%20a%20checkbox&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20036%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-036%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fnav700.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%3B%20create%2Flink%20resurse%2Fcss%2Fnav700.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B035.%20Switch%20menu%20labels%20to%20icons%20at%20medium%20widths%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-035%29%3B%20%5B025.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20label%20for%3Dch-menu%2C%20input%23ch-menu%20and%20the%20following%20ul.meniu%20in%20the%20teacher%27s%20static%20index.html.%0A2.%20Add%20the%20same%20checkbox%2Flabel%20mechanism%20around%20our%20existing%20menu.%20Use%20the%20700px%20stylesheet%20to%20display%20the%20hamburger%20and%20hide%20the%20menu%20by%20default.%0A3.%20Use%20the%20%3Achecked%20%2B%20ul%20selector%20to%20reveal%20the%20menu%20and%20position%20it%20over%20the%20page%2C%20without%20JavaScript.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Clicking%20the%20hamburger%20opens%2Fcloses%20the%20same%20menu%20at%20small%20width%3B%20DOM%20order%20and%20label%20association%20are%20explained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20how%20label%20toggles%20the%20checkbox%20and%20why%20DOM%20order%20matters%20for%20the%20%2B%20selector.%0A
[roadmap-action-037]: https://github.com/infoid26/Website/issues/new?title=037.%20Animate%20the%20small-screen%20menu%20opening&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20037%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-037%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fnav700.css%60%3B%20%60resurse%2Fcss%2Fnav.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fnav700.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B036.%20Open%20and%20close%20the%20small-screen%20menu%20using%20a%20checkbox%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-036%29%3B%20%5B034.%20Animate%20submenu%20opening%20with%20keyframes%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-034%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20afis_meniu%20in%20nav700.css%20and%20the%20separate%20afis_submeniu%20animation.%0A2.%20Add%20scale%280%2C0%29%20to%20scale%281%2C1%29%2C%20opacity%2C%20transform-origin%2C%20duration%20and%20iteration%20settings%20to%20our%20existing%20mobile%20menu.%0A3.%20Compare%20the%20whole-menu%20animation%20with%20the%20submenu%27s%20scaleY%20animation%20in%20a%20practice%20copy.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20checkbox%20menu%20still%20works%20and%20the%20author%20can%20explain%20both%20distinct%20animations.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20how%20label%20toggles%20the%20checkbox%20and%20why%20DOM%20order%20matters%20for%20the%20%2B%20selector.%0A
[roadmap-action-038]: https://github.com/infoid26/Website/issues/new?title=038.%20Create%20the%20back-to-top%20anchor%20and%20CSS%20triangle&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20038%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-038%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20footer%20and%20resurse%2Fcss%2Fstyle.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B014.%20Extend%20footer%20links%20with%20address%20and%20downloadable%20content%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%29%3B%20%5B018.%20Apply%20the%20box%20model%20and%20relative%20text%20units%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-018%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%23link-top%20and%20%23triunghi%20in%20the%20teacher%27s%20static%20homepage%20and%20general.css.%0A2.%20Add%20one%20top%20anchor%20to%20our%20footer%2C%20position%20its%20box%20with%20fixed%2C%20and%20position%20its%20zero-sized%20triangle%20with%20absolute%20and%20borders.%0A3.%20Explain%20how%20fixed%20placement%20differs%20from%20absolute%20placement%20and%20test%20the%20link%20while%20scrolling.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20existing%20page%20has%20one%20working%20back-to-top%20control%20and%20its%20border%20triangle%20is%20understood.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20triangle%20borders%20and%20explain%20fixed%20versus%20absolute%20positioning.%0A
[roadmap-action-039]: https://github.com/infoid26/Website/issues/new?title=039.%20Decorate%20the%20back-to-top%20control%20with%20a%20pseudo-element&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20039%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-039%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B038.%20Create%20the%20back-to-top%20anchor%20and%20CSS%20triangle%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-038%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%23triunghi%3A%3Aafter%2C%20the%20inset%20box%20shadow%2C%20opacity%20and%20hover%20rules.%0A2.%20Add%20the%20teacher%27s%20pseudo-element%20image%20decoration%20and%20corresponding%20visual%20treatment%20to%20the%20control%20already%20built.%0A3.%20Change%20pseudo-element%20placement%20and%20hover%20opacity%20in%20a%20practice%20copy%20without%20adding%20another%20control.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20control%20demonstrates%20generated%20content%2C%20positioning%2C%20background%20clipping%20and%20hover%20styling.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20triangle%20borders%20and%20explain%20fixed%20versus%20absolute%20positioning.%0A
[roadmap-action-040]: https://github.com/infoid26/Website/issues/new?title=040.%20Style%20the%20named%20iframe%20tabs%20using%20flex%20and%20gradients&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20040%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-040%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fstyle.css%20for%20the%20existing%20iframe%20container%20and%20its%20links.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B013.%20Switch%20embedded%20study%20videos%20through%20a%20named%20iframe%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-013%29%3B%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20flex-direction%2C%20block%20links%2C%20rounded%20top%20corners%2C%20gradient%20backgrounds%20and%20hover%20transitions%20for%20the%20existing%20named-iframe%20links.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20tabs%20still%20switch%20the%20same%20iframe%20and%20exhibit%20the%20teacher%27s%20visual%20mechanisms%3B%20small-screen%20behavior%20follows%20the%20responsive%20issue.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20flex-direction%20and%20explain%20the%20visual%20order%20without%20changing%20HTML.%0A
[roadmap-action-041]: https://github.com/infoid26/Website/issues/new?title=041.%20Lay%20out%20the%20static%20gallery%20with%20grid&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20041%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-041%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgalerie-statica.css%60%3B%20%60resurse%2Fcss%2Fgalerie-statica-500.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%2Fedit%20resurse%2Fcss%2Fgalerie-statica.css%20and%20galerie-statica-500.css%3B%20link%20them%20from%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B009.%20Add%20presentation%20figures%20and%20a%20static%20gallery%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29%3B%20%5B025.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20galerie-statica.css%20and%20its%20500px%20override.%0A2.%20Put%20our%20existing%20gallery%20figures%20in%20a%20three-column%20grid%20with%20row%2Fcolumn%20gaps%20and%20responsive%20image%20widths.%0A3.%20Switch%20the%20same%20gallery%20to%20block%20flow%20at%20the%20teacher%27s%20small%20breakpoint%20and%20inspect%20CSS%20loading%20order.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20One%20gallery%20changes%20layout%20at%20the%20defined%20breakpoint%20without%20duplicate%20figure%20content.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Predict%20the%20first%20two%20caption%20prefixes%3B%20change%20the%20counter%20style.%0A
[roadmap-action-042]: https://github.com/infoid26/Website/issues/new?title=042.%20Number%20gallery%20captions%20with%20CSS%20counters&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20042%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-042%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fgalerie-statica.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fgalerie-statica.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B041.%20Lay%20out%20the%20static%20gallery%20with%20grid%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-041%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20teacher%27s%20counter%20reset%20of%203%2C%20increment%20of%202%20and%20upper-alpha%20figcaption%3A%3Abefore%20content.%0A2.%20Add%20the%20same%20counter%20mechanism%20to%20our%20existing%20gallery%20captions%2C%20without%20adding%20numbers%20to%20the%20HTML.%0A3.%20Predict%20the%20first%20two%20labels%20and%20experiment%20with%20decimal%20and%20alphabetic%20styles%20in%20a%20practice%20copy.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Caption%20labels%20come%20from%20CSS%20counters%20and%20the%20unusual%20start%2Fincrement%20values%20can%20be%20explained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Predict%20the%20first%20two%20caption%20prefixes%3B%20change%20the%20counter%20style.%0A
[roadmap-action-043]: https://github.com/infoid26/Website/issues/new?title=043.%20Style%20the%20native%20homepage%20FAQ%20summaries%20and%20answers&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20043%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Ffaq.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Ffaq.css%20and%20its%20import%2Flink%3B%20reuse%20the%20FAQ%20section%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B008.%20Move%20the%20existing%20FAQ%20into%20the%20homepage%2C%20matching%20the%20teacher%27s%20structure%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%29%3B%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20teacher%27s%20FAQ%20summary%20border%2C%20spacing%2C%20marker%20removal%20and%20answer%20border.%0A2.%20Replace%20obsolete%20dedicated-page%20FAQ%20styles%20with%20rules%20scoped%20to%20our%20homepage%20section.%20Keep%20the%20native%20details%2Fsummary%20elements.%0A3.%20Check%20the%20homepage%20at%20all%20existing%20widths%3B%20there%20is%20no%20FAQ%20search%20or%20separate%20FAQ%20layout.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Questions%20remain%20on%20the%20homepage%20and%20the%20native%20disclosure%20interaction%20works%20without%20a%20custom%20script.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20counter%20placement%20and%20explain%20why%20hidden%20questions%20may%20affect%20numbering.%0A
[roadmap-action-044]: https://github.com/infoid26/Website/issues/new?title=044.%20Generate%20the%20FAQ%20question%20numbers%20with%20CSS&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20044%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Ffaq.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Ffaq.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B043.%20Style%20the%20native%20homepage%20FAQ%20summaries%20and%20answers%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20counter-reset%20on%20%23index-intrebari%20and%20counter-increment%2Fcontent%20on%20summary%3A%3Aafter.%0A2.%20Add%20positioned%20generated%20number%20badges%20to%20the%20summaries%20already%20styled.%20Remove%20any%20duplicate%20hardcoded%20question%20numbering.%0A3.%20Change%20the%20reset%20value%20in%20a%20practice%20copy%20and%20predict%20the%20badges.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20FAQ%20is%20numbered%20once%20through%20CSS.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20counter%20placement%20and%20explain%20why%20hidden%20questions%20may%20affect%20numbering.%0A
[roadmap-action-045]: https://github.com/infoid26/Website/issues/new?title=045.%20Rotate%20the%20FAQ%20marker%20when%20a%20question%20opens&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20045%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-045%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Ffaq.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Ffaq.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B044.%20Generate%20the%20FAQ%20question%20numbers%20with%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20summary%3A%3Abefore%2C%20its%20background%20image%20and%20the%20details%5Bopen%5D%20selector.%0A2.%20Add%20the%20image%20marker%20and%20rotateZ%20state%20change%20to%20our%20existing%20summaries.%0A3.%20Explain%20%3A%3Abefore%20versus%20%3A%3Aafter%20and%20the%20role%20of%20the%20open%20attribute%20by%20toggling%20one%20question.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Opening%20a%20question%20rotates%20its%20existing%20marker%20and%20leaves%20generated%20numbering%20intact.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20counter%20placement%20and%20explain%20why%20hidden%20questions%20may%20affect%20numbering.%0A
[roadmap-action-046]: https://github.com/infoid26/Website/issues/new?title=046.%20Style%20the%20existing%20schedule%20table&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20046%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-046%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Forar.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%2Fedit%20resurse%2Fcss%2Forar.css%20and%20link%2Fimport%20it.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B006.%20Represent%20the%20class%20schedule%20as%20an%20HTML%20table%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-006%29%3B%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%23orar%20flex%20centering%2C%20border-collapse%2C%20cell%20borders%2C%20padding%20and%20alignment.%0A2.%20Apply%20those%20mechanisms%20to%20our%20actual%20HTML%20schedule%20table%2C%20preserving%20its%20row%20spans%20and%20real%20values.%0A3.%20Check%20which%20cells%20are%20shared%20by%20rowspan%20before%20changing%20borders%20or%20widths.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20schedule%20is%20readable%20and%20properly%20aligned%20without%20replacing%20its%20HTML%20table%20with%20an%20image.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20reset%20position%20and%20predict%20the%20resulting%20row%20codes.%0A
[roadmap-action-047]: https://github.com/infoid26/Website/issues/new?title=047.%20Generate%20schedule%20row%20codes%20with%20counters%20and%20nth-child&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20047%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Forar.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Forar.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B046.%20Style%20the%20existing%20schedule%20table%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-046%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20row%20counter%2C%20first-child%20generated%20content%2C%20reset%20at%20row%20six%20and%20prefix%20variable%20changes.%0A2.%20Implement%20generated%20codes%20for%20the%20grouping%20that%20our%20real%20schedule%20uses.%20In%20a%20practice%20copy%20reproduce%20the%20teacher%27s%20weekday%2Fweekend%20reset%20exactly.%0A3.%20Explain%20why%20rowspan%20does%20not%20change%20the%20count%20of%20tr%20elements%20and%20test%20a%20reset%20boundary.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20code%20column%20is%20generated%20in%20CSS%20and%20both%20reset%20and%20grouping%20conditions%20can%20be%20explained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20reset%20position%20and%20predict%20the%20resulting%20row%20codes.%0A
[roadmap-action-048]: https://github.com/infoid26/Website/issues/new?title=048.%20Position%20the%20local%20video%20inside%20its%20decorative%20wrapper&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20048%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-048%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60resurse%2Fcss%2Fvideo.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20existing%20video%20wrappers%20in%20index.html%3B%20create%2Fedit%20resurse%2Fcss%2Fvideo.css.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B011.%20Add%20the%20local%20video%20example%20with%20alternate%20formats%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%29%3B%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20relative%20container%2C%20absolute%20centering%20wrapper%20and%20flex%20centering%20in%20video.css.%0A2.%20Use%20the%20teacher%27s%20wrapper%20structure%20around%20our%20existing%20local%20video%20and%20approved%20decorative%20image.%0A3.%20Explain%20each%20wrapper%27s%20positioning%20reference%20and%20inspect%20its%20size%20before%20adding%20transformations.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20original%20single%20video%20is%20centered%20in%20the%20intended%20composition.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20rotateX%20and%20explain%20the%20stacking%20and%20positioning%20of%20each%20wrapper.%0A
[roadmap-action-049]: https://github.com/infoid26/Website/issues/new?title=049.%20Add%20the%20video%20transformations%2C%20clipping%20and%20shadow&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20049%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-049%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fvideo.css%60%3B%20%60resurse%2Fcss%2Fgeneral1000.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fvideo.css%20and%20the%20existing%20responsive%20stylesheet.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B048.%20Position%20the%20local%20video%20inside%20its%20decorative%20wrapper%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-048%29%3B%20%5B025.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20rotateX%20on%20the%20decorative%20image%2C%20overflow%20clipping%2C%20radius%2C%20pseudo-element%20shadow%20and%20the%201000px%20rule.%0A2.%20Apply%20those%20mechanisms%20to%20the%20already%20positioned%20composition%3B%20retain%20the%20existing%20responsive%20hiding%20behavior.%0A3.%20Adjust%20rotateX%20and%20disable%20overflow%20in%20a%20practice%20copy%20to%20explain%20their%20effects.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20One%20video%20composition%20demonstrates%20transforms%2C%20clipping%2C%20stacking%20and%20the%20teacher%27s%20width-dependent%20treatment.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20rotateX%20and%20explain%20the%20stacking%20and%20positioning%20of%20each%20wrapper.%0A
[roadmap-action-050]: https://github.com/infoid26/Website/issues/new?title=050.%20Style%20video%20captions%20with%20cue%20selectors&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20050%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-050%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20CSS%20%E2%80%94%20style%20the%20same%20static%20homepage.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fvideo.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fcss%2Fvideo.css%3B%20enable%20captions%20during%20the%20manual%20check.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B012.%20Add%20bilingual%20timed%20video%20captions%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-012%29%3B%20%5B049.%20Add%20the%20video%20transformations%2C%20clipping%20and%20shadow%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-049%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20%3A%3Acue%20to%20style%20caption%20background%2C%20color%20and%20font%20size%2C%20including%20the%20teacher%27s%201000px%20media%20variation.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20When%20captions%20are%20enabled%2C%20both%20language%20tracks%20use%20the%20intended%20cue%20style.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20only%20caption%20text%20color%20and%20explain%20why%20an%20ordinary%20p%20selector%20cannot%20style%20the%20cues.%0A
[roadmap-action-051]: https://github.com/infoid26/Website/issues/new?title=051.%20Read%20the%20teacher%27s%20event%20handlers%20and%20practice%20basic%20DOM%20operations&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20051%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Fjs%2Fschimba_tema.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20separate%20local%20practice%20copy%20of%20our%20heading%20and%20the%20teacher%27s%20script%3B%20do%20not%20add%20a%20demo%20page%20to%20the%20published%20website.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003.%20Build%20the%20welcome%20section%20using%20semantic%20headings%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20In%20a%20personal%20practice%20copy%2C%20read%20the%20beginning%20of%20resurse%2Fjs%2Fproduse.js%3A%20the%20two%20assignments%2C%20a%20function%20assigned%20to%20window.onload%2C%20getElementById%20and%20the%20innerHTML%20heading%20change.%20Use%20the%20actual%20file%20resurse%2Fjs%2Fproduse.js%2C%20not%20a%20new%20library.%0A2.%20Explain%20variables%2C%20strings%2C%20function%20bodies%2C%20object%20properties%20and%20function%20calls%20on%20this%20small%20excerpt.%20Run%20only%20the%20excerpt%20against%20a%20minimal%20copy%20of%20the%20existing%20heading%2C%20not%20the%20entire%20catalog%20script%20on%20a%20page%20without%20catalog%20controls.%0A3.%20Compare%20window.onload%20assignment%20with%20two%20addEventListener%20handlers%2C%20then%20load%20versus%20DOMContentLoaded.%20Compare%20innerHTML%20with%20textContent%20and%20keep%20the%20demonstration%20heading%20change%20out%20of%20the%20published%20homepage.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20explain%20when%20a%20handler%20runs%2C%20why%20two%20onload%20assignments%20overwrite%20each%20other%20and%20why%20missing%20DOM%20elements%20cause%20errors.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Register%20two%20onload%20assignments%2C%20then%20two%20listeners%2C%20and%20describe%20the%20result.%0A
[roadmap-action-052]: https://github.com/infoid26/Website/issues/new?title=052.%20Switch%20light%20and%20dark%20themes%20through%20a%20button%20event&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20052%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-052%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fschimba_tema.js%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20to%20add%20the%20theme%20button%3B%20create%20the%20theme%20event%20script%20under%20resurse%2Fjs%2F%20and%20load%20it%20at%20a%20suitable%20time.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B051.%20Read%20the%20teacher%27s%20event%20handlers%20and%20practice%20basic%20DOM%20operations%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%29%3B%20%5B019.%20Define%20reusable%20CSS%20theme%20variables%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Add%20one%20theme%20button%20and%20a%20DOMContentLoaded%20handler.%20Use%20getElementById%20and%20classList.toggle%20on%20body.dark%2C%20starting%20with%20event%20handling%20and%20conditions%20before%20persistence.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20button%20toggles%20both%20color%20and%20background%20variables.%20One%20listener%20owns%20the%20button%3B%20it%20coexists%20with%20the%20teacher%27s%20other%20page%20scripts.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20browser%20versus%20server%20JavaScript%3B%20change%20one%20dark-theme%20variable.%0A
[roadmap-action-053]: https://github.com/infoid26/Website/issues/new?title=053.%20Persist%20and%20restore%20the%20theme%20with%20localStorage&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20053%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-053%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Ftema.js%60%3B%20%60resurse%2Fjs%2Fschimba_tema.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Ftema.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20our%20theme%20script%20and%20its%20loading%20location%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B052.%20Switch%20light%20and%20dark%20themes%20through%20a%20button%20event%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-052%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Save%20the%20dark%20preference%20using%20setItem%2FremoveItem%20and%20restore%20it%20when%20the%20body%20exists.%20Compare%20the%20teacher%27s%20active%20split%20scripts%20with%20the%20alternate%20combined%20script%2C%20using%20only%20one%20implementation%20in%20our%20site.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Theme%20choice%20survives%20reload%20and%20navigation.%20Stored%20strings%20and%20CSS%20body%20classes%20are%20distinguished%3B%20no%20duplicate%20click%20handlers%20are%20installed.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Delete%20the%20stored%20preference%20in%20browser%20tools%20and%20predict%20the%20next%20load.%0A
[roadmap-action-054]: https://github.com/infoid26/Website/issues/new?title=054.%20Create%20an%20expiring%20cookie%20with%20Date%20and%20document.cookie&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20054%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-054%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fjs%2Fcookies.js%3B%20load%20it%20from%20index.html%20for%20the%20practice%20check.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B051.%20Read%20the%20teacher%27s%20event%20handlers%20and%20practice%20basic%20DOM%20operations%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20setCookie%20in%20the%20teacher%27s%20cookies.js.%20Explain%20function%20parameters%2C%20milliseconds%2C%20Date.getTime%2FsetTime%20and%20toUTCString.%0A2.%20Create%20the%20same%20named%20helper%20in%20our%20cookies.js%20and%20use%20one%20temporary%20practice%20cookie%20to%20inspect%20the%20browser%27s%20cookie%20storage%20over%20HTTP.%0A3.%20Explain%20that%20document.cookie%20writes%20a%20cookie%20rather%20than%20replacing%20all%20cookies.%20For%20our%20shared%20pages%2C%20keep%20cookie%20path%20behavior%20consistent%20across%20routes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20short-lived%20cookie%20appears%20with%20its%20expected%20value%20and%20expiry%3B%20no%20banner%20is%20added%20in%20this%20step.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Create%20a%20cookie%20with%20a%20different%20duration%20and%20calculate%20its%20expiry%20from%20Date.getTime%20before%20checking%20storage.%0A
[roadmap-action-055]: https://github.com/infoid26/Website/issues/new?title=055.%20Read%20a%20named%20cookie%20from%20the%20cookie%20string&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20055%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-055%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fcookies.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B054.%20Create%20an%20expiring%20cookie%20with%20Date%20and%20document.cookie%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-054%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20getCookie%20in%20the%20teacher%27s%20cookies.js.%20Split%20the%20cookie%20string%20at%20semicolons%20and%20explain%20leading%20spaces.%0A2.%20Implement%20name%20matching%20with%20trim%20and%20startsWith%2C%20split%20name%2Fvalue%2C%20return%20the%20found%20value%20and%20return%20null%20if%20absent.%0A3.%20Use%20two%20cookies%20in%20a%20local%20practice%20check%20so%20finding%20the%20second%20one%20cannot%20accidentally%20depend%20on%20ordering.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Reading%20an%20existing%20name%20returns%20its%20value%20and%20an%20absent%20name%20returns%20null.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Retrieve%20the%20second%20of%20two%20cookies%20and%20then%20an%20absent%20name%3B%20explain%20trim%2C%20startsWith%20and%20return%20null.%0A
[roadmap-action-056]: https://github.com/infoid26/Website/issues/new?title=056.%20Delete%20a%20cookie%20by%20expiring%20it&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20056%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-056%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fcookies.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B055.%20Read%20a%20named%20cookie%20from%20the%20cookie%20string%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-055%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20deleteCookie%20and%20explain%20why%20a%20past%2Fcurrent%20expiry%20removes%20a%20matching%20cookie.%0A2.%20Implement%20the%20same%20helper%20and%20remove%20the%20practice%20cookie%20using%20matching%20name%2Fpath%20scope.%0A3.%20Compare%20clearing%20localStorage%20with%20expiring%20a%20cookie%2C%20and%20explain%20why%20merely%20hiding%20a%20banner%20does%20not%20remove%20either%20stored%20value.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20practice%20cookie%20is%20removed%20and%20missing-cookie%20reads%20still%20return%20null.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Expire%20one%20practice%20cookie%20with%20matching%20path%20and%20explain%20why%20a%20different%20path%20can%20leave%20another%20cookie%20unaffected.%0A
[roadmap-action-057]: https://github.com/infoid26/Website/issues/new?title=057.%20Hide%20the%20school-project%20banner%20when%20its%20button%20is%20clicked&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20057%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-057%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.html%20footer%20and%20resurse%2Fjs%2Fcookies.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B056.%20Delete%20a%20cookie%20by%20expiring%20it%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-056%29%3B%20%5B014.%20Extend%20footer%20links%20with%20address%20and%20downloadable%20content%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Find%20banner%20and%20ok_cookies%20in%20the%20teacher%20footer%20and%20its%20click%20handler%20in%20cookies.js.%20Only%20inspect%20their%20HTML%20markup%3B%20do%20not%20create%20an%20EJS%20footer%20yet.%0A2.%20Add%20one%20school-project%20banner%20and%20button%20to%20our%20existing%20static%20footer.%20Attach%20the%20click%20handler%20when%20those%20elements%20exist.%0A3.%20On%20click%2C%20call%20setCookie%20with%20the%20teacher%27s%2060000ms%20example%20and%20hide%20the%20existing%20banner%20with%20style.display.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Clicking%20the%20button%20stores%20acceptance%20and%20hides%20the%20one%20banner%20on%20the%20homepage.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20button%20handler%20to%20hide%20the%20banner%20temporarily%20without%20saving%20acceptance%3B%20reload%20to%20explain%20the%20difference.%0A
[roadmap-action-058]: https://github.com/infoid26/Website/issues/new?title=058.%20Restore%20banner%20acceptance%20on%20the%20next%20page%20load&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20058%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-058%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Browser%20JavaScript%20%E2%80%94%20events%2C%20theme%20and%20cookies.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fcookies.js%3B%20inspect%20the%20existing%20static%20footer.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B057.%20Hide%20the%20school-project%20banner%20when%20its%20button%20is%20clicked%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-057%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20load%20handler%20and%20getCookie%20check%20in%20the%20teacher%27s%20cookies.js.%0A2.%20On%20startup%2C%20check%20acceptance%20and%20hide%20the%20banner%20only%20while%20the%20cookie%20remains%20valid.%20Keep%20the%20existing%20click%20handler.%0A3.%20Reload%20before%20expiry%2C%20wait%20past%20expiry%20and%20reload%20again.%20Later%20verify%20the%20same%20behavior%20on%20the%20shared%20EJS%20pages.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20banner%20stays%20hidden%20while%20acceptance%20is%20valid%20and%20returns%20after%20expiry.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Observe%20one%20reload%20before%20acceptance%20expires%20and%20another%20after%20expiry%3B%20explain%20why%20a%20page%20reload%20reruns%20the%20cookie%20check.%0A
[roadmap-action-059]: https://github.com/infoid26/Website/issues/new?title=059.%20Create%20the%20Node%20package%20and%20understand%20dependency%20installation&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20059%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60package.json%60%3B%20%60package-lock.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20package.json%2Fpackage-lock.json%20in%20our%20website%20root.%20No%20views%20files%20exist%20yet.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Create%20our%20package.json%20for%20the%20server%20stage%20and%20initially%20install%20Express%20and%20EJS.%20Inspect%20the%20teacher%27s%20remaining%20dependencies%2C%20installing%20them%20in%20their%20own%20later%20tasks.%20Keep%20node_modules%20excluded%20by%20the%20existing%20.gitignore.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20package.json%20and%20the%20lockfile%20are%20versioned%3B%20node_modules%20is%20not.%20The%20author%20can%20explain%20require%2C%20dependency%20versions%20and%20why%20the%20teacher%27s%20test%20script%20is%20a%20placeholder.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20what%20npm%20install%20restores%20from%20a%20clean%20checkout%20and%20why%20node_modules%20is%20not%20a%20source%20file.%0A
[roadmap-action-060]: https://github.com/infoid26/Website/issues/new?title=060.%20Start%20Express%20and%20serve%20the%20existing%20homepage&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20060%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-060%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20index.js%3B%20reuse%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B059.%20Create%20the%20Node%20package%20and%20understand%20dependency%20installation%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Install%20the%20Express%20dependency%20used%20by%20the%20teacher%20and%20create%20our%20root%20index.js.%20Require%20express%20and%20path%2C%20create%20the%20application%20and%20register%20a%20GET%20handler%20for%20%2F.%0A2.%20Respond%20with%20our%20current%20index.html%20using%20res.sendFile%20and%20an%20absolute%20path%2C%20then%20listen%20on%20port%208080.%20This%20is%20the%20intermediate%20HTML%20version%2C%20not%20EJS%20yet.%0A3.%20Start%20the%20process%20locally%2C%20load%20the%20HTTP%20homepage%20and%20explain%20request%2C%20handler%2C%20response%20and%20listening%20port.%20Do%20not%20paste%20the%20teacher%27s%20full%20index.js%20with%20pg%2FSharp%2FSass%20initialization%20before%20those%20stages%20exist.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20existing%20HTML%20homepage%20is%20returned%20by%20Express%3B%20missing%20static%20assets%20are%20handled%20in%20the%20next%20step.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20local%20listening%20port%20and%20update%20the%20browser%20URL%3B%20explain%20the%20request%2Fresponse%20handler.%0A
[roadmap-action-061]: https://github.com/infoid26/Website/issues/new?title=061.%20Serve%20static%20resources%20and%20the%20favicon%20through%20Express&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20061%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-061%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20and%20the%20existing%20resource%20references%20in%20index.html.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B060.%20Start%20Express%20and%20serve%20the%20existing%20homepage%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-060%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20%2Fresurse%20express.static%20middleware%20and%20%2Ffavicon.ico%20sendFile%20route%20in%20the%20teacher%27s%20index.js.%0A2.%20Mount%20only%20our%20resurse%20directory%20at%20%2Fresurse%20and%20add%20the%20favicon%20route%20using%20a%20real%20icon.%20Update%20page%20references%20for%20HTTP%20root-relative%20paths%20where%20needed.%0A3.%20Load%20CSS%2C%20JavaScript%20and%20an%20image%20directly%20through%20HTTP%20and%20identify%20the%20difference%20between%20a%20disk%20path%20and%20a%20browser%20URL.%20Do%20not%20serve%20the%20entire%20source%20root%20as%20static%20files.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20HTTP%20homepage%20loads%20its%20assets%2C%20theme%20and%20banner%2C%20and%20the%20favicon%20route%20returns%20its%20file.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Request%20one%20stylesheet%20directly%20through%20its%20resource%20URL%2C%20then%20request%20the%20favicon%20route%20and%20explain%20static%20middleware%20versus%20sendFile.%0A
[roadmap-action-062]: https://github.com/infoid26/Website/issues/new?title=062.%20Use%20__dirname%2C%20cwd%20and%20path%20helpers%20for%20server%20configuration&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20062%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-062%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20configuration%3B%20use%20a%20local%20practice%20copy%20for%20path%20demonstrations.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B061.%20Serve%20static%20resources%20and%20the%20favicon%20through%20Express%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-061%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20__dirname%2C%20__filename%2C%20process.cwd%20and%20the%20teacher%27s%20path.join%20calls%20and%20obGlobal%20path%20fields.%0A2.%20Build%20our%20own%20shared%20path%20configuration%20for%20resurse%2Fcss%2C%20resurse%2Fscss%20and%20backup%20while%20preserving%20any%20existing%20names.%20Inspect%20basename%2C%20extname%20and%20isAbsolute%20on%20practice%20strings.%0A3.%20Run%20a%20small%20path%20demonstration%20from%20a%20different%20working%20directory%20and%20explain%20why%20asset%20disk%20paths%20should%20not%20depend%20on%20cwd.%0A4.%20Inspect%20path.parse%20in%20the%20teacher%20comments%20as%20well%20as%20basename%2Fextname%2FisAbsolute.%20Identify%20each%20obGlobal%20property%2C%20distinguishing%20actively%20used%20error%2Fimage%2Fcompiler%20state%20from%20unused%20menu%2Fdomain%2FMongo%20placeholders.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20author%20can%20distinguish%20server%20filenames%2C%20directories%2C%20absolute%20paths%20and%20browser%20URLs.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compare%20__dirname%20and%20process.cwd%20from%20another%20working%20directory%20and%20inspect%20basename%2C%20extname%20and%20path.parse%20on%20one%20sample%20path.%0A
[roadmap-action-063]: https://github.com/infoid26/Website/issues/new?title=063.%20Create%20the%20server%27s%20required%20folders%20only%20when%20missing&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20063%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20startup%20initialization.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B062.%20Use%20__dirname%2C%20cwd%20and%20path%20helpers%20for%20server%20configuration%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-062%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20vect_foldere%2C%20existsSync%20and%20mkdirSync%20in%20the%20teacher%27s%20startup%20code.%0A2.%20Add%20folder%20initialization%20for%20the%20directories%20needed%20by%20the%20copied%20server%20mechanisms%2C%20using%20path.join.%20Explain%20the%20additional%20temp%2Ftemp1%2Fpoze_uploadate%20placeholders%20without%20inventing%20upload%20routes.%0A3.%20Start%20twice%20and%20explain%20why%20the%20second%20start%20must%20not%20fail%20because%20folders%20already%20exist.%20Identify%20which%20folders%20are%20used%20by%20later%20compilation%20and%20thumbnail%20tasks.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Required%20directories%20exist%20and%20repeated%20startup%20works%3B%20no%20upload%20or%20MongoDB%20feature%20is%20claimed.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Remove%20one%20empty%20practice%20output%20directory%2C%20initialize%20twice%20and%20explain%20existsSync%20and%20mkdirSync.%0A
[roadmap-action-064]: https://github.com/infoid26/Website/issues/new?title=064.%20Configure%20EJS%20and%20render%20a%20first%20template&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20064%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Fpagini%2Findex.ejs%3B%20edit%20index.js.%20This%20is%20the%20first%20step%20requiring%20EJS%20files%20in%20our%20project.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B063.%20Create%20the%20server%27s%20required%20folders%20only%20when%20missing%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Install%20the%20teacher%27s%20EJS%20dependency%20if%20it%20was%20not%20installed%20with%20the%20package%20setup.%20Set%20Express%27s%20view%20engine%20to%20ejs.%0A2.%20Create%20views%2Fpagini%2Findex.ejs%20using%20our%20current%20homepage%20markup%2C%20initially%20preserving%20the%20static%20gallery%20and%20FAQ%20in%20the%20homepage.%20Replace%20the%20homepage%20sendFile%20response%20with%20res.render.%0A3.%20Load%20the%20page%20through%20HTTP%20and%20distinguish%20the%20template%20file%20on%20disk%20from%20the%20generated%20HTML%20received%20by%20the%20browser.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20homepage%20is%20now%20rendered%20by%20EJS%3B%20no%20PostgreSQL%20or%20gallery%20JSON%20is%20needed%20for%20this%20first%20render.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20literal%20in%20index.ejs%20and%20inspect%20the%20returned%20HTML%3B%20explain%20why%20the%20browser%20does%20not%20receive%20EJS%20instructions.%0A
[roadmap-action-065]: https://github.com/infoid26/Website/issues/new?title=065.%20Complete%20the%20HTML-to-EJS%20homepage%20migration&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20065%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-065%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20views%2Fpagini%2Findex.ejs%20and%20index.js%3B%20retire%20the%20obsolete%20duplicate%20static%20homepage%20when%20the%20route%20is%20verified.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B064.%20Configure%20EJS%20and%20render%20a%20first%20template%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Compare%20our%20rendered%20homepage%20with%20the%20previous%20index.html%20and%20the%20teacher%27s%20static%2FEJS%20homepage%20pair.%0A2.%20Correct%20resource%20URLs%20and%20section%20navigation%20for%20server%20routes.%20Keep%20FAQ%2C%20figures%2C%20iframe%20and%20local%20video%20in%20the%20same%20corresponding%20positions.%0A3.%20Stop%20treating%20the%20old%20static%20HTML%20file%20as%20a%20second%20homepage%20source%3B%20keep%20an%20earlier%20version%20through%20Git%20history%20rather%20than%20maintaining%20two%20edited%20copies.%20Explain%20why%20opening%20an%20EJS%20file%20directly%20cannot%20replace%20server%20rendering.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20One%20actively%20maintained%20EJS%20homepage%20preserves%20the%20intended%20static%20content%20and%20browser%20interactions.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trace%20a%20homepage%20section%20link%20from%20the%20secondary%20URL%20and%20repair%20a%20deliberately%20incorrect%20relative%20resource%20URL.%0A
[roadmap-action-066]: https://github.com/infoid26/Website/issues/new?title=066.%20Extract%20the%20shared%20head%20fragment&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20066%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-066%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Ffragmente%2Fhead.ejs%20and%20include%20it%20in%20views%2Fpagini%2Findex.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B065.%20Complete%20the%20HTML-to-EJS%20homepage%20migration%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-065%29%3B%20%5B015.%20Complete%20the%20favicon%20family%20and%20web%20manifest%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-015%29%3B%20%5B017.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Move%20shared%20charset%2C%20viewport%2C%20favicon%2C%20CSS%2C%20font%20and%20script%20references%20into%20views%2Ffragmente%2Fhead.ejs.%20Keep%20page-specific%20title%2C%20description%20and%20script%2Fstyle%20needs%20at%20the%20appropriate%20page%20level.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%20includes%20the%20head%20fragment%20and%20keeps%20one%20correct%20set%20of%20required%20references.%20Asset%20paths%20are%20root-relative%20under%20Express.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20shared%20resource%20link%20in%20head.ejs%20and%20identify%20the%20resulting%20request%20in%20the%20rendered%20page.%0A
[roadmap-action-067]: https://github.com/infoid26/Website/issues/new?title=067.%20Extract%20the%20shared%20navigation%20and%20header%20fragment&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20067%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-067%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Ffragmente%2Fheader.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Ffragmente%2Fheader.ejs%3B%20edit%20views%2Fpagini%2Findex.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B066.%20Extract%20the%20shared%20head%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-066%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20header.ejs%20and%20its%20include%20in%20index.ejs.%0A2.%20Create%20our%20header%20fragment%20with%20the%20navigation%20first%20and%20header%20next%2C%20preserving%20current%20element%20IDs%20and%20the%20existing%20logo%2Ftheme%20behavior.%20Replace%20that%20markup%20in%20the%20homepage%20with%20one%20include.%0A3.%20Explain%20relative%20include%20resolution%2C%20%3C%25-%20include%28...%29%20%25%3E%20and%20why%20a%20shared%20component%20should%20have%20one%20maintained%20source.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%20renders%20one%20navigation%2Fheader%20with%20working%20anchors%2C%20logo%20and%20theme%20button.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20why%20%3C%25-%20include%28...%29%20%25%3E%20inserts%20markup%3B%20change%20one%20footer%20phrase.%0A
[roadmap-action-068]: https://github.com/infoid26/Website/issues/new?title=068.%20Extract%20the%20shared%20footer%20fragment&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20068%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Ffragmente%2Ffooter.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Ffragmente%2Ffooter.ejs%3B%20edit%20views%2Fpagini%2Findex.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B067.%20Extract%20the%20shared%20navigation%20and%20header%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-067%29%3B%20%5B058.%20Restore%20banner%20acceptance%20on%20the%20next%20page%20load%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-058%29%3B%20%5B039.%20Decorate%20the%20back-to-top%20control%20with%20a%20pseudo-element%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-039%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20footer.ejs%20and%20its%20include.%0A2.%20Create%20our%20footer%20fragment%20with%20the%20existing%20contact%2Fcommunity%20content%2C%20back-to-top%20control%20and%20school-project%20banner.%20Include%20it%20in%20the%20homepage.%0A3.%20Verify%20script%20loading%20still%20happens%20when%20the%20footer%20elements%20exist%3B%20keep%20one%20banner%20and%20one%20back-to-top%20control.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20the%20shared%20footer%20changes%20the%20rendered%20homepage%20and%20preserves%20theme%2Fcookie%20behavior.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20footer%20sentence%20and%20verify%20it%20on%20two%20rendered%20pages%20after%20the%20secondary%20page%20exists.%0A
[roadmap-action-069]: https://github.com/infoid26/Website/issues/new?title=069.%20Pass%20locals%20to%20a%20simple%20secondary%20page&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20069%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-069%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Fdespre.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Fpagini%2Fdespre.ejs%20with%20the%20same%20three%20fragments%20and%20a%20small%20class-related%20locals%20demonstration%3B%20edit%20its%20route%20in%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068.%20Extract%20the%20shared%20footer%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20the%20teacher%27s%20minimal%20despre%20page%20to%20learn%20res.render%20locals%20and%20include%20reuse.%20Supply%20a%20small%20confirmed%20class%20description%20or%20welcome%20value.%20Study%20%3C%25%20code%20%25%3E%2C%20escaped%20%3C%25%3D%20value%20%25%3E%20and%20raw%20%3C%25-%20markup%20%25%3E.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20supplied%20value%20appears%20in%20the%20page%3B%20changing%20the%20server%20value%20changes%20the%20render.%20Do%20not%20invent%20history%2Fmotivation%2Fgallery%20sections%20just%20because%20incomplete%20menu%20anchors%20mention%20them.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Pass%20a%20string%20containing%20%3Cb%3E%20and%20compare%20escaped%20and%20raw%20output%20without%20publishing%20untrusted%20HTML.%0A
[roadmap-action-070]: https://github.com/infoid26/Website/issues/new?title=070.%20Serve%20the%20homepage%20through%20the%20teacher%27s%20URL%20aliases&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20070%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-070%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20and%20views%2Ffragmente%2Fheader.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B069.%20Pass%20locals%20to%20a%20simple%20secondary%20page%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-069%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Find%20the%20GET%20handler%20with%20%2F%2C%20%2Findex%20and%20%2Fhome%20in%20the%20teacher%20server.%0A2.%20Use%20those%20aliases%20for%20our%20one%20homepage%20template.%20Ensure%20the%20shared%20section%20links%20point%20at%20that%20homepage%20when%20clicked%20from%20the%20secondary%20page.%0A3.%20Test%20the%20FAQ%20anchor%20from%20the%20secondary%20page%20without%20introducing%20a%20dedicated%20FAQ%20route.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20aliases%20render%20the%20same%20homepage%20and%20section%20links%20work%20across%20pages.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Request%20each%20homepage%20alias%20and%20explain%20why%20they%20render%20one%20template%3B%20follow%20the%20FAQ%20anchor%20from%20the%20secondary%20page.%0A
[roadmap-action-071]: https://github.com/infoid26/Website/issues/new?title=071.%20Introduce%20the%20generic%20named-wildcard%20page%20route&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20071%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Node%20and%20EJS%20%E2%80%94%20introduce%20the%20server%20gradually.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20reuse%20the%20EJS%20pages%20already%20created.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B070.%20Serve%20the%20homepage%20through%20the%20teacher%27s%20URL%20aliases%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-070%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20%2F%2Apagina%2C%20res.render%20with%20a%20callback%20and%20res.send%20in%20the%20teacher%27s%20final%20handler.%0A2.%20Register%20our%20generic%20page%20lookup%20after%20all%20current%20specific%20routes%2C%20keeping%20the%20root%20aliases%20separate.%20Render%20only%20the%20intended%20pages%20directory.%0A3.%20For%20now%20return%20a%20simple%20404%20on%20missing%20pages%3B%20the%20common%20JSON%20error%20renderer%20is%20introduced%20in%20its%20own%20later%20stage.%20Explain%20callback%20errors%20separately%20from%20synchronous%20try%2Fcatch.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20secondary%20page%20can%20be%20rendered%20through%20the%20fallback%20and%20specific%20routes%20still%20win.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20the%20wildcard%20before%20a%20specific%20route%20in%20a%20practice%20copy%20and%20explain%20the%20effect.%0A
[roadmap-action-072]: https://github.com/infoid26/Website/issues/new?title=072.%20Resolve%20SCSS%20input%20and%20CSS%20output%20paths&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20072%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-072%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20create%20resurse%2Fscss%20if%20it%20does%20not%20exist.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B063.%20Create%20the%20server%27s%20required%20folders%20only%20when%20missing%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%29%3B%20%5B071.%20Introduce%20the%20generic%20named-wildcard%20page%20route%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20beginning%20of%20compileazaScss%3A%20optional%20output%20argument%2C%20basename%2C%20split%2C%20isAbsolute%20and%20path.join.%0A2.%20Install%20Sass%20and%20create%20the%20named%20compilation%20helper%20with%20the%20teacher%27s%20input%2Foutput%20path%20resolution.%20Use%20the%20configured%20SCSS%2FCSS%20folders%20already%20introduced.%0A3.%20Trace%20relative%20and%20absolute%20arguments%20and%20the%20output%20name%20when%20the%20optional%20CSS%20argument%20is%20missing%2C%20before%20adding%20file%20writes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20predict%20each%20resolved%20input%2Foutput%20path%20and%20understands%20which%20directories%20are%20source%20and%20output.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Predict%20the%20CSS%20filename%20for%20omitted%20and%20explicit%20output%20arguments%2C%20then%20compare%20relative%20and%20absolute%20SCSS%20paths.%0A
[roadmap-action-073]: https://github.com/infoid26/Website/issues/new?title=073.%20Compile%20one%20SCSS%20source%20into%20CSS&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20073%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-073%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60resurse%2Fscss%2Fexemplu.scss%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20create%20one%20small%20SCSS%20practice%20source%20and%20its%20generated%20CSS.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B072.%20Resolve%20SCSS%20input%20and%20CSS%20output%20paths%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-072%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20sass.compile%20and%20writeFileSync%20inside%20compileazaScss.%0A2.%20Add%20compilation%20and%20output%20writing%20to%20the%20path%20helper.%20Start%20with%20the%20teacher%27s%20small%20exemplu.scss%20source%20in%20a%20practice%20copy.%0A3.%20Inspect%20generated%20CSS%20and%20explain%20the%20sourceMap%20option%20versus%20actually%20writing%20a%20map%20file.%20Do%20not%20hand-edit%20the%20generated%20output%20as%20the%20primary%20source.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20deliberate%20SCSS%20edit%20produces%20the%20expected%20CSS%20and%20both%20optional%20and%20explicit%20output%20paths%20work.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20SCSS%20declaration%2C%20compile%20and%20locate%20its%20generated%20CSS%3B%20explain%20why%20sourceMap%3Atrue%20alone%20does%20not%20save%20a%20map%20file.%0A
[roadmap-action-074]: https://github.com/infoid26/Website/issues/new?title=074.%20Back%20up%20existing%20CSS%20before%20recompiling&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20074%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-074%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60backup%2Fresurse%2Fcss%2Fexemplu.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20compileazaScss%20in%20index.js%3B%20generated%20backups%20go%20under%20backup%2Fresurse%2Fcss%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B073.%20Compile%20one%20SCSS%20source%20into%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-073%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Extend%20the%20compilation%20function%20with%20existsSync%2C%20recursive%20mkdirSync%20and%20copyFileSync%20before%20replacing%20an%20existing%20CSS%20file.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20previous%20output%20is%20saved%20under%20backup%2Fresurse%2Fcss.%20Explain%20that%20the%20teacher%20overwrites%20one%20backup%20file%20rather%20than%20keeping%20timestamped%20history.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compile%20twice%20and%20compare%20current%20CSS%20with%20the%20single%20backup.%0A
[roadmap-action-075]: https://github.com/infoid26/Website/issues/new?title=075.%20Compile%20the%20SCSS%20sources%20when%20the%20server%20starts&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20075%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-075%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20startup%3B%20reuse%20the%20existing%20compiler%20helper.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B074.%20Back%20up%20existing%20CSS%20before%20recompiling%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-074%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20readdirSync%20and%20extname%20filtering%20in%20the%20teacher%27s%20startup%20loop.%0A2.%20Enumerate%20our%20SCSS%20directory%20and%20call%20the%20existing%20compilation%20helper%20only%20for%20SCSS%20sources.%0A3.%20Place%20a%20non-SCSS%20file%20in%20a%20practice%20directory%20and%20explain%20why%20it%20is%20ignored.%20Start%20again%20and%20check%20the%20backup%20behavior.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20intended%20SCSS%20source%20is%20compiled%20on%20startup%20without%20treating%20output%20CSS%20as%20a%20source.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20non-SCSS%20file%20to%20the%20practice%20source%20directory%20and%20show%20that%20the%20startup%20extension%20filter%20skips%20it.%0A
[roadmap-action-076]: https://github.com/infoid26/Website/issues/new?title=076.%20Watch%20SCSS%20changes%20and%20recompile%20the%20changed%20source&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20076%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-076%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20use%20a%20disposable%20SCSS%20source%20for%20rename%2Fdeletion%20checks.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B075.%20Compile%20the%20SCSS%20sources%20when%20the%20server%20starts%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-075%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20fs.watch%20change%2Frename%20events%20and%20the%20existence%20check%20in%20the%20teacher%27s%20server.%0A2.%20Add%20a%20watcher%20that%20resolves%20the%20changed%20file%20and%20calls%20the%20compiler%20only%20when%20the%20source%20still%20exists.%0A3.%20Edit%2C%20rename%20and%20delete%20a%20practice%20source%2C%20then%20explain%20event%20names%20and%20the%20difference%20between%20recompiling%20and%20browser%20live%20reload.%0A4.%20Inspect%20what%20the%20original%20watcher%20does%20for%20a%20null%20filename%20or%20a%20non-SCSS%20directory%20change.%20Guard%20these%20cases%20in%20our%20equivalent%20watcher%20instead%20of%20accidentally%20compiling%20an%20unrelated%20file%3B%20explain%20the%20original%20code%20before%20correcting%20it.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20saved%20source%20edit%20updates%20CSS%20and%20a%20deletion%20does%20not%20try%20to%20compile%20the%20missing%20file.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Rename%20a%20practice%20SCSS%20file%20and%20observe%20the%20watcher%20events.%0A
[roadmap-action-077]: https://github.com/infoid26/Website/issues/new?title=077.%20Express%20the%20existing%20menu%20styles%20with%20SCSS%20nesting&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20077%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-077%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fscss%2Fnav1.scss%60%3B%20%60resurse%2Fcss%2Fnav1.css%60%3B%20%60resurse%2Fcss%2Fnav.css%60%3B%20%60resurse%2Flectiile_urmatoare%2Fscss%2Fnav.scss%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Translate%20the%20existing%20navigation%20stylesheet%20into%20resurse%2Fscss%2Fnav1.scss%3B%20compile%20to%20the%20CSS%20file%20the%20pages%20actually%20load.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B076.%20Watch%20SCSS%20changes%20and%20recompile%20the%20changed%20source%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-076%29%3B%20%5B034.%20Animate%20submenu%20opening%20with%20keyframes%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-034%29%3B%20%5B037.%20Animate%20the%20small-screen%20menu%20opening%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-037%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Translate%20our%20existing%20menu%20rules%20into%20nested%20SCSS%20with%20%26%20hover%20selectors%2C%20preserving%20selectors.%20Inspect%20the%20teacher%27s%20nav1.scss%20versus%20linked%20nav.css%20mismatch%20and%20deliberately%20choose%20the%20output%20the%20page%20loads.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Compiled%20CSS%20preserves%20the%20menu%20behavior%3B%20the%20page%20references%20the%20generated%20file%20that%20actually%20changes.%20Do%20not%20maintain%20two%20competing%20editable%20menu%20implementations.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Expand%20one%20nested%20selector%20by%20hand%20and%20check%20the%20compiled%20result.%0A
[roadmap-action-078]: https://github.com/infoid26/Website/issues/new?title=078.%20Study%20SCSS%20placeholders%20and%20extend%20in%20the%20small%20example&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20078%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-078%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fscss%2Fexemplu.scss%60%3B%20%60resurse%2Fcss%2Fexemplu.css%60%3B%20%60resurse%2Fscss%2Foutput.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20separate%20practice%20source%20for%20%25grup-util%2F%40extend%3B%20do%20not%20add%20its%20arbitrary%20%23box%20to%20the%20class%20homepage.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B073.%20Compile%20one%20SCSS%20source%20into%20CSS%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-073%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Use%20the%20teacher%27s%20%25grup-util%20and%20%40extend%20example%20in%20an%20isolated%20practice%20copy.%20Explain%20reusable%20declarations%20and%20the%20generated%20%23box%20rules%3B%20no%20arbitrary%20extra%20box%20is%20added%20to%20the%20class%20homepage.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20exercise%20compiles%20and%20the%20author%20can%20match%20source%20declarations%20to%20generated%20selectors.%20Generated%20duplicates%20and%20map%20references%20are%20recorded%20as%20outputs%2C%20not%20separate%20features.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20declaration%20to%20the%20placeholder%20and%20predict%20which%20rules%20receive%20it.%0A
[roadmap-action-079]: https://github.com/infoid26/Website/issues/new?title=079.%20Customize%20Bootstrap%20colors%20with%20Sass%20%40use%20with&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20079%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-079%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60package.json%60%3B%20%60resurse%2Fscss%2Fcustomizare_bootstrap.scss%60%3B%20%60resurse%2Flectiile_urmatoare%2Fscss%2Fcustomizare_bootstrap.scss%60%3B%20%60resurse%2Fcss%2Fcustomizare_bootstrap.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fscss%2Fcustomizare_bootstrap.scss%20and%20its%20generated%20CSS%3B%20update%20dependencies.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B076.%20Watch%20SCSS%20changes%20and%20recompile%20the%20changed%20source%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-076%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20Bootstrap%20dependency%20and%20customizare_bootstrap.scss.%0A2.%20Install%20Bootstrap%20and%20add%20the%20corresponding%20SCSS%20customization%20source%20using%20primary%2Fsecondary%20overrides.%20Compile%20it%20through%20our%20existing%20mechanism.%0A3.%20Change%20one%20override%20and%20inspect%20the%20generated%20CSS%3B%20explain%20why%20that%20output%20contains%20many%20library%20classes%20although%20our%20example%20uses%20one%20button.%0A4.%20Compare%20the%20alternate%20customizare_bootstrap.scss%3A%20its%20relative%20Bootstrap%20import%20is%20resolved%20from%20the%20alternate%20directory%2C%20not%20the%20active%20SCSS%20directory.%20Resolve%20the%20import%20against%20the%20installed%20dependency%20and%20compare%20the%20generated%20outputs%2C%20rather%20than%20copying%20an%20invalid%20path.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20customized%20Bootstrap%20CSS%20is%20generated%20from%20source%20and%20variable%20overrides%20can%20be%20traced.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20Bootstrap%20color%2C%20recompile%20and%20find%20its%20effect.%0A
[roadmap-action-080]: https://github.com/infoid26/Website/issues/new?title=080.%20Load%20the%20customized%20Bootstrap%20and%20use%20its%20button%20example&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20080%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-080%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap%20%E2%80%94%20compile%20the%20existing%20styles.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%2C%20views%2Ffragmente%2Fhead.ejs%20and%20the%20existing%20welcome%20section.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B079.%20Customize%20Bootstrap%20colors%20with%20Sass%20%40use%20with%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-079%29%3B%20%5B066.%20Extract%20the%20shared%20head%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-066%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20%2Fdist%20static%20serving%2C%20the%20Bootstrap%20script%2FCSS%20references%20and%20the%20btn%20btn-primary%20btn-lg%20example%20in%20the%20teacher%27s%20EJS%20homepage.%0A2.%20Expose%20the%20Bootstrap%20dist%20directory%20at%20%2Fdist%2C%20load%20the%20compiled%20custom%20stylesheet%20and%20the%20matching%20script%20as%20in%20the%20example.%20Add%20the%20same%20single%20example%20button%20to%20the%20existing%20welcome%20section.%0A3.%20Explain%20the%20cascade%20with%20our%20own%20styles%20and%20verify%20a%20primary-color%20change%20after%20compilation.%20Do%20not%20add%20unimplemented%20modals%2C%20carousels%20or%20other%20Bootstrap%20flows.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20single%20button%20uses%20the%20customized%20color%20and%20all%20linked%20Bootstrap%20resources%20resolve.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20Bootstrap%20color%2C%20recompile%20and%20find%20its%20effect.%0A
[roadmap-action-081]: https://github.com/infoid26/Website/issues/new?title=081.%20Read%20and%20parse%20the%20error%20definitions&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20081%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-081%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20errors%20%E2%80%94%20data%2C%20rendering%20and%20HTTP%20routes.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjson%2Ferori.json%60%3B%20%60index.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjson%2Ferori.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fjson%2Ferori.json%3B%20edit%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B071.%20Introduce%20the%20generic%20named-wildcard%20page%20route%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20erori.json%20object%2C%20default%20record%20and%20info_erori%20array.%0A2.%20Create%20our%20corresponding%20JSON%20definitions%20using%20class-related%20text%20and%20approved%20images.%20Implement%20the%20file-read%2FUTF-8%2FJSON.parse%20part%20of%20initErori.%0A3.%20Explain%20objects%2C%20arrays%2C%20strings%2C%20booleans%20and%20numeric%20IDs%20on%20this%20actual%20data%20file%3B%20initialize%20it%20before%20routes%20need%20it.%0A4.%20Compare%20the%20alternate%20erori.json%20with%20the%20active%20definitions%3B%20formatting%20differences%20do%20not%20introduce%20another%20error%20feature.%20Keep%20the%20active%20IDs%20and%20status%20flags%20represented%20once.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20definitions%20load%20into%20server%20memory%20and%20a%20malformed%20JSON%20practice%20copy%20produces%20an%20understandable%20parse%20error.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Break%20a%20comma%20in%20a%20disposable%20error%20JSON%20file%2C%20observe%20JSON.parse%20failure%20and%20restore%20valid%20syntax.%0A
[roadmap-action-082]: https://github.com/infoid26/Website/issues/new?title=082.%20Compose%20the%20default%20and%20per-error%20image%20paths&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20082%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-082%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20errors%20%E2%80%94%20data%2C%20rendering%20and%20HTTP%20routes.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60resurse%2Fjson%2Ferori.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20add%20the%20corresponding%20images%20under%20resurse%2Fimagini%2Ferori%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B081.%20Read%20and%20parse%20the%20error%20definitions%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-081%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20cale_baza%20and%20the%20two%20image-path%20loops%20in%20initErori.%0A2.%20Complete%20path%20composition%20for%20both%20the%20default%20definition%20and%20every%20error%20entry%2C%20using%20our%20actual%20image%20names.%0A3.%20Explain%20which%20composed%20paths%20are%20sent%20to%20the%20browser%20and%20ensure%20they%20point%20to%20the%20served%20resource%20location.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Known%20and%20default%20error%20images%20resolve%20through%20%2Fresurse%20with%20no%20missing%20prefix%20or%20duplicated%20directory.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20base%20error%20image%20path%20and%20predict%20the%20default%20and%20per-record%20URLs%20before%20checking%20them.%0A
[roadmap-action-083]: https://github.com/infoid26/Website/issues/new?title=083.%20Select%20an%20error%20definition%20with%20defaults%20and%20overrides&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20083%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-083%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20errors%20%E2%80%94%20data%2C%20rendering%20and%20HTTP%20routes.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60resurse%2Fjson%2Ferori.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20reuse%20loaded%20error%20definitions.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B082.%20Compose%20the%20default%20and%20per-error%20image%20paths%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-082%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20afisareEroare%3A%20find%2C%20status%20flag%2C%20fallback%20record%20and%20optional%20title%2Ftext%2Fimage%20arguments.%0A2.%20Implement%20the%20same%20selection%20mechanism%20and%20explain%20the%20distinction%20between%20HTTP%20IDs%20400%2F403%2F404%20and%20application%20IDs%201%2F2%2F3.%0A3.%20Use%20local%20practice%20calls%20to%20predict%20all%20selected%20values%20before%20wiring%20the%20EJS%20page.%20Explain%20the%20truthiness%20behavior%20of%20the%20%7C%7C%20overrides.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Known%20and%20unknown%20identifiers%20resolve%20to%20the%20correct%20values%20and%20application%20ID%202%20is%20not%20sent%20as%20an%20HTTP%20status.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trace%20a%20known%20HTTP%20error%2C%20application%20error%202%20and%20unknown%20ID%20with%20and%20without%20custom%20text%2Fimage%20overrides.%0A
[roadmap-action-084]: https://github.com/infoid26/Website/issues/new?title=084.%20Render%20the%20shared%20error%20template&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20084%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-084%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20errors%20%E2%80%94%20data%2C%20rendering%20and%20HTTP%20routes.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Feroare.ejs%60%3B%20%60resurse%2Fcss%2Feroare.css%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Fpagini%2Feroare.ejs%20and%20resurse%2Fcss%2Feroare.css%3B%20complete%20the%20existing%20helper%20in%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B083.%20Select%20an%20error%20definition%20with%20defaults%20and%20overrides%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-083%29%3B%20%5B068.%20Extract%20the%20shared%20footer%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20eroare.ejs%20and%20eroare.css%2C%20including%20the%20image%2Ftext%20columns%20and%20shared%20includes.%0A2.%20Create%20our%20error%20template%20and%20stylesheet%20and%20finish%20the%20helper%27s%20res.render%20call%20with%20title%2C%20text%20and%20image%20locals.%20Use%20valid%20closing%20syntax%20for%20the%20stylesheet%20link.%0A3.%20Render%20a%20known%20error%20and%20an%20unknown%2Fdefault%20case%20through%20a%20practice%20route%2C%20then%20remove%20that%20temporary%20route.%0A4.%20Reproduce%20the%20error%20image%20container%20background%20as%20well%20as%20its%20foreground%20error%20image%2C%20percentage%20width%2C%20flex%20columns%20and%20relative%20em%20text%20sizing%3B%20use%20approved%20replacement%20assets%20for%20both%20image%20layers.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20common%20layout%2C%20status%20selection%20and%20optional%20text%2Fimage%20overrides%20work%20without%20duplicating%20pages%20per%20error.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20foreground%20and%20background%20error%20images%20independently%20and%20compare%20the%20two%20visual%20layers.%0A
[roadmap-action-085]: https://github.com/infoid26/Website/issues/new?title=085.%20Handle%20invalid%20template%20requests%20and%20missing%20pages&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20085%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-085%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20errors%20%E2%80%94%20data%2C%20rendering%20and%20HTTP%20routes.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20generic%20fallback%20in%20index.js%20to%20use%20the%20shared%20error%20helper%20for%20the%20teacher%27s%20400%2F403%2F404%20cases.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B084.%20Render%20the%20shared%20error%20template%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-084%29%3B%20%5B071.%20Introduce%20the%20generic%20named-wildcard%20page%20route%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Connect%20the%20error%20renderer%20to%20the%20named%20wildcard%3A%20reject%20direct%20.ejs%20URLs%20with%20400%2C%20resource-folder%20URLs%20with%20403%20and%20missing%20views%20with%20404.%20Study%20callback%20errors%20separately%20from%20synchronous%20try%2Fcatch.%0A2.%20Trace%20both%20the%20asynchronous%20render%20callback%20%28including%20Failed%20to%20lookup%20view%29%20and%20synchronous%20catch%20branches%20%28including%20Cannot%20find%20module%20and%20default%20error%29.%20Explicitly%20handle%20other%20callback%20rendering%20errors%3B%20distinguish%20our%20correction%20from%20the%20original%20branch%20that%20otherwise%20attempts%20res.send%28rezRandare%29.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20teacher%27s%20defined%20requests%20display%20the%20intended%20error%20pages%20and%20statuses.%20Explain%20that%20the%20resource%20check%20is%20specific%20to%20these%20routes%2C%20not%20a%20general%20access-control%20system.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trigger%20all%20three%20cases%20and%20distinguish%20a%20render%20callback%20error%20from%20a%20thrown%20exception.%0A
[roadmap-action-086]: https://github.com/infoid26/Website/issues/new?title=086.%20Load%20the%20gallery%20filename%2C%20caption%20and%20month%20metadata&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20086%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-086%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjson%2Fgalerie.json%60%3B%20%60index.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjson%2Fgalerie.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fjson%2Fgalerie.json%3B%20edit%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B082.%20Compose%20the%20default%20and%20per-error%20image%20paths%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-082%29%3B%20%5B009.%20Add%20presentation%20figures%20and%20a%20static%20gallery%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20galerie.json%20and%20the%20beginning%20of%20initImagini.%0A2.%20Create%20our%20gallery%20JSON%20using%20supplied%20class-related%20images%2C%20then%20load%2Fparse%20it%20into%20the%20shared%20image%20configuration.%20Keep%20optional%20month%20lists%20as%20actual%20optional%20properties.%0A3.%20Inspect%20the%20array%20and%20one%20record%20on%20the%20server%20before%20changing%20the%20static%20gallery%20markup.%0A4.%20Compare%20the%20alternate%20gallery%20JSON%20as%20a%20different%20data%20set%20for%20the%20same%20mechanism.%20Test%20records%20with%20and%20without%20month%20metadata%20without%20adding%20a%20second%20gallery.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20source%20gallery%20data%20is%20loaded%20once%20and%20filenames%2Fcaptions%20no%20longer%20need%20a%20second%20data%20definition.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20disposable%20gallery%20record%20and%20explain%20its%20filename%2C%20caption%20and%20optional%20month%20list.%0A
[roadmap-action-087]: https://github.com/infoid26/Website/issues/new?title=087.%20Build%20original-image%20paths%20and%20the%20thumbnail%20directory&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20087%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-087%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20add%20supplied%20originals%20under%20resurse%2Fimagini%2Fgalerie%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B086.%20Load%20the%20gallery%20filename%2C%20caption%20and%20month%20metadata%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-086%29%3B%20%5B063.%20Create%20the%20server%27s%20required%20folders%20only%20when%20missing%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20caleAbs%2C%20caleAbsMediu%20and%20the%20directory%20existence%20check%20in%20initImagini.%0A2.%20Resolve%20the%20original%20gallery%20directory%20and%20create%20mediu%20when%20missing.%20Split%20the%20source%20filename%20as%20the%20teacher%20does%20and%20predict%20the%20future%20WebP%20filename.%0A3.%20Keep%20file-system%20paths%20separate%20from%20URLs%2C%20and%20verify%20original%20files%20exist%20before%20introducing%20image%20processing.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20source%20image%20has%20a%20correct%20disk%20path%20and%20output%20filename%3B%20the%20output%20directory%20exists.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Predict%20original%2C%20medium%20disk%20path%20and%20browser%20URL%20for%20one%20filename%3B%20explain%20their%20different%20purposes.%0A
[roadmap-action-088]: https://github.com/infoid26/Website/issues/new?title=088.%20Resize%20one%20gallery%20image%20to%20a%20WebP%20thumbnail&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20088%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-088%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60package.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20image-initialization%20helper%20in%20index.js%3B%20write%20outputs%20only%20to%20the%20mediu%20folder.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B087.%20Build%20original-image%20paths%20and%20the%20thumbnail%20directory%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-087%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20sharp%28caleFisAbs%29.resize%28300%29.toFile%28caleFisMediuAbs%29.%0A2.%20Install%20Sharp%20and%20apply%20the%20same%20operation%20to%20one%20of%20our%20supplied%20gallery%20images.%20Explain%20width%2C%20format%2C%20output%20filename%20and%20preserved%20aspect%20ratio.%0A3.%20Inspect%20the%20output%20dimensions%20and%20compare%20the%20original%20with%20its%20thumbnail%20without%20resizing%20the%20source%20destructively.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20300px-wide%20WebP%20thumbnail%20is%20generated%20from%20the%20original%20image.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Generate%20a%20300px-wide%20thumbnail%20and%20calculate%20the%20expected%20height%20from%20the%20original%20aspect%20ratio.%0A
[roadmap-action-089]: https://github.com/infoid26/Website/issues/new?title=089.%20Generate%20all%20thumbnails%20and%20attach%20their%20browser%20URLs&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20089%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-089%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20initImagini%20and%20its%20initialization%20sequence%20in%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B088.%20Resize%20one%20gallery%20image%20to%20a%20WebP%20thumbnail%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-088%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Apply%20the%20existing%20resize%20operation%20to%20every%20gallery%20record%20and%20add%20original%2Fmedium%20URL%20fields%20to%20each%20record%20as%20in%20the%20teacher%20loop.%0A2.%20Explain%20that%20toFile%20is%20asynchronous%3A%20the%20teacher%20launches%20it%20without%20waiting.%20Arrange%20the%20same%20startup%20so%20pages%20do%20not%20rely%20on%20unfinished%20thumbnail%20writes%2C%20and%20handle%20a%20missing-image%20failure%20without%20claiming%20success.%0A3.%20Restart%20twice%20and%20distinguish%20regenerated%20output%20from%20the%20unchanged%20original%20source%20images.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20promised%20thumbnail%20files%20exist%20when%20the%20gallery%20is%20served%20and%20their%20URLs%20resolve%20through%20%2Fresurse.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Temporarily%20reference%20a%20missing%20image%20in%20a%20personal%20copy%20and%20explain%20the%20asynchronous%20failure%20before%20restoring%20the%20data.%0A
[roadmap-action-090]: https://github.com/infoid26/Website/issues/new?title=090.%20Generate%20the%20existing%20gallery%20figures%20with%20an%20EJS%20loop&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20090%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-090%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Findex.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20homepage%20handler%20and%20views%2Fpagini%2Findex.ejs%20gallery%20section.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B089.%20Generate%20all%20thumbnails%20and%20attach%20their%20browser%20URLs%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-089%29%3B%20%5B042.%20Number%20gallery%20captions%20with%20CSS%20counters%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-042%29%3B%20%5B065.%20Complete%20the%20HTML-to-EJS%20homepage%20migration%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-065%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Pass%20the%20gallery%20image%20array%20through%20the%20homepage%20render%20locals.%0A2.%20Replace%20only%20the%20repeated%20static%20gallery%20figures%20with%20the%20teacher%27s%20loop%2C%20picture%20source%2C%20thumbnail%2Foriginal%20paths%20and%20figcaption%20output.%20Keep%20presentation%20figures%20outside%20this%20gallery%20unchanged.%0A3.%20Explain%20server-side%20iteration%20and%20escaped%20text%20versus%20trusted%20markup%20while%20checking%20that%20the%20existing%20CSS%20grid%2Fcounter%20still%20applies.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20gallery%20is%20driven%20by%20JSON%20and%20uses%20its%20medium%20source%20at%20the%20teacher%27s%201000px%20condition.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20JSON%20caption%20and%20inspect%20the%20generated%20figure%3B%20compare%20escaped%20text%20output%20and%20raw%20markup%20output.%0A
[roadmap-action-091]: https://github.com/infoid26/Website/issues/new?title=091.%20Filter%20gallery%20records%20by%20the%20current%20month&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20091%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-091%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20JSON%20gallery%20and%20generated%20thumbnails.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Findex.ejs%60%3B%20%60resurse%2Fjson%2Fgalerie.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20existing%20gallery%20loop%20and%20month%20metadata.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B090.%20Generate%20the%20existing%20gallery%20figures%20with%20an%20EJS%20loop%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-090%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20Date.getMonth%2C%20vLuni%2C%20optional%20chaining%20and%20includes%20inside%20the%20teacher%20gallery%20loop.%0A2.%20Apply%20month%20availability%20to%20our%20existing%20data-driven%20gallery.%20Explain%20that%20records%20without%20luni%20are%20excluded%20by%20the%20demonstrated%20condition.%0A3.%20Test%20January%2C%20October%2C%20November%20and%20December%20in%20a%20practice%20copy.%20Correct%20the%20ten-entry%20month%20lookup%20to%20cover%20all%20twelve%20months%20while%20preserving%20the%20same%20selection%20feature.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Month%20selection%20has%20documented%20behavior%20for%20every%20month%20and%20optional%20properties%20do%20not%20crash%20rendering.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Test%20October%2C%20November%20and%20December%20in%20a%20practice%20copy%3B%20add%20one%20month%20to%20an%20image.%0A
[roadmap-action-092]: https://github.com/infoid26/Website/issues/new?title=092.%20Create%20the%20local%20PostgreSQL%20study%20database&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20092%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-092%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60readme-bd.txt%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20a%20local%20study%20database%20in%20PostgreSQL%3B%20no%20website%20route%20is%20added.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B059.%20Create%20the%20Node%20package%20and%20understand%20dependency%20installation%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20readme-bd.txt%20and%20the%20teacher%27s%20database%2Fhost%2Fport%20connection%20fields.%20Explain%20PostgreSQL%20server%20versus%20a%20database%20and%20versus%20the%20Node%20process.%0A2.%20Create%20our%20own%20UTF-8%20study%20database%20through%20pgAdmin%2C%20using%20values%20agreed%20by%20the%20team.%20Do%20not%20connect%20to%20an%20assumed%20existing%20database%20or%20reuse%20the%20teacher%27s%20credentials.%0A3.%20Open%20a%20query%20window%20on%20that%20database%2C%20check%20the%20selected%20database%20and%20verify%20Romanian%20characters%20in%20a%20small%20disposable%20value.%20Treat%20the%20source%27s%20encoding%20explanation%20as%20environment-dependent%2C%20not%20a%20universal%20property%20of%20every%20shell.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20open%20the%20intended%20database%20and%20distinguish%20its%20connection%20parameters.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20database%20name%20in%20a%20practice%20connection%20and%20identify%20the%20resulting%20failure.%0A
[roadmap-action-093]: https://github.com/infoid26/Website/issues/new?title=093.%20Create%20the%20database%20application%20role%20and%20required%20grants&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20093%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-093%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60readme-bd.txt%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Configure%20the%20PostgreSQL%20application%20role%3B%20document%20local%20connection%20setup%20in%20the%20existing%20README%20issue.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B092.%20Create%20the%20local%20PostgreSQL%20study%20database%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-092%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20CREATE%20USER%20and%20separate%20database%2Ftable%2Fsequence%20GRANT%20statements.%0A2.%20Create%20our%20application%20role%20and%20grant%20the%20intended%20database%20connection%20privileges%20now.%20Table%20and%20sequence%20grants%20are%20applied%20after%20those%20objects%20are%20created%20in%20the%20table-completion%20task%2C%20not%20before%20nonexistent%20tables%20exist.%0A3.%20Explain%20the%20roles%20of%20the%20database%20owner%20and%20the%20application%20account%20using%20team-chosen%20local%20credentials%3B%20keep%20passwords%20out%20of%20shared%20issue%20descriptions.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20dedicated%20role%20can%20connect%20to%20the%20intended%20database%20and%20the%20learner%20can%20explain%20which%20object%20privileges%20will%20be%20needed%20after%20table%20creation.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20database%20name%20in%20a%20practice%20connection%20and%20identify%20the%20resulting%20failure.%0A
[roadmap-action-094]: https://github.com/infoid26/Website/issues/new?title=094.%20Define%20subject%20domains%20and%20semesters%20as%20PostgreSQL%20enums&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20094%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-094%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20the%20schema%20SQL%20file%20for%20our%20catalog%3B%20execute%20its%20enum%20statements%20in%20our%20study%20database.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B093.%20Create%20the%20database%20application%20role%20and%20required%20grants%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-093%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20two%20CREATE%20TYPE%20...%20AS%20ENUM%20statements%20and%20their%20different%20values.%0A2.%20Define%20equivalent%20domain%20and%20semester%20enums%20for%20the%20class%20catalog%20using%20the%20confirmed%20mapping%20and%20team-supplied%20values.%0A3.%20Explain%20the%20difference%20between%20a%20subject%27s%20domain%20and%20semester%20and%20test%20one%20valid%2Finvalid%20enum%20literal%20in%20a%20disposable%20query.%0A4.%20Run%20type%20creation%20in%20the%20disposable%20study%20database.%20Inspect%20the%20teacher%27s%20DROP%20TYPE%20IF%20EXISTS%20lines%20and%20explain%20why%20re-running%20them%20against%20a%20type%20used%20by%20existing%20tables%20can%20fail%3B%20do%20not%20drop%20shared%20class%20data.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20enum%20roles%20are%20represented%20without%20inventing%20an%20official%20curriculum.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20practice%20enum%20value%20and%20explain%20where%20dropdown%20and%20server%20filtering%20consume%20it.%0A
[roadmap-action-095]: https://github.com/infoid26/Website/issues/new?title=095.%20Create%20the%20catalog%20table%20and%20its%20core%20constraints&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20095%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-095%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20and%20execute%20our%20catalog%20schema%20SQL%20file%20in%20the%20study%20database.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B094.%20Define%20subject%20domains%20and%20semesters%20as%20PostgreSQL%20enums%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-094%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20id%2C%20name%2C%20description%2C%20numeric%20price%2C%20integer%20counts%20and%20enum%20columns.%20Map%20them%20to%20subject%20ID%2Fname%2Fdescription%2C%20estimated%20minutes%2C%20page%2Fchapter%20counts%2C%20domain%20and%20semester.%0A2.%20Create%20our%20catalog%20table%20with%20the%20corresponding%20SQL%20types%2C%20primary%20key%2C%20UNIQUE%2C%20NOT%20NULL%2C%20nonnegative%20CHECK%20conditions%20and%20enum%20defaults.%20Choose%20names%20for%20these%20new%20fields%20once%20and%20document%20the%20mapping%20to%20the%20teacher%27s%20columns%3B%20do%20not%20rename%20existing%20functions.%0A3.%20Use%20disposable%20queries%20to%20explain%20a%20duplicate%20unique%20value%2C%20a%20missing%20required%20value%20and%20a%20negative%20count.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20core%20table%20enforces%20the%20same%20demonstrated%20integrity%20mechanisms.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Attempt%20one%20duplicate%20name%2C%20negative%20count%20and%20omitted%20defaulted%20value%3B%20explain%20each%20result.%0A
[roadmap-action-096]: https://github.com/infoid26/Website/issues/new?title=096.%20Add%20concept%20arrays%2C%20boolean%20metadata%20and%20addition%20timestamps&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20096%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-096%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Complete%20the%20same%20schema%20SQL%20file%3B%20use%20the%20local%20study%20database.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B095.%20Create%20the%20catalog%20table%20and%20its%20core%20constraints%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-095%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20VARCHAR%5B%5D%20ingredients%2C%20BOOLEAN%20flag%2C%20image%20filename%20and%20timestamp%20default.%0A2.%20Complete%20our%20table%20with%20concept%20arrays%2C%20the%20agreed%20class%20boolean%20equivalent%2C%20image%20filenames%20and%20insertion%20timestamp%20defaults.%20Explain%20NULL%2C%20empty%20array%20and%20a%20default%20value%20separately.%0A3.%20Query%20one%20disposable%20row%20omitting%20defaulted%20values%20and%20inspect%20the%20stored%20result%3B%20do%20not%20build%20a%20new%20calculator%2C%20login%20or%20upload%20feature%20from%20these%20columns.%0A4.%20Now%20that%20the%20table%20and%20its%20sequence%20exist%2C%20apply%20the%20corresponding%20application-role%20grants%20and%20confirm%20it%20can%20read%20the%20table%3B%20do%20not%20confuse%20connection%20privileges%20with%20table%20privileges.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20teacher%20data-type%20roles%20are%20represented%20and%20optional%2Fdefaulted%20values%20are%20understood.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compare%20an%20omitted%20defaulted%20field%2C%20explicit%20NULL%20and%20an%20empty%20concept%20array%20on%20disposable%20rows.%0A
[roadmap-action-097]: https://github.com/infoid26/Website/issues/new?title=097.%20Insert%20representative%20subject%20records&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20097%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-097%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20our%20catalog%20seed%20SQL%20and%20add%20the%20approved%20images%20under%20resurse%2Fimagini%2Fproduse%2F.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B096.%20Add%20concept%20arrays%2C%20boolean%20metadata%20and%20addition%20timestamps%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-096%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20multi-row%20INSERT%20and%20array%20literals.%0A2.%20Populate%20our%20table%20with%20team-supplied%20or%20clearly%20marked%20practice%20subjects%2C%20concepts%20and%20images.%20Include%20multiple%20domains%2Fsemesters%2C%20decimal%20minute%20values%2C%20equal-minute%20names%20and%20relevant%20page-count%20boundaries%20for%20later%20filters.%0A3.%20Verify%20encoding%20and%20filenames.%20Do%20not%20present%20practice%20estimates%20or%20example%20concepts%20as%20an%20official%20exam%20syllabus.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20data%20supports%20the%20existing%20catalog%20mechanisms%20and%20includes%20the%20cases%20needed%20to%20learn%20filtering%20and%20sorting.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20practice%20row%20and%20explain%20array%2C%20boolean%2C%20NULL%20and%20default%20values.%0A
[roadmap-action-098]: https://github.com/infoid26/Website/issues/new?title=098.%20Query%20and%20inspect%20the%20inserted%20data%20in%20PostgreSQL&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20098%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-098%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60prajituri.sql%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20local%20query%20window%3B%20keep%20actual%20schema%2Fseed%20files%20as%20the%20source%20of%20our%20study%20data.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B097.%20Insert%20representative%20subject%20records%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-097%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Run%20SELECT%20%2A%20on%20our%20table%20and%20locate%20columns%2Fdefaults%2Farrays%20in%20the%20returned%20rows.%0A2.%20Practice%20WHERE%20conditions%20for%20semester%20and%20ID%20before%20writing%20the%20equivalent%20server%20route%3B%20compare%20one%20result%20row%2C%20multiple%20rows%20and%20no%20rows.%0A3.%20Change%20a%20practice%20record%27s%20numeric%20value%2C%20query%20again%20and%20roll%20back%20or%20restore%20the%20practice%20change.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20identify%20the%20rows%20that%20the%20future%20Node%20queries%20should%20return.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Query%20a%20matching%20ID%20and%20nonexistent%20ID%2C%20then%20compare%20those%20results%20with%20a%20semester%20returning%20multiple%20rows.%0A
[roadmap-action-099]: https://github.com/infoid26/Website/issues/new?title=099.%20Connect%20Node%20to%20PostgreSQL%20with%20pg.Client&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20099%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-099%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20and%20dependencies%3B%20use%20local%20configuration%20values.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B098.%20Query%20and%20inspect%20the%20inserted%20data%20in%20PostgreSQL%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-098%29%3B%20%5B071.%20Introduce%20the%20generic%20named-wildcard%20page%20route%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Install%20pg%20and%20read%20the%20teacher%27s%20pg.Client%20configuration%20and%20connect%20call.%0A2.%20Connect%20our%20Node%20application%20to%20the%20already%20created%20study%20database%20using%20its%20own%20role%20values.%20Run%20a%20read%20query%20and%20inspect%20err%2C%20result%20and%20rows.%0A3.%20Explain%20asynchronous%20query%20callbacks%20and%20distinguish%20connection%20failure%2C%20failed%20query%20and%20an%20empty%20successful%20result.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20application%20reads%20the%20intended%20table%20and%20query%20result%20shapes%20can%20be%20explained%20before%20adding%20catalog%20rendering.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20connection%20parameter%20in%20a%20practice%20copy%20and%20read%20the%20resulting%20error.%0A
[roadmap-action-100]: https://github.com/infoid26/Website/issues/new?title=100.%20Query%20the%20subject%20rows%20from%20a%20catalog%20route&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20100%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-100%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20reuse%20the%20existing%20database%20client%20and%20error%20helper.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B099.%20Connect%20Node%20to%20PostgreSQL%20with%20pg.Client%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-099%29%3B%20%5B085.%20Handle%20invalid%20template%20requests%20and%20missing%20pages%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-085%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20%2Fproduse%20handler%20and%20its%20inner%20database%20query%20in%20the%20teacher%20server.%0A2.%20Add%20the%20equivalent%20catalog%20handler%20for%20our%20table%2C%20after%20the%20specific%20homepage%20routes%20and%20before%20the%20generic%20fallback.%20Query%20all%20catalog%20rows.%0A3.%20Handle%20a%20query%20error%20with%20the%20existing%20shared%20error%20definition.%20For%20this%20step%20inspect%20successful%20rows%20in%20a%20local%20development%20response%2Flog%20before%20moving%20on%20to%20the%20catalog%20template.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20route%20obtains%20the%20expected%20rows%2C%20distinguishes%20an%20error%20from%20an%20empty%20list%20and%20does%20not%20fall%20through%20to%20generic%20lookup.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Temporarily%20query%20a%20missing%20table%20in%20the%20personal%20copy%20and%20trace%20the%20database%20error%20to%20the%20shared%20error%20response.%0A
[roadmap-action-101]: https://github.com/infoid26/Website/issues/new?title=101.%20Render%20subject%20cards%20from%20the%20returned%20catalog%20rows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20101%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-101%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Fproduse.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Fpagini%2Fproduse.ejs%3B%20edit%20its%20handler%20in%20index.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B100.%20Query%20the%20subject%20rows%20from%20a%20catalog%20route%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-100%29%3B%20%5B068.%20Extract%20the%20shared%20footer%20fragment%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20EJS%20article%20loop%2C%20value%20spans%2C%20figure%2C%20selection%20checkbox%20and%20ID-based%20name%2Fimage%20links.%0A2.%20Create%20views%2Fpagini%2Fproduse.ejs%20with%20our%20shared%20fragments%20and%20corresponding%20subject%20labels.%20Pass%20the%20returned%20rows%20from%20the%20catalog%20handler%3B%20create%20an%20initially%20empty%20options%20list%20until%20the%20enum%20task.%0A3.%20Render%20numeric%20and%20category%20fields%2C%20images%20and%20stable%20IDs%3B%20explain%20the%20path%20from%20query%20rows%20through%20locals%20to%20generated%20HTML.%20Use%20escaped%20output%20for%20literal%20data.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20source%20row%20appears%20as%20a%20subject%20card%20and%20database%20edits%20affect%20the%20generated%20catalog.%20Links%20can%20be%20prepared%20for%20the%20detail%20route%20introduced%20next.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trace%20one%20field%20from%20SQL%20to%20rez.rows%20to%20an%20EJS%20span.%0A
[roadmap-action-102]: https://github.com/infoid26/Website/issues/new?title=102.%20Read%20enum%20values%20to%20populate%20catalog%20options&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20102%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-102%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20and%20views%2Fpagini%2Fproduse.ejs%3B%20create%20the%20domain%20select%20if%20absent.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B101.%20Render%20subject%20cards%20from%20the%20returned%20catalog%20rows%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-101%29%3B%20%5B094.%20Define%20subject%20domains%20and%20semesters%20as%20PostgreSQL%20enums%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-094%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20enum_range%2C%20unnest%20and%20the%20result%20field%20named%20unnest%20in%20the%20teacher%27s%20category%20query.%0A2.%20Query%20our%20domain%20enum%2C%20handle%20that%20query%27s%20error%20as%20well%20as%20the%20catalog%20query%27s%20error%2C%20and%20pass%20the%20returned%20options%20to%20the%20existing%20catalog%20template.%0A3.%20Add%20the%20teacher%27s%20domain%20select%20and%20EJS%20option%20loop%20to%20that%20page.%20Other%20filter%20controls%20and%20client-side%20behavior%20come%20in%20the%20next%20catalog%20stage.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Domain%20options%20come%20from%20the%20enum%20instead%20of%20a%20second%20handwritten%20list.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20domain%20in%20the%20practice%20database%20and%20inspect%20the%20corresponding%20option.%0A
[roadmap-action-103]: https://github.com/infoid26/Website/issues/new?title=103.%20Filter%20catalog%20routes%20by%20semester%20query%20parameters&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20103%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-103%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%20and%20views%2Ffragmente%2Fheader.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B102.%20Read%20enum%20values%20to%20populate%20catalog%20options%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-102%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20req.query.tip%20and%20the%20teacher%27s%20optional%20WHERE%20clause%2C%20then%20inspect%20the%20submenu%20URLs.%0A2.%20Add%20semester-specific%20query%20URLs%20and%20the%20full-catalog%20URL%20to%20our%20existing%20catalog%20menu%2C%20using%20the%20same%20template%20and%20route.%0A3.%20Use%20a%20parameterized%20WHERE%20value%20instead%20of%20inserting%20request%20text%20directly%20into%20SQL.%20Explain%20that%20server%20filtering%20decides%20which%20rows%20reach%20the%20browser%20before%20its%20later%20filters%20run.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20full%20catalog%20and%20each%20valid%20semester%20URL%20return%20the%20expected%20rows%20with%20handled%20query%20errors.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compare%20a%20URL%20query%20parameter%20with%20a%20browser-only%20dropdown%20filter.%0A
[roadmap-action-104]: https://github.com/infoid26/Website/issues/new?title=104.%20Read%20a%20subject%20ID%20from%20a%20path%20parameter&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20104%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-104%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20index.js%3B%20reuse%20existing%20database%20and%20error%20helpers.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B103.%20Filter%20catalog%20routes%20by%20semester%20query%20parameters%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-103%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20%2Fprodus%2F%3Aid%2C%20req.params%2C%20query%20callbacks%20and%20rowCount%20in%20the%20teacher%20server.%0A2.%20Add%20the%20same%20ID-based%20detail%20route%20for%20our%20catalog.%20Validate%20the%20ID%20form%20and%20pass%20it%20as%20a%20SQL%20parameter.%0A3.%20Return%20the%20shared%20404%20for%20no%20matching%20row%20and%20the%20existing%20database-error%20page%20for%20a%20failed%20query.%20Explain%20the%20difference%20from%20query-string%20semester%20filtering.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Existing%20and%20nonexistent%20IDs%20follow%20the%20intended%20route%20branches.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20requested%20ID%20and%20explain%20req.params%20versus%20req.query.%0A
[roadmap-action-105]: https://github.com/infoid26/Website/issues/new?title=105.%20Render%20the%20complete%20subject%20detail%20template&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20105%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-105%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Fprodus.ejs%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20views%2Fpagini%2Fprodus.ejs%3B%20finish%20res.render%20in%20its%20ID%20route.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B104.%20Read%20a%20subject%20ID%20from%20a%20path%20parameter%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-104%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20detail%20locals%20and%20every%20displayed%20field%2C%20including%20description%2C%20array%2C%20boolean%2C%20timestamp%20and%20image.%0A2.%20Create%20views%2Fpagini%2Fprodus.ejs%20using%20the%20shared%20fragments%20and%20valid%20document%20markup.%20Render%20the%20matched%20row%20using%20the%20agreed%20subject%20labels%20and%20fields.%0A3.%20Verify%20both%20the%20catalog%20name%20link%20and%20image%20link%20open%20the%20corresponding%20detail%20record.%20Explain%20how%20each%20displayed%20value%20maps%20back%20to%20a%20database%20column.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20detail%20page%20displays%20all%20corresponding%20teacher%20fields%20and%20the%20catalog%20links%20identify%20the%20same%20record.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trace%20one%20concept%20array%2C%20boolean%20and%20timestamp%20from%20a%20database%20row%20to%20the%20detail%20template.%0A
[roadmap-action-106]: https://github.com/infoid26/Website/issues/new?title=106.%20Style%20catalog%20cards%20and%20selection%20controls&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20106%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-106%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fproduse.css%60%3B%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fproduse.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%2Flink%20resurse%2Fcss%2Fproduse.css%20on%20the%20catalog%20page.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B101.%20Render%20subject%20cards%20from%20the%20returned%20catalog%20rows%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-101%29%3B%20%5B105.%20Render%20the%20complete%20subject%20detail%20template%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-105%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20teacher%27s%20product%20grid%2C%20heading%2C%20image%2C%20flex%20info%20row%20and%20positioned%20selection%20label%20styles.%0A2.%20Style%20our%20existing%20catalog%20elements%20with%20the%20same%20grid%2C%20radius%2C%20clipping%2C%20shadow%2C%20border%20and%20positioning%20mechanisms.%0A3.%20Check%20that%20page-specific%20CSS%20affects%20the%20catalog%20instead%20of%20restyling%20the%20homepage%20overview%20with%20a%20similar%20ID.%0A4.%20Inspect%20.info-produse%20and%20.selectat%20even%20though%20the%20active%20catalog%20markup%20does%20not%20use%20them.%20Exercise%20these%20existing%20declarations%20on%20a%20temporary%20practice%20element%3B%20do%20not%20invent%20selection-highlighting%20JavaScript%20or%20a%20new%20panel%20from%20unused%20CSS.%20Compare%20the%20alternate%20product%20stylesheet%2C%20which%20omits%20.selectat.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20existing%20catalog%20cards%20demonstrate%20all%20corresponding%20teacher%20layout%20mechanisms.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20info%20row%27s%20flex%20sizing%20and%20the%20selection%20label%27s%20absolute%20offset.%0A
[roadmap-action-107]: https://github.com/infoid26/Website/issues/new?title=107.%20Style%20the%20subject%20detail%20page%20and%20alternating%20rows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20107%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-107%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20PostgreSQL%20%E2%80%94%20database%2C%20catalog%20and%20detail%20page.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fprodus.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%2Flink%20resurse%2Fcss%2Fprodus.css%20on%20the%20detail%20page.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B105.%20Render%20the%20complete%20subject%20detail%20template%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-105%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20the%20centered%20detail%20article%2C%20label%2Fvalue%20weights%2C%20odd%2Feven%20paragraphs%2C%20image%20size%20and%20700px%20width%20rule.%0A2.%20Apply%20the%20same%20mechanisms%20to%20the%20existing%20subject%20detail%20template.%0A3.%20Add%20a%20temporary%20paragraph%20in%20a%20practice%20copy%20and%20predict%20how%20nth-of-type%20styling%20shifts%3B%20restore%20the%20intended%20fields.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20detail%20fields%20remain%20readable%20with%20the%20teacher%27s%20alternating-row%20and%20responsive%20behavior.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20paragraph%20in%20a%20practice%20copy%20and%20predict%20how%20the%20alternating%20colors%20shift.%0A
[roadmap-action-108]: https://github.com/infoid26/Website/issues/new?title=108.%20Build%20the%20catalog%20filter%20controls%20without%20filtering%20logic%20yet&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20108%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-108%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20views%2Fpagini%2Fproduse.ejs%3B%20reuse%20existing%20catalog%20cards%20and%20domain%20select.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B102.%20Read%20enum%20values%20to%20populate%20catalog%20options%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-102%29%3B%20%5B106.%20Style%20catalog%20cards%20and%20selection%20controls%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-106%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20catalog%20form%20controls%20in%20the%20teacher%27s%20produse.ejs.%20Reuse%20the%20domain%20select%20already%20added%20from%20the%20enum%20query.%0A2.%20Add%20the%20text%20input%2C%20page-count%20radio%20group%20with%20All%2C%20minimum-minute%20range%20and%20value%20label%2C%20filter%2Freset%20buttons%2C%20sort%20buttons%20and%20shortcut%20instruction%20using%20corresponding%20labels%20and%20identifiers.%0A3.%20Explain%20value%20versus%20checked%2C%20shared%20radio%20name%20and%20select%20options%20before%20attaching%20behavior.%20Leave%20unavailable%20actions%20clearly%20in%20their%20staged%20implementation%20state.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Every%20teacher%20control%20role%20is%20represented%20once%20and%20controls%20are%20wired%20to%20stable%20DOM%20IDs%2Fclasses%20for%20the%20next%20steps.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20input.value%2C%20checked%2C%20shared%20name%2C%20min%2Fmax%20and%20the%20All%20options.%0A
[roadmap-action-109]: https://github.com/infoid26/Website/issues/new?title=109.%20Display%20the%20range%20value%20when%20it%20changes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20109%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-109%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fjs%2Fproduse.js%3B%20include%20it%20in%20views%2Fpagini%2Fproduse.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B108.%20Build%20the%20catalog%20filter%20controls%20without%20filtering%20logic%20yet%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-108%29%3B%20%5B051.%20Read%20the%20teacher%27s%20event%20handlers%20and%20practice%20basic%20DOM%20operations%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Load%20our%20catalog%20script%20only%20on%20the%20catalog%20page%20and%20attach%20its%20initialization%20when%20the%20required%20DOM%20exists.%0A2.%20Read%20the%20range%20value%20in%20an%20onchange%20handler%20and%20update%20the%20adjacent%20span%2C%20using%20the%20teacher%27s%20callback%2Fthis%2Ftemplate-literal%20mechanism.%0A3.%20Change%20the%20range%20and%20explain%20that%20updating%20the%20label%20does%20not%20itself%20filter%20cards.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20label%20reflects%20the%20current%20range%20value%20without%20errors%20on%20unrelated%20pages.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20the%20displayed%20label%20formatting%20and%20explain%20this.value.%0A
[roadmap-action-110]: https://github.com/infoid26/Website/issues/new?title=110.%20Filter%20subject%20names%20by%20normalized%20prefix&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20110%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-110%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js%3B%20reuse%20existing%20catalog%20controls%20and%20value%20spans.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B109.%20Display%20the%20range%20value%20when%20it%20changes%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-109%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20filter%20button%20handler%20and%20normalized%20name%20comparison%20in%20the%20teacher%20script.%0A2.%20Get%20the%20input%20value%2C%20trim%20and%20lowercase%20it%3B%20iterate%20the%20card%20collection%20and%20compare%20each%20normalized%20name%20with%20startsWith.%0A3.%20Show%2Fhide%20cards%20for%20this%20first%20condition.%20Test%20empty%20input%20and%20a%20mixed-case%20prefix%3B%20compare%20includes%20only%20in%20a%20practice%20copy.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Name%20filtering%20uses%20the%20same%20prefix%20mechanism%20as%20the%20teacher%20and%20does%20not%20introduce%20FAQ%20search.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20startsWith%20with%20includes%20in%20a%20practice%20copy%20and%20explain%20the%20difference.%0A
[roadmap-action-111]: https://github.com/infoid26/Website/issues/new?title=111.%20Read%20radio%20intervals%20and%20filter%20numeric%20page%20counts&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20111%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-111%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20the%20existing%20catalog%20script%20and%2C%20only%20if%20needed%2C%20its%20radio%20values.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B110.%20Filter%20subject%20names%20by%20normalized%20prefix%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-110%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20named%20radio%20collection%20and%20checked%20loop%2C%20including%20break%20and%20the%20All%20case.%0A2.%20Split%20the%20selected%20range%20into%20bounds%2C%20convert%20to%20numbers%2C%20read%20each%20card%27s%20page%20count%20and%20apply%20lower-inclusive%2Fupper-exclusive%20interval%20logic.%0A3.%20Combine%20that%20predicate%20with%20the%20existing%20name%20condition%20and%20test%20exact%20boundary%20values.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20and%20each%20interval%20behave%20as%20documented%2C%20including%20values%20equal%20to%20the%20bounds.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Test%20values%20exactly%20at%20both%20boundaries%20and%20change%20one%20range.%0A
[roadmap-action-112]: https://github.com/infoid26/Website/issues/new?title=112.%20Filter%20subjects%20by%20the%20minimum%20study-minute%20value&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20112%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-112%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B111.%20Read%20radio%20intervals%20and%20filter%20numeric%20page%20counts%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-111%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20source%27s%20price%20parsing%20and%20%3E%3D%20comparison%20against%20the%20range.%0A2.%20Parse%20our%20displayed%20study%20minutes%20with%20parseFloat%20and%20compare%20to%20the%20selected%20minimum.%20Combine%20with%20the%20current%20name%2Fpage%20conditions.%0A3.%20Test%20a%20decimal%20value%20and%20an%20item%20exactly%20equal%20to%20the%20threshold%3B%20compare%20the%20alternate%20lesson%27s%20strict%20%3E%20only%20in%20a%20practice%20copy.%0A4.%20Inspect%20the%20type%20returned%20by%20input.value%20and%20distinguish%20explicit%20numeric%20parsing%20from%20implicit%20comparison%20coercion%20in%20the%20original%20script.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20threshold%20includes%20equality%20as%20in%20the%20active%20teacher%20script%20and%20preserves%20decimals.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Use%20a%20value%20equal%20to%20the%20threshold%20and%20explain%20why%20%3E%3D%20differs%20from%20%3E.%0A
[roadmap-action-113]: https://github.com/infoid26/Website/issues/new?title=113.%20Add%20domain%20matching%20and%20combine%20all%20filter%20predicates&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20113%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-113%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js%3B%20reuse%20the%20enum-backed%20select.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B112.%20Filter%20subjects%20by%20the%20minimum%20study-minute%20value%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-112%29%3B%20%5B103.%20Filter%20catalog%20routes%20by%20semester%20query%20parameters%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-103%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20select%20value%2C%20normalized%20category%20comparison%20and%20four%20conditions%20joined%20with%20%26%26.%0A2.%20Add%20domain%2FAll%20matching%20to%20our%20existing%20name%2C%20page-interval%20and%20minimum-minute%20predicates.%0A3.%20Test%20one%20subject%20satisfying%20every%20condition%2C%20one%20failing%20each%20individual%20condition%2C%20and%20no%20matches.%20Explain%20why%20this%20does%20not%20fetch%20new%20rows%20outside%20the%20server-filtered%20semester.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Only%20cards%20matching%20every%20active%20browser%20condition%20remain%20visible.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Choose%20four%20cases%20that%20each%20fail%20a%20different%20predicate%20and%20explain%20the%20combined%20%26%26%20result.%0A
[roadmap-action-114]: https://github.com/infoid26/Website/issues/new?title=114.%20Reset%20all%20filter%20controls%20and%20restore%20catalog%20visibility&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20114%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-114%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B113.%20Add%20domain%20matching%20and%20combine%20all%20filter%20predicates%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-113%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Compare%20the%20active%20source%27s%20partial%20reset%20with%20the%20alternate%20lesson%27s%20reset%20of%20all%20controls%20and%20label.%0A2.%20Reset%20our%20text%2C%20radio%2C%20range%2C%20displayed%20range%20value%20and%20domain%20select%2C%20then%20show%20all%20current%20catalog%20cards.%0A3.%20Verify%20a%20second%20filter%20after%20reset%20and%20preserve%20selected-subject%20state.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Reset%20restores%20a%20consistent%20initial%20control%20state%20rather%20than%20leaving%20a%20hidden%20category%2Fminimum%20active.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Leave%20a%20domain%20selected%20in%20a%20practice%20reset%20and%20demonstrate%20the%20inconsistent%20next%20filter.%0A
[roadmap-action-115]: https://github.com/infoid26/Website/issues/new?title=115.%20Sort%20existing%20subject%20cards%20by%20study%20minutes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20115%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-115%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js%3B%20reuse%20existing%20sort%20controls.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B114.%20Reset%20all%20filter%20controls%20and%20restore%20catalog%20visibility%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-114%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20getElementsByClassName%2C%20Array.from%2C%20sort%2C%20numeric%20comparison%20and%20appendChild%20in%20the%20teacher%27s%20sort%20helper.%0A2.%20Convert%20the%20current%20card%20collection%20to%20an%20array%2C%20compare%20parsed%20numeric%20minute%20values%20and%20append%20existing%20nodes%20in%20ascending%20order.%20Wire%20the%20ascending%20button.%0A3.%20Explain%20why%20appendChild%20moves%20the%20same%20nodes%20and%20why%20a%20live%20collection%20should%20not%20be%20reordered%20naively%20during%20traversal.%20Test%20decimals.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Ascending%20numeric%20order%20is%20correct%2C%20no%20cards%20are%20duplicated%20and%20existing%20filtering%2Fcheckbox%20DOM%20state%20is%20retained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20existing%20card%20nodes%20after%20numeric%20sorting%20and%20verify%20that%20a%20checked%20checkbox%20remains%20the%20same%20DOM%20node.%0A
[roadmap-action-116]: https://github.com/infoid26/Website/issues/new?title=116.%20Break%20sort%20ties%20by%20name%20and%20support%20descending%20order&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20116%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-116%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B115.%20Sort%20existing%20subject%20cards%20by%20study%20minutes%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-115%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20numeric%20inequality%20branch%2C%20localeCompare%20and%20semn%20direction%20argument.%0A2.%20Extend%20the%20existing%20comparator%20with%20normalized%20subject-name%20ordering%20when%20minutes%20are%20equal%20and%20reuse%20the%20same%20helper%20for%20descending%20order.%0A3.%20Test%20equal-minute%20names%20and%20decimal%20values%3B%20compare%20the%20lesson%20variant%27s%20parseInt%20conversion%20and%20explain%20its%20loss%20of%20fractions.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20directions%20and%20the%20secondary%20name%20criterion%20work%20through%20the%20same%20helper%2C%20without%20a%20second%20card%20list.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Reverse%20the%20direction%20and%20explain%20why%20the%20alternate%20version%27s%20parseInt%20can%20lose%20decimal%20precision.%0A
[roadmap-action-117]: https://github.com/infoid26/Website/issues/new?title=117.%20Handle%20Alt%2BC%20and%20sum%20the%20visible%20subjects&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20117%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-117%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B116.%20Break%20sort%20ties%20by%20name%20and%20support%20descending%20order%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-116%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20keyboard%20event%20fields%20and%20sum%20loop.%0A2.%20Handle%20the%20shortcut%20and%20sum%20the%20numeric%20minute%20values%20for%20visible%20cards.%20First%20inspect%20the%20value%20in%20a%20local%20development%20check.%0A3.%20Compare%20inline%20style.display%20with%20getComputedStyle%20in%20the%20alternate%20script%20and%20test%20after%20filtering%2Fsorting.%20Account%20for%20browser%2FOS%20shortcut%20interception%20when%20testing.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20computed%20sum%20includes%20exactly%20the%20visible%20cards%20and%20keyboard%20event%20conditions%20can%20be%20explained.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20After%20filtering%2C%20calculate%20the%20visible-card%20sum%20manually%20and%20compare%20inline%20display%20with%20getComputedStyle.%0A
[roadmap-action-118]: https://github.com/infoid26/Website/issues/new?title=118.%20Insert%20one%20temporary%20total%20and%20remove%20it%20with%20a%20timer&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20118%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-118%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse.js%3B%20reuse%20the%20existing%20shortcut%20instruction%20element.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B117.%20Handle%20Alt%2BC%20and%20sum%20the%20visible%20subjects%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-117%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20createElement%2C%20innerHTML%2Ftext%20value%20assignment%2C%20ID%20guard%2C%20insertBefore%20and%20setTimeout%2Fremove%20in%20the%20teacher%27s%20shortcut%20code.%0A2.%20Display%20the%20already%20computed%20total%20in%20a%20newly%20created%20paragraph%20at%20the%20corresponding%20location.%20Avoid%20adding%20another%20result%20while%20the%20current%20one%20exists.%0A3.%20Remove%20it%20after%202000ms%20and%20test%20repeated%20shortcut%20presses.%20Explain%20parentNode%2C%20nextElementSibling%20and%20the%20callback%20delay.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Only%20one%20temporary%20result%20exists%20at%20a%20time%20and%20it%20is%20removed%20without%20disturbing%20the%20original%20instruction%20or%20cards.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Filter%20the%20cards%2C%20calculate%20the%20expected%20total%2C%20and%20change%20the%20timeout.%0A
[roadmap-action-119]: https://github.com/infoid26/Website/issues/new?title=119.%20Save%20selected%20subject%20IDs%20in%20localStorage&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20119%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-119%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse-cos.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Create%20resurse%2Fjs%2Fproduse-cos.js%3B%20include%20it%20on%20views%2Fpagini%2Fproduse.ejs.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B118.%20Insert%20one%20temporary%20total%20and%20remove%20it%20with%20a%20timer%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-118%29%3B%20%5B053.%20Persist%20and%20restore%20the%20theme%20with%20localStorage%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-053%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20checkbox%20onchange%20handlers%20in%20produse-cos.js%20and%20the%20comma-separated%20ID%20representation.%0A2.%20Create%20the%20separate%20selection%20script%20on%20the%20catalog%20page.%20For%20each%20selection%20change%2C%20read%2Fsplit%20the%20saved%20IDs%2C%20add%20with%20push%20or%20remove%20with%20indexOf%2Fsplice%2C%20and%20save%20with%20join.%0A3.%20Use%20stable%20checkbox%20values%20from%20database%20IDs%20and%20inspect%20the%20stored%20string%20while%20selecting%2Fdeselecting.%20This%20is%20not%20a%20checkout%20or%20a%20quantity%20system.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Selecting%20and%20deselecting%20updates%20the%20intended%20ID%20list%20without%20replacing%20unrelated%20preferences.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Select%20two%20IDs%2C%20remove%20one%20and%20explain%20the%20exact%20stored%20string.%0A
[roadmap-action-120]: https://github.com/infoid26/Website/issues/new?title=120.%20Restore%20selected%20checkboxes%20and%20tolerate%20absent%20IDs&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20120%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-120%0A%0A%2A%2AType%3A%2A%2A%20Website%20implementation.%0A%0A%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript%20%E2%80%94%20build%20each%20interaction%20separately.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fjs%2Fproduse-cos.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Edit%20resurse%2Fjs%2Fproduse-cos.js.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B119.%20Save%20selected%20subject%20IDs%20in%20localStorage%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-119%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20source%27s%20load%20listener%2C%20ternary%20default%2C%20split%20and%20attribute%20querySelector%20lookup.%0A2.%20On%20load%2C%20restore%20the%20boxes%20for%20saved%20IDs%20visible%20on%20the%20current%20catalog%20page.%20Guard%20lookups%20for%20IDs%20absent%20because%20of%20server-side%20semester%20filtering.%0A3.%20Reload%2C%20navigate%20between%20semester%20URLs%20and%20deselect%20an%20item%20to%20verify%20persistence.%20Keep%20this%20handler%20independent%20from%20the%20catalog%20script%27s%20own%20initialization.%0A4.%20Complete%20a%20combined%20check%20of%20the%20finished%20website%20against%20the%20active%20teacher%20templates%3A%20homepage%20section%20order%20and%20one%20FAQ%2C%20shared%20header%2Ffooter%2Fhead%2C%20secondary%20page%2C%20full%20and%20semester-filtered%20catalogs%2C%20every%20detail%20field%2C%20and%20defined%20error%20responses.%20Check%20desktop%2F1000px%2F700px%2F500px%20behavior%2C%20both%20media-caption%20languages%2C%20theme%2Fcookie%20persistence%2C%20gallery%20sources%2Fmonth%20rules%2C%20combined%20filters%2Freset%2Fsort%2Ftemporary%20sum%2C%20and%20saved%20IDs%20across%20reload%20and%20semester%20navigation.%20Record%20the%20corresponding%20existing%20task%20for%20any%20mismatch%20and%20fix%20it%20before%20calling%20the%20implementation%20complete%3B%20do%20not%20add%20another%20feature%20or%20duplicate%20page.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Selections%20survive%20reload%2Fnavigation%20and%20absent%20IDs%20do%20not%20throw%20an%20error.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Save%20an%20ID%20absent%20from%20the%20current%20semester%20view%2C%20reload%20and%20explain%20the%20null%20querySelector%20guard.%0A
[roadmap-action-121]: https://github.com/infoid26/Website/issues/new?title=121.%20Study%20the%20unconnected%20calendar%20stylesheet%20with%20a%20small%20isolated%20fixture&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20121%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-121%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Fcss%2Fcalendar.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20an%20isolated%20local%20fixture%3B%20no%20class%20website%20feature%20or%20extra%20page.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B023.%20Build%20the%20desktop%20homepage%20grid%20with%20named%20areas%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-023%29%3B%20%5B028.%20Style%20announcement%20dates%20with%20attribute%20and%20sibling%20selectors%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20calendar.css%20and%20verify%20that%20the%20active%20teacher%20templates%20do%20not%20contain%20its%20calendar%20markup.%0A2.%20In%20a%20personal%20practice%20fixture%2C%20supply%20seven%20header%20cells%20and%20the%20.zi%2F.eveniment%20class%20combinations%20to%20exercise%20the%20seven-column%20grid%20and%20nth-child%28n%2B8%29%20conditions.%0A3.%20Change%20the%20header-cell%20count%20and%20explain%20the%20selector%20consequence.%20Do%20not%20publish%20a%20new%20calendar%20generator%20or%20event%20system.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20existing%20CSS%20example%20is%20understood%20without%20adding%20behavior%20absent%20from%20the%20teacher%20application.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20first%20seven%20header%20cells%20and%20explain%20how%20the%20n%2B8%20selector%20changes%20its%20targets.%0A
[roadmap-action-122]: https://github.com/infoid26/Website/issues/new?title=122.%20Compare%20the%20teacher%27s%20alternative%20CSS%20layout&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20122%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-122%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fgeneral-v.css%60%3B%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fgeneral1000-v.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20personal%20practice%20copy%20of%20the%20existing%20homepage%20and%20alternate%20stylesheets.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B025.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%29%3B%20%5B039.%20Decorate%20the%20back-to-top%20control%20with%20a%20pseudo-element%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-039%29%3B%20%5B040.%20Style%20the%20named%20iframe%20tabs%20using%20flex%20and%20gradients%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-040%29%3B%20%5B047.%20Generate%20schedule%20row%20codes%20with%20counters%20and%20nth-child%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20general-v.css%20and%20general1000-v.css%20from%20lectiile_urmatoare%2C%20which%20the%20active%20head%20does%20not%20load.%0A2.%20In%20a%20practice%20copy%20compare%20the%20two%20grid%20maps%2C%20spacing%20variables%2C%20Roman%20row-counter%20output%2C%20circular%20back-to-top%20control%20and%20row-reversed%20iframe%20layout.%0A3.%20Switch%20one%20stylesheet%20version%20at%20a%20time%20and%20explain%20what%20changes%3B%20keep%20one%20chosen%20active%20layout%20in%20the%20class%20website%20rather%20than%20adding%20a%20second%20homepage.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20unique%20mechanisms%20of%20the%20alternate%20source%20are%20exercised%20and%20identified%20as%20alternatives.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Swap%20only%20the%20alternate%20layout%20stylesheet%20and%20compare%20its%20grid%20map%2C%20Roman%20counter%2C%20circular%20top%20control%20and%20iframe%20direction.%0A
[roadmap-action-123]: https://github.com/infoid26/Website/issues/new?title=123.%20Practice%20the%20delayed%20heading%20animation%20in%20the%20alternate%20CSS&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20123%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-123%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fgeneral-v.css%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20the%20existing%20heading%20in%20a%20personal%20practice%20copy.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B122.%20Compare%20the%20teacher%27s%20alternative%20CSS%20layout%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-122%29%3B%20%5B034.%20Animate%20submenu%20opening%20with%20keyframes%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-034%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Inspect%20misca_titlu%2C%20animation-delay%2C%20animation-fill-mode%2C%20opacity%20and%20translateX%20in%20general-v.css.%0A2.%20Exercise%20this%20animation%20on%20the%20existing%20heading%20in%20a%20personal%20copy.%20Predict%20its%20appearance%20before%20the%20delay%2C%20during%20the%20animation%20and%20after%20completion.%0A3.%20Change%20delay%2Ffill-mode%20and%20explain%20how%20the%20initial%20hidden%2Ftranslated%20state%20relates%20to%20the%20keyframe.%20Do%20not%20add%20a%20second%20title%20or%20page%20to%20our%20site.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20modify%20every%20timing%2Fstate%20part%20of%20this%20source%20animation.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20animation-delay%20and%20fill-mode%3B%20predict%20the%20heading%20before%20and%20after%20the%20animation.%0A
[roadmap-action-124]: https://github.com/infoid26/Website/issues/new?title=124.%20Study%20the%20unused%20ingredient%20JSON%20as%20grouped%20and%20indexed%20concept%20data&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20124%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-124%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60resurse%2Flectiile_urmatoare%2Fjson%2Fingrediente.json%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjson%2Fanunturi.json%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20separate%20practice%20copy%20of%20the%20supplied%20JSON%20files.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B086.%20Load%20the%20gallery%20filename%2C%20caption%20and%20month%20metadata%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-086%29%3B%20%5B096.%20Add%20concept%20arrays%2C%20boolean%20metadata%20and%20addition%20timestamps%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-096%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20groups%20array%20and%20ingredient-name%20dictionary%20in%20ingrediente.json.%0A2.%20In%20a%20practice%20copy%20map%20the%20same%20structures%20to%20concept%20groups%20and%20per-concept%20properties%3B%20retrieve%20a%20dictionary%20entry%20using%20a%20name%20from%20a%20group%20and%20change%20one%20nested%20number.%0A3.%20Inspect%20the%20empty%20anunturi.json%20and%20explain%20why%20no%20announcement%20loader%2C%20calculator%20or%20other%20feature%20can%20be%20inferred%20from%20these%20files%20alone.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Arrays%2C%20nested%20objects%2C%20keyed%20lookup%20and%20numeric%20values%20are%20understood%20without%20inventing%20a%20data-consuming%20feature.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Retrieve%20one%20dictionary%20entry%20through%20a%20group%20member%27s%20name%20and%20modify%20one%20nested%20value.%0A
[roadmap-action-125]: https://github.com/infoid26/Website/issues/new?title=125.%20Read%20the%20supplied%20roles%20and%20user-table%20schema&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20125%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-125%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60utilizatori.sql%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20a%20disposable%20database%20and%20a%20copy%20of%20utilizatori.sql%3B%20do%20not%20connect%20a%20new%20account%20system%20to%20the%20class%20site.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B096.%20Add%20concept%20arrays%2C%20boolean%20metadata%20and%20addition%20timestamps%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-096%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20In%20a%20disposable%20study%20database%2C%20read%20the%20roles%20enum%20and%20utilizatori%20table%2C%20including%20unique%20username%2C%20required%20fields%2C%20defaults%2C%20timestamp%20and%20nullable%20metadata.%0A2.%20Identify%20each%20constraint%20and%20compare%20its%20role%20with%20the%20catalog%20schema%20already%20implemented.%20Use%20clearly%20disposable%20values%20if%20testing%20constraints.%0A3.%20Confirm%20there%20are%20no%20active%20registration%2Flogin%2Fmail-confirmation%2Fsession%20handlers%20in%20index.js.%20Do%20not%20build%20those%20flows%20from%20placeholder%20columns%20or%20menu%20links.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20supplied%20user%20schema%20is%20understood%20without%20pretending%20the%20archive%20contains%20working%20authentication.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Use%20disposable%20user%20rows%20to%20compare%20duplicate%20username%2C%20a%20missing%20required%20field%20and%20an%20omitted%20default%20role.%0A
[roadmap-action-126]: https://github.com/infoid26/Website/issues/new?title=126.%20Read%20the%20access-log%20table%20and%20its%20foreign-key%20relationship&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20126%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-126%0A%0A%2A%2AType%3A%2A%2A%20Practice%20in%20a%20separate%20local%20copy.%0A%0A%2A%2AStage%3A%2A%2A%20Remaining%20teacher%20examples%20%E2%80%94%20practice%20without%20new%20website%20features.%0A%0A%2A%2ATeacher%20files%20%E2%80%94%20references%20only%3A%2A%2A%20%60utilizatori.sql%60%3B%20%60index.js%60.%0A%0A%2A%2AOur%20files%20for%20this%20step%3A%2A%2A%20Use%20the%20same%20disposable%20database%20and%20supplied%20SQL%20file.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B125.%20Read%20the%20supplied%20roles%20and%20user-table%20schema%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-125%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20accesari%20and%20its%20nullable%20user_id%20REFERENCES%20utilizatori%28id%29.%0A2.%20In%20the%20same%20disposable%20database%2C%20compare%20an%20anonymous%20row%2C%20a%20row%20referencing%20an%20existing%20user%20and%20a%20row%20referencing%20a%20nonexistent%20user.%0A3.%20Explain%20the%20timestamp%20default%20and%20why%20a%20table%20definition%20alone%20does%20not%20implement%20live%20visitor%20tracking.%20Inspect%20unused%20MongoDB%2Fupload%20placeholders%20as%20preparatory%20code%2C%20not%20finished%20features.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Nullability%20and%20referential%20integrity%20are%20explained%20without%20adding%20tracking%2C%20MongoDB%20or%20uploads%20to%20our%20website.%0A-%20%5B%20%5D%20Explain%20the%20edited%20lines%20and%20complete%20the%20practice%20modification%20below%20on%20a%20personal%20copy%20of%20the%20teacher%20source.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Attempt%20an%20access%20row%20with%20a%20nonexistent%20user%20ID%20and%20explain%20the%20foreign-key%20failure.%0A
<!-- roadmap-action-links:end -->
