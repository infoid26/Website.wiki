# INFO ID 2026 — Complete learning issue roadmap

<!-- roadmap-create-links-help:start -->
## Open or create a task issue

Click a numbered task title in the contents or in its detailed section. If an issue already existed when this file was prepared, the title opens that issue. Otherwise it opens a GitHub form with the complete title and description already filled in; review it and click **Create**. Clicking a title does not publish an issue automatically.

[Track progress in Roadmap #34](https://github.com/infoid26/Website/issues/34). After creating a new issue, add its real issue reference to the corresponding checklist row in #34, and replace this task's action-link URL below with the created issue URL so the title opens the existing issue next time. Roadmap IDs (001–086) are not GitHub issue numbers. GitHub's Convert to issue command does not import the full wiki description.

Existing issue: task **002 → #28**. Task **006** opens a new prefilled form because its previous issue was deleted. Check for additional existing issues before submitting. The wiki task descriptions below are preserved.
<!-- roadmap-create-links-help:end -->



Verified against the supplied exemplu_cofetarie_19_oct archive and [Website main](https://github.com/infoid26/Website).

## Agreed content mapping

| Teacher content | Class website equivalent |
|---|---|
| Product / cake | A subject |
| Product name and description | Subject name and description |
| Ingredients | Concepts to learn |
| Price | Estimated study time in minutes |
| Calories | Number of pages to study |
| Weight | Number of chapters |
| Product category | Subject domain, such as mathematics/programming/web, using the team's actual list |
| Product type | Semester, using the team's actual list |
| Product boolean | Whether introductory material is available; complete with team-confirmed information |
| Product image and timestamp | Subject image and addition date |
| Virtual basket | Saved selection of subject IDs |
| Promotions / recipe content | Team-supplied study activities / selected study videos |


Teacher references below are paths relative to the root of your own local copy of exemplu_cofetarie_19_oct. A suffix such as :277 means line 277. Open those files locally to compare the examples.

## How to use the roadmap

1. Open the source path listed in each issue before changing our site. Dependencies refer to roadmap IDs.
2. Use HTML first, then CSS, small browser scripts, Node/EJS, SCSS, JSON/images, PostgreSQL and catalog scripts. Open only issues whose prerequisites are available; do not assign later database tasks to someone who has not practiced the earlier stages.
3. Preserve existing variable/function names. Moving content into the homepage, resurse or EJS is not a reason to rename reused code. New names should be agreed in the implementing issue.
4. Match the teacher's structure: FAQ questions belong on the homepage inside index-intrebari. Move reusable existing FAQ content there, remove the dedicated page and its search/category/sidebar features, and learn the teacher's details/summary, counters and open-state styles in that section.
5. Reuse existing completed work. Reuse base metadata, community links, .gitignore and node_modules exclusion. Reuse menu and FAQ content while reshaping their structure to match the teacher. Items below extend specific missing mechanisms. A CSS feature and its later SCSS conversion are separate learning steps of the same component, not two components.
6. A website task is done when its behavior works and the author can explain it. A study exercise is done in a practice copy and produces a short explanation, without adding a feature to the class site. Include the manual checks and the files touched in the PR.
7. Every student should perform the source exercise on a personal copy of the teacher's project. Assigning one issue to one student does not teach the other students that feature. During review, ask the author to explain a line and make a small related change.
8. The drills are practice suggestions based on the supplied source. They are not confirmed exam questions and do not establish the full examination syllabus.

## Existing GitHub work to reuse

| Existing work | Verified state / action |
|---|---|
| [#1 Base HTML](https://github.com/infoid26/Website/issues/1) | Open; base skeleton exists on main. Use the relevant new section tasks as scoped follow-up work rather than recreating the skeleton. |
| [#2 README](https://github.com/infoid26/Website/issues/2) | Open; use it for local-run and contributor documentation as the server evolves. |
| [#5 .gitignore](https://github.com/infoid26/Website/issues/5), [#6 node_modules](https://github.com/infoid26/Website/issues/6) | Open, but the file and node_modules exclusion already exist on main. Verify acceptance and resolve those existing issues instead of creating duplicates. |
| [#7 FAQ](https://github.com/infoid26/Website/issues/7), [#10 icon links](https://github.com/infoid26/Website/issues/10), [#11 metadata](https://github.com/infoid26/Website/issues/11), [#12 favicon](https://github.com/infoid26/Website/issues/12) | Closed; reuse the relevant content and mechanisms, but relocate the FAQ through issue 008. Issue 015 extends the favicon family rather than regenerating the same basic favicon. |
| [#16 CI](https://github.com/infoid26/Website/issues/16) | Open; this is existing team tooling, not a mechanism demonstrated in the supplied teacher project. It is not duplicated in this roadmap. |
| [#27 FAQ question 71](https://github.com/infoid26/Website/issues/27) | Open; apply this content correction to the question after moving it to the homepage. |
| [PR #8](https://github.com/infoid26/Website/pull/8), [PR #18](https://github.com/infoid26/Website/pull/18), [PR #21](https://github.com/infoid26/Website/pull/21), [PR #26](https://github.com/infoid26/Website/pull/26) | Open at inspection. Compare their changes before assigning overlapping work; unmerged proposals are not counted as main-branch implementations. |

## Stages and issue index

| Stage | Roadmap issues | Count |
|---|---|---|
| HTML | 001–015 | 15 |
| CSS | 016–037 | 22 |
| Browser JavaScript | 038–041 | 4 |
| Node and EJS | 042–049 | 8 |
| SCSS and Bootstrap | 050–055 | 6 |
| Errors | 056–058 | 3 |
| Gallery JSON and images | 059–061 | 3 |
| PostgreSQL and catalog | 062–072 | 11 |
| Catalog JavaScript | 073–081 | 9 |
| Study-only source files | 082–086 | 5 |

### HTML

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

### CSS

- [016. Separate shared, page-specific and responsive CSS][roadmap-action-016]
- [017. Introduce theme variables, root units and the box model][roadmap-action-017]
- [018. Load external fonts and icon styles][roadmap-action-018]
- [019. Layer a fixed background image and a gradient][roadmap-action-019]
- [020. Build the desktop homepage grid with named areas][roadmap-action-020]
- [021. Adapt the homepage grid at the medium breakpoint][roadmap-action-021]
- [022. Adapt the layout at the small breakpoint][roadmap-action-022]
- [023. Style sections with border images, rounded corners and shadows][roadmap-action-023]
- [024. Style announcement dates with attribute and sibling selectors][roadmap-action-024]
- [025. Reproduce the floated presentation and gradient masks][roadmap-action-025]
- [026. Build the decorative separator with multiple repeating images][roadmap-action-026]
- [027. Adapt the existing desktop menu to the teacher's sizing variables][roadmap-action-027]
- [028. Animate submenu opening with keyframes][roadmap-action-028]
- [029. Switch menu labels to icons at medium widths][roadmap-action-029]
- [030. Add the CSS-only hamburger menu for small screens][roadmap-action-030]
- [031. Add the fixed back-to-top control and CSS triangle][roadmap-action-031]
- [032. Style the named iframe tabs using flex and gradients][roadmap-action-032]
- [033. Style the static gallery with grid and CSS counters][roadmap-action-033]
- [034. Style the homepage FAQ with the teacher's counters and open-state indicator][roadmap-action-034]
- [035. Style the schedule and generate row codes with counters][roadmap-action-035]
- [036. Build the decorated video composition with positioning and transforms][roadmap-action-036]
- [037. Style video captions with cue selectors][roadmap-action-037]

### Browser JavaScript

- [038. Switch light and dark themes through a button event][roadmap-action-038]
- [039. Persist and restore the theme with localStorage][roadmap-action-039]
- [040. Implement the teacher's cookie helper functions][roadmap-action-040]
- [041. Add the school-project banner and remember acceptance][roadmap-action-041]

### Node and EJS

- [042. Create the Node package and understand dependency installation][roadmap-action-042]
- [043. Run an Express server and serve existing static resources][roadmap-action-043]
- [044. Use server paths, global configuration and startup folders][roadmap-action-044]
- [045. Render the homepage with EJS instead of serving its HTML file][roadmap-action-045]
- [046. Extract the shared head fragment][roadmap-action-046]
- [047. Extract shared navigation, header and footer fragments][roadmap-action-047]
- [048. Pass locals to a simple secondary page][roadmap-action-048]
- [049. Add homepage aliases and the generic EJS page route][roadmap-action-049]

### SCSS and Bootstrap

- [050. Compile a SCSS file to CSS through Node][roadmap-action-050]
- [051. Back up existing CSS before recompiling][roadmap-action-051]
- [052. Compile SCSS at startup and watch for file changes][roadmap-action-052]
- [053. Express the existing menu styles with SCSS nesting][roadmap-action-053]
- [054. Study SCSS placeholders and extend in the small example][roadmap-action-054]
- [055. Customize Bootstrap through Sass and serve its distribution][roadmap-action-055]

### Errors

- [056. Load the teacher's error definitions from JSON][roadmap-action-056]
- [057. Render reusable error pages with fallback and optional overrides][roadmap-action-057]
- [058. Handle invalid template requests and missing pages][roadmap-action-058]

### Gallery JSON and images

- [059. Load gallery metadata into server memory][roadmap-action-059]
- [060. Generate gallery thumbnails with Sharp][roadmap-action-060]
- [061. Render gallery pictures from JSON and filter them by month][roadmap-action-061]

### PostgreSQL and catalog

- [062. Create the PostgreSQL database and application role][roadmap-action-062]
- [063. Define subject domains and semesters as PostgreSQL enums][roadmap-action-063]
- [064. Create the subject table with all teacher data types and constraints][roadmap-action-064]
- [065. Populate representative subject data and inspect SQL results][roadmap-action-065]
- [066. Connect Node to PostgreSQL with pg.Client][roadmap-action-066]
- [067. Read enum values to populate catalog options][roadmap-action-067]
- [068. Render the subject catalog from database rows][roadmap-action-068]
- [069. Filter catalog routes by semester query parameters][roadmap-action-069]
- [070. Render a subject detail route using a path parameter][roadmap-action-070]
- [071. Style catalog cards and selection controls][roadmap-action-071]
- [072. Style the subject detail page and alternating rows][roadmap-action-072]

### Catalog JavaScript

- [073. Build the catalog filter controls without filtering logic yet][roadmap-action-073]
- [074. Display the range value when it changes][roadmap-action-074]
- [075. Filter subject names by normalized prefix][roadmap-action-075]
- [076. Read radio intervals and filter numeric page counts][roadmap-action-076]
- [077. Combine the minimum-minute and domain filters with the other conditions][roadmap-action-077]
- [078. Reset all filter controls and restore catalog visibility][roadmap-action-078]
- [079. Sort cards by study minutes and then by subject name][roadmap-action-079]
- [080. Show a temporary total through the Alt+C shortcut][roadmap-action-080]
- [081. Persist selected subject IDs and restore their checkboxes][roadmap-action-081]

### Study-only source files

- [082. Compare event registration and inspect DOM mutations in both catalog scripts][roadmap-action-082]
- [083. Study the unconnected calendar stylesheet with a small isolated fixture][roadmap-action-083]
- [084. Compare alternate layouts and the delayed heading animation][roadmap-action-084]
- [085. Study the unused ingredient JSON as grouped and indexed concept data][roadmap-action-085]
- [086. Study the supplied user and access-log database schema][roadmap-action-086]

## Copyable issue drafts

Each numbered section below is one issue. Copy its title and body into GitHub. The horizontal rule marks the end of that issue.

<a id="issue-001"></a>

### [001. Organize static assets under the teacher's resource folders][roadmap-action-001]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/fragmente/head.ejs`.

**Prerequisites:** Current main-branch website.

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move our existing CSS, JavaScript and images into resurse/css, resurse/js and resurse/imagini. Update their references in index.html and faq.html. Keep existing variable and function names.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both existing pages retain their appearance and behavior; all moved assets load. Do not copy node_modules, backup, encoded file-URL folders or generated outputs.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one relative asset path, inspect the failed request, then restore it.

---

<a id="issue-002"></a>

### [002. Make the main logo link to the homepage][roadmap-action-002]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `views/fragmente/header.ejs`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Wrap the existing main logo in a homepage anchor in the site header. This is the user's explicit addition; the teacher's header does not implement a clickable logo.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The logo links to the homepage; once secondary pages exist, clicking it there returns to the homepage. After EJS migration, the shared header owns this link.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain the difference between href, src and alt; change the destination and restore it.

---

<a id="issue-003"></a>

### [003. Build the welcome section using semantic headings][roadmap-action-003]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Replace the homepage construction placeholder with one welcome section, using hgroup, h2, a subtitle and introductory paragraphs. Retain the existing page h1.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The heading hierarchy follows the teacher's welcome example and the content describes our class without fabricated institutional claims.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the subtitle and explain the role of h1, h2, hgroup and p.

---

<a id="issue-004"></a>

### [004. Build the class activities section with articles and text semantics][roadmap-action-004]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's promotions articles into class study activities or opportunities supplied by the team. Use article, h3, ordered lists, b/strong, i with lang, abbr with title, and s/ins only where their meaning is justified.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each article has a heading; a genuine correction can demonstrate s/ins. No invented dates, discounts, scholarships or official facts are published.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain the semantic differences between b/strong and s/ins; modify one list and abbreviation.

---

<a id="issue-005"></a>

### [005. Add a subject overview with nested sections and lists][roadmap-action-005]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the homepage product overview into a short overview of subjects and concepts. Use nested sections, h3 and unordered lists. This is an overview, distinct from the later full database catalog, as in the teacher's homepage and products page.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The overview groups team-confirmed content and does not duplicate the complete catalog or the FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a concept to one subject list and explain nested headings.

---

<a id="issue-006"></a>

### [006. Represent the class schedule as an HTML table][roadmap-action-006]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's thead/tbody, th/td, br and rowspan structure to show a team-confirmed class schedule. Keep the existing PDF link. Choose merged cells that reflect the real schedule.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The table is readable before styling, row spans align correctly, and schedule entries are supplied or verified by the team.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a rowspan and repair the resulting row alignment.

---

<a id="issue-007"></a>

### [007. Add dated class announcements with time elements][roadmap-action-007]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the announcements section into class notices. Use time with machine-readable datetime, strong and adjacent span elements as in the example.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Dates and notice text come from the team; the markup supports the teacher's later date attribute selectors.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a datetime independently of visible text and explain why both must agree.

---

<a id="issue-008"></a>

### [008. Move the existing FAQ into the homepage, matching the teacher's structure][roadmap-action-008]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the teacher's index-intrebari section: details/summary questions are part of the homepage, not a separate page.
2. Move reusable question/answer content from our current faq.html into one homepage section with id index-intrebari and an h2. Retain native details/summary behavior and the agreed class content. Remove the dedicated FAQ destination, search panel, category controls, sidebar and faq.js inclusion from the target site; those features are not implemented in the teacher's FAQ. Preserve reusable names and do not rename functions as part of this task.
3. Update FAQ navigation to the homepage section anchor. Remove the obsolete standalone FAQ file from the target site once its content has been transferred; Git history preserves the previous implementation.

**Acceptance criteria**

- [ ] FAQ questions appear exactly once, on the homepage, and open/close using native details/summary. The FAQ navigation targets #index-intrebari from the homepage and the corresponding homepage anchor from other pages once they exist.
- [ ] No dedicated FAQ page, FAQ search script, category filter, sidebar or duplicated answers remain in the target structure. Subsequent EJS conversion keeps the FAQ in views/pagini/index.ejs.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one details/summary pair inside index-intrebari and change its answer; explain why no separate page or JavaScript handler is required.

---

<a id="issue-009"></a>

### [009. Add presentation figures and a static gallery][roadmap-action-009]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use figure, img and figcaption for presentation images and one static gallery. The teacher has three explicitly placed figures plus a fourth unassigned figure in the current version; study that distinction. Use supplied class-related images.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each meaningful image has suitable alt text and a caption. The presentation and gallery reuse images only when intentional; no second gallery page is created.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a caption and explain why the fourth figure does not have a named grid area.

---

<a id="issue-010"></a>

### [010. Use picture and source for responsive presentation images][roadmap-action-010]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [009](#issue-009).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create suitable versions of one supplied presentation image. Add picture with ordered source elements and the teacher's 700px and 1200px media conditions, followed by an img fallback.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Narrow, medium and wide viewports select the expected source; fallback alt text remains meaningful.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Swap source order, observe which rule wins, then restore it.

---

<a id="issue-011"></a>

### [011. Add the local video example with alternate formats][roadmap-action-011]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use a team-supplied presentation or study clip to reproduce video, multiple source formats, playsinline, autoplay, loop and muted. Keep the markup separate from the later video decoration styles.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Available formats load; the muted loop behaves as intended in a browser that permits autoplay. The media type matches the actual file format.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain why muted matters for autoplay and change loop behavior.

---

<a id="issue-012"></a>

### [012. Add bilingual timed video captions][roadmap-action-012]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `resurse/video/tracks/captions-ciocolata.vtt`; `resurse/video/tracks/captions-ciocolata-en.vtt`; `views/pagini/index.ejs`.

**Prerequisites:** [011](#issue-011).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Write Romanian and English WebVTT captions for the chosen clip and connect them through track, kind, srclang, label and default. Study the embedded caption data URLs in the teacher's EJS page as an alternate representation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both tracks have valid timings and can be enabled during a temporary controls-enabled browser check. Avoid copying the teacher's image/png MIME label for WebVTT data.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move one cue boundary and explain the relationship between track and a VTT file.

---

<a id="issue-013"></a>

### [013. Switch embedded study videos through a named iframe][roadmap-action-013]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/pagini/index.ejs`.

**Prerequisites:** [003](#issue-003).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the recipe links into team-selected study video links. Use one iframe with a name and multiple anchors whose target matches it; preserve the teacher's mechanism without JavaScript.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each link changes the same embedded player; no extra video page or player is added.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change an anchor target and explain why it no longer updates the iframe.

---

<a id="issue-014"></a>

### [014. Extend footer links with address and downloadable content][roadmap-action-014]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `index.html`; `views/fragmente/footer.ejs`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Retain our existing community links and copyright. Add a legitimate contact address/mailto or tel link where the team supplies one, and a same-origin download example using our existing schedule or an approved asset. Study the teacher's character entities.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The footer uses address appropriately; download has a meaningful filename; no fictitious email or phone is published. Correct tel syntax rather than copying the teacher's bare phone href.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the download filename; explain mailto, tel, download, &lt; and &copy;.

---

<a id="issue-015"></a>

### [015. Complete the favicon family and web manifest][roadmap-action-015]

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** `views/fragmente/head.ejs`; `resurse/imagini/favicon/site.webmanifest`; `exemplu-1.html`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Extend the already completed favicon issue #12 with the teacher's PNG/SVG/ICO links, apple-touch-icon and manifest where generated formats are available. Set our site's name and matching icon paths.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Existing favicon work is reused; every declared format exists and manifest paths resolve. A manifest does not imply an offline application.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one manifest icon path and locate the resulting failed request.

---

<a id="issue-016"></a>

### [016. Separate shared, page-specific and responsive CSS][roadmap-action-016]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`; `views/fragmente/head.ejs`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Separate navigation, schedule, homepage FAQ, gallery and video styles following the teacher's stylesheet responsibilities. Preserve existing names where they are reused. Use CSS imports and linked responsive files as in the teacher's project; record load order before moving rules.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage, including its FAQ section, renders correctly. No stylesheet is renamed solely to match the teacher; the folder roles and CSS cascade are understood.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Disable one import and identify the affected component; explain why later rules can override earlier ones.

---

<a id="issue-017"></a>

### [017. Introduce theme variables, root units and the box model][roadmap-action-017]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [016](#issue-016).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Replace repeated theme values with CSS custom properties, without gratuitously renaming existing properties. Use root font-size, rem/em, padding, margins, borders, min-width and box-sizing as illustrated by the teacher.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing one variable updates its intended components. The base text color is valid; do not copy the self-referencing --cl-text value from the source.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain inheritance and rem versus em; calculate the rendered size of one element.

---

<a id="issue-018"></a>

### [018. Load external fonts and icon styles][roadmap-action-018]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `views/fragmente/head.ejs`; `resurse/css/general.css`.

**Prerequisites:** [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's preconnect/font stylesheet and Font Awesome stylesheet mechanisms for a team-selected font and the existing navigation. Match the CSS font-family to a family actually loaded.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The font and a navigation icon appear; existing image links remain functional. No new icon library or unrelated interface is introduced.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Temporarily remove the font link and explain the fallback font.

---

<a id="issue-019"></a>

### [019. Layer a fixed background image and a gradient][roadmap-action-019]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's multiple background-image layers, repeat, size, fixed attachment and translucent main background to approved class visuals.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The gradient and image are both visible and content remains readable; their layer order is explained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Reverse the background layers and change one gradient stop.

---

<a id="issue-020"></a>

### [020. Build the desktop homepage grid with named areas][roadmap-action-020]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`; `index.html`.

**Prerequisites:** [008](#issue-008), [004](#issue-004), [005](#issue-005), [006](#issue-006), [007](#issue-007), [009](#issue-009), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use three columns, grid-template-areas, grid-area and gaps for our homepage sections. Place the actual FAQ section in the index-intrebari named area, as in the teacher's homepage; do not substitute a link to a separate page. Account for the fourth figure's automatic placement.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Every included section has a deliberate position; no duplicated FAQ content is added. The author can map each child to the grid.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move announcements by editing only the grid area map.

---

<a id="issue-021"></a>

### [021. Adapt the homepage grid at the medium breakpoint][roadmap-action-021]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general1000.css`; `views/fragmente/head.ejs`.

**Prerequisites:** [020](#issue-020).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the teacher's 1000px responsive stylesheet mechanism: two columns, rearranged areas, reduced root font size and outer padding; include the circular presentation-image treatment.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] At medium width the sections rearrange without changes to their HTML; the circular image styles apply only where intended.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move the schedule row and explain why media-specific CSS wins.

---

<a id="issue-022"></a>

### [022. Adapt the layout at the small breakpoint][roadmap-action-022]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general700.css`; `resurse/css/galerie-statica-500.css`.

**Prerequisites:** [021](#issue-021).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's 700px block flow and 500px gallery rules, reduced root font size, and hiding of the decorated local video/iframe area at the illustrated breakpoints. Do not invent a separate mobile site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Check widths above and below 1000px, 700px and 500px, including the teacher's minimum width. The homepage FAQ participates in the same responsive page flow as the teacher's FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one breakpoint and predict which styles now apply.

---

<a id="issue-023"></a>

### [023. Style sections with border images, rounded corners and shadows][roadmap-action-023]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [020](#issue-020).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply the teacher's border-image example to a suitable class section and border/radius/shadow treatment to nested overview sections. Use an approved decorative asset.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The image border, ordinary border and nested card styles can each be identified; the decoration does not create new content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace a border-image with a normal border and explain the difference.

---

<a id="issue-024"></a>

### [024. Style announcement dates with attribute and sibling selectors][roadmap-action-024]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [007](#issue-007), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply datetime attribute substring selectors and adjacent-sibling selectors to selected announcement months. Use descendant and direct-child selectors where illustrated.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Only matching dates and their intended adjacent spans receive the styles. No JavaScript date filter is added.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a datetime month and explain why the neighboring span changes color.

---

<a id="issue-025"></a>

### [025. Reproduce the floated presentation and gradient masks][roadmap-action-025]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [010](#issue-010), [019](#issue-019).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use float, width, nested masks, mask-repeat and mask-size for the presentation image and adjacent introduction text, following the teacher's two mask directions.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The image fades at the intended edges and surrounding text flows correctly; explain the nested wrappers.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Remove one mask, then change the float direction and restore it.

---

<a id="issue-026"></a>

### [026. Build the decorative separator with multiple repeating images][roadmap-action-026]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [025](#issue-025).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt hr.prajituri with two approved images, independent background sizes, repeat-x/space and clear:both.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The separator is decorative, repeats as intended and clears the preceding floated content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one background repeat mode and explain clear:both.

---

<a id="issue-027"></a>

### [027. Adapt the existing desktop menu to the teacher's sizing variables][roadmap-action-027]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/nav.css`; `views/fragmente/header.ejs`.

**Prerequisites:** [016](#issue-016), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reshape our existing navigation to follow the teacher's arrangement: navigation before the header, a homepage submenu with section anchors including FAQ, a secondary-page menu, and a catalog menu. Use the teacher's width/height variables, line-height, list reset and flex arrangement. Community URLs remain footer content; no separate FAQ menu destination remains.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Menu groups follow the teacher's page/section organization, the homepage FAQ link targets its section, and shared variables control sizing.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the button height and explain why line-height also matters.

---

<a id="issue-028"></a>

### [028. Animate submenu opening with keyframes][roadmap-action-028]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/nav.css`.

**Prerequisites:** [027](#issue-027).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add scaleY, transform-origin, opacity, animation duration and transitions from the teacher's submenu example to our existing submenus.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Opening a submenu animates from its top edge and layers correctly above page content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change transform-origin and duration, then distinguish animation from transition.

---

<a id="issue-029"></a>

### [029. Switch menu labels to icons at medium widths][roadmap-action-029]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/nav1000.css`; `views/fragmente/header.ejs`.

**Prerequisites:** [018](#issue-018), [027](#issue-027).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use separate text/icon representations and the teacher's 1000px stylesheet rules; reuse existing labels and destinations.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] At medium widths the intended icons replace text while their destination and accessible meaning remain clear.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain display:none and change the medium menu width variable.

---

<a id="issue-030"></a>

### [030. Add the CSS-only hamburger menu for small screens][roadmap-action-030]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/nav700.css`; `views/fragmente/header.ejs`.

**Prerequisites:** [028](#issue-028), [029](#issue-029).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use label/for, a hidden checkbox, the adjacent sibling :checked selector, absolute positioning and the teacher's scale opening animation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The hamburger opens and closes the existing menu at small widths without JavaScript. Submenus still lead to real targets.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain how label toggles the checkbox and why DOM order matters for the + selector.

---

<a id="issue-031"></a>

### [031. Add the fixed back-to-top control and CSS triangle][roadmap-action-031]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`; `views/fragmente/footer.ejs`.

**Prerequisites:** [014](#issue-014), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's top anchor, fixed placement, absolute child triangle, border geometry, pseudo-element decoration, opacity and hover effect.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The control returns to the top and stays visible while scrolling. Decorative content is implemented in CSS rather than an extra page.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the triangle borders and explain fixed versus absolute positioning.

---

<a id="issue-032"></a>

### [032. Style the named iframe tabs using flex and gradients][roadmap-action-032]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/general.css`.

**Prerequisites:** [013](#issue-013), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use flex-direction, block links, rounded top corners, gradient backgrounds and hover transitions for the existing named-iframe links.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The tabs still switch the same iframe and exhibit the teacher's visual mechanisms; small-screen behavior follows the responsive issue.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change flex-direction and explain the visual order without changing HTML.

---

<a id="issue-033"></a>

### [033. Style the static gallery with grid and CSS counters][roadmap-action-033]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/galerie-statica.css`; `resurse/css/galerie-statica-500.css`.

**Prerequisites:** [009](#issue-009), [022](#issue-022).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use three columns, separate gaps, counter-reset, counter-increment and upper-alpha generated caption prefixes. Study the unusual initial counter value 3 and increment 2 in the source.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Captions follow the chosen documented numbering; the gallery becomes block flow at 500px. Duplicate source media rules are understood without duplicate tasks.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Predict the first two caption prefixes; change the counter style.

---

<a id="issue-034"></a>

### [034. Style the homepage FAQ with the teacher's counters and open-state indicator][roadmap-action-034]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/faq.css`.

**Prerequisites:** [008](#issue-008), [016](#issue-016), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Style the migrated homepage details/summary section with generated numbering, the teacher's rotated image marker, details[open], custom summary marker and answer border. Scope the rules to the homepage FAQ section.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] FAQ questions exist only on the homepage. Opening a question changes its indicator and generated numbering is not duplicated by hardcoded numbers. No FAQ search, category filtering or dedicated-page layout remains.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change counter placement and explain why hidden questions may affect numbering.

---

<a id="issue-035"></a>

### [035. Style the schedule and generate row codes with counters][roadmap-action-035]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/orar.css`.

**Prerequisites:** [006](#issue-006), [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply border-collapse, cell borders, padding, counter reset/increment, first-child and nth-child selectors and generated row-code prefixes. Choose actual schedule grouping rather than inventing a weekday/weekend split.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The code column is generated in CSS; merged cells remain aligned. The author explains the teacher's reset at row six and changed prefix.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the reset position and predict the resulting row codes.

---

<a id="issue-036"></a>

### [036. Build the decorated video composition with positioning and transforms][roadmap-action-036]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/video.css`.

**Prerequisites:** [011](#issue-011), [022](#issue-022).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reproduce the relative container, transformed decorative image, absolute centering wrapper, flex centering, clipping, rounded video and pseudo-element shadow. Use an approved class visual in place of the plate.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The same video is decorated without an extra player; its responsive hiding behavior remains consistent.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change rotateX and explain the stacking and positioning of each wrapper.

---

<a id="issue-037"></a>

### [037. Style video captions with cue selectors][roadmap-action-037]

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** `resurse/css/video.css`.

**Prerequisites:** [012](#issue-012), [036](#issue-036).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use ::cue to style caption background, color and font size, including the teacher's 1000px media variation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] When captions are enabled, both language tracks use the intended cue style.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change only caption text color and explain why an ordinary p selector cannot style the cues.

---

<a id="issue-038"></a>

### [038. Switch light and dark themes through a button event][roadmap-action-038]

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** `resurse/js/schimba_tema.js`; `resurse/css/general.css`; `views/fragmente/header.ejs`.

**Prerequisites:** [017](#issue-017).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add one theme button and a DOMContentLoaded handler. Use getElementById and classList.toggle on body.dark, starting with event handling and conditions before persistence.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The button toggles both color and background variables. One listener owns the button; it coexists with the teacher's other page scripts.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain browser versus server JavaScript; change one dark-theme variable.

---

<a id="issue-039"></a>

### [039. Persist and restore the theme with localStorage][roadmap-action-039]

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** `resurse/js/tema.js`; `resurse/js/schimba_tema.js`; `resurse/lectiile_urmatoare/js/tema.js`.

**Prerequisites:** [038](#issue-038).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Save the dark preference using setItem/removeItem and restore it when the body exists. Compare the teacher's active split scripts with the alternate combined script, using only one implementation in our site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Theme choice survives reload and navigation. Stored strings and CSS body classes are distinguished; no duplicate click handlers are installed.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Delete the stored preference in browser tools and predict the next load.

---

<a id="issue-040"></a>

### [040. Implement the teacher's cookie helper functions][roadmap-action-040]

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** `resurse/js/cookies.js`.

**Prerequisites:** [038](#issue-038).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study and implement setCookie, getCookie and deleteCookie, using Date, UTC expiry, template literals, split, trim, startsWith and return. Keep the teacher's function names when using them.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A cookie can be created, read and expired on the same HTTP origin. Explain cookies versus localStorage and test the effective cookie path.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Create a short-lived practice cookie, retrieve it, expire it and explain each result.

---

<a id="issue-041"></a>

### [041. Add the school-project banner and remember acceptance][roadmap-action-041]

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** `resurse/js/cookies.js`; `views/fragmente/footer.ejs`.

**Prerequisites:** [040](#issue-040), [014](#issue-014).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the teacher's project banner and acceptance button to the footer. Read acceptat_banner on load and hide the banner when accepted; preserve the example's 60000ms expiry.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The banner hides after acceptance, stays hidden on reload while the cookie remains valid, and reappears after expiry. Verify behavior across homepage and secondary-page paths.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the expiry to a short interval and explain the resulting behavior.

---

<a id="issue-042"></a>

### [042. Create the Node package and understand dependency installation][roadmap-action-042]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `package.json`; `package-lock.json`.

**Prerequisites:** [001](#issue-001).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create our package.json for the server stage and initially install Express and EJS. Inspect the teacher's remaining dependencies, installing them in their own later tasks. Keep node_modules excluded by the existing .gitignore.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] package.json and the lockfile are versioned; node_modules is not. The author can explain require, dependency versions and why the teacher's test script is a placeholder.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain what npm install restores from a clean checkout and why node_modules is not a source file.

---

<a id="issue-043"></a>

### [043. Run an Express server and serve existing static resources][roadmap-action-043]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `index.js`.

**Prerequisites:** [042](#issue-042).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create the server entry point using require, express, path, express.static and listen. Serve the current homepage for this intermediate step and resources at /resurse. Use localhost:8080 as in the example. Add the teacher's explicit /favicon.ico route using res.sendFile.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage can be opened over HTTP and their assets load through the server. Explain that shared development uses Git branches/PRs rather than simultaneous edits to one checkout.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the port and one resource route; explain which URLs change.

---

<a id="issue-044"></a>

### [044. Use server paths, global configuration and startup folders][roadmap-action-044]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `index.js`.

**Prerequisites:** [043](#issue-043).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study __dirname, __filename, process.cwd, path.join and the teacher's obGlobal object. Reproduce only directories needed by active behavior; inspect temp/temp1/poze_uploadate as preparatory folders, not upload features.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Required directories are created only when missing and paths remain valid when the working directory changes. MongoDB placeholders stay identified as unused.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Run a path demonstration from another working directory and explain __dirname versus cwd.

---

<a id="issue-045"></a>

### [045. Render the homepage with EJS instead of serving its HTML file][roadmap-action-045]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `index.js`; `views/pagini/index.ejs`.

**Prerequisites:** [043](#issue-043).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Set view engine to ejs, move our homepage markup into views/pagini, and introduce res.render. Explain server-rendered HTML and why EJS files are not directly opened in the browser.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The HTTP homepage preserves existing content and assets; the EJS source is processed on the server.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change text in the EJS template and explain where it becomes HTML.

---

<a id="issue-046"></a>

### [046. Extract the shared head fragment][roadmap-action-046]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `views/fragmente/head.ejs`; `views/pagini/index.ejs`.

**Prerequisites:** [045](#issue-045), [015](#issue-015), [016](#issue-016).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move shared charset, viewport, favicon, CSS, font and script references into views/fragmente/head.ejs. Keep page-specific title, description and script/style needs at the appropriate page level.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage includes the head fragment and keeps one correct set of required references. Asset paths are root-relative under Express.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one shared stylesheet reference and explain the include path.

---

<a id="issue-047"></a>

### [047. Extract shared navigation, header and footer fragments][roadmap-action-047]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `views/fragmente/header.ejs`; `views/fragmente/footer.ejs`.

**Prerequisites:** [046](#issue-046), [002](#issue-002), [041](#issue-041).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move the navigation followed by the header into one header fragment and the footer into one footer fragment, following the teacher's order and include mechanism. Retain current element IDs, variables and functions.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] One fragment owns the logo, menu, theme button and footer banner. A shared change no longer requires separate copies in pages.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain why <%- include(...) %> inserts markup; change one footer phrase.

---

<a id="issue-048"></a>

### [048. Pass locals to a simple secondary page][roadmap-action-048]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `views/pagini/despre.ejs`; `index.js`.

**Prerequisites:** [047](#issue-047).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's minimal despre page to learn res.render locals and include reuse. Supply a small confirmed class description or welcome value. Study <% code %>, escaped <%= value %> and raw <%- markup %>.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The supplied value appears in the page; changing the server value changes the render. Do not invent history/motivation/gallery sections just because incomplete menu anchors mention them.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Pass a string containing <b> and compare escaped and raw output without publishing untrusted HTML.

---

<a id="issue-049"></a>

### [049. Add homepage aliases and the generic EJS page route][roadmap-action-049]

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** `index.js`.

**Prerequisites:** [008](#issue-008), [048](#issue-048).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reproduce /, /index and /home aliases and the Express 5 named wildcard route after specific routes. Use the teacher's res.render callback and res.send behavior for generic page lookup.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All homepage aliases render the same page; the secondary page resolves, and FAQ remains an anchor within the homepage. The root is handled explicitly because /*pagina does not include it.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move the wildcard before a specific route in a practice copy and explain the effect.

---

<a id="issue-050"></a>

### [050. Compile a SCSS file to CSS through Node][roadmap-action-050]

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `index.js`; `resurse/scss/exemplu.scss`.

**Prerequisites:** [044](#issue-044).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install Sass and implement compileazaScss with optional output path, basename/extname handling, isAbsolute/path.join, sass.compile and writeFileSync. Begin with the teacher's small example.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A deliberate SCSS input generates its CSS output in resurse/css; relative and absolute paths are understood. The source map option is explained separately from writing a map file.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the output path argument and predict the output filename.

---

<a id="issue-051"></a>

### [051. Back up existing CSS before recompiling][roadmap-action-051]

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `index.js`; `backup/resurse/css/exemplu.css`.

**Prerequisites:** [050](#issue-050).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Extend the compilation function with existsSync, recursive mkdirSync and copyFileSync before replacing an existing CSS file.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The previous output is saved under backup/resurse/css. Explain that the teacher overwrites one backup file rather than keeping timestamped history.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Compile twice and compare current CSS with the single backup.

---

<a id="issue-052"></a>

### [052. Compile SCSS at startup and watch for file changes][roadmap-action-052]

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `index.js`.

**Prerequisites:** [051](#issue-051).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use readdirSync and extname to compile source SCSS files at startup, then fs.watch change/rename events and an existence check to recompile changed files.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A source edit produces updated CSS; deletion does not attempt to compile a missing file. Explain why a browser may still need a reload.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Rename a practice SCSS file and observe the watcher events.

---

<a id="issue-053"></a>

### [053. Express the existing menu styles with SCSS nesting][roadmap-action-053]

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `resurse/scss/nav1.scss`; `resurse/css/nav1.css`; `resurse/css/nav.css`; `resurse/lectiile_urmatoare/scss/nav.scss`.

**Prerequisites:** [028](#issue-028), [052](#issue-052).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Translate our existing menu rules into nested SCSS with & hover selectors, preserving selectors. Inspect the teacher's nav1.scss versus linked nav.css mismatch and deliberately choose the output the page loads.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Compiled CSS preserves the menu behavior; the page references the generated file that actually changes. Do not maintain two competing editable menu implementations.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Expand one nested selector by hand and check the compiled result.

---

<a id="issue-054"></a>

### [054. Study SCSS placeholders and extend in the small example][roadmap-action-054]

**Type:** Study exercise. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `resurse/scss/exemplu.scss`; `resurse/css/exemplu.css`; `resurse/scss/output.css`.

**Prerequisites:** [050](#issue-050).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's %grup-util and @extend example in an isolated practice copy. Explain reusable declarations and the generated #box rules; no arbitrary extra box is added to the class homepage.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The exercise compiles and the author can match source declarations to generated selectors. Generated duplicates and map references are recorded as outputs, not separate features.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one declaration to the placeholder and predict which rules receive it.

---

<a id="issue-055"></a>

### [055. Customize Bootstrap through Sass and serve its distribution][roadmap-action-055]

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** `resurse/scss/customizare_bootstrap.scss`; `views/fragmente/head.ejs`; `views/pagini/index.ejs`; `index.js`.

**Prerequisites:** [052](#issue-052), [046](#issue-046).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install the teacher's Bootstrap dependency, expose its dist directory at /dist, compile @use with primary/secondary color overrides and load the customized CSS. Use the same single button example and script inclusion.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing the SCSS primary color affects the btn-primary example. Explain that loading Bootstrap JavaScript does not implement modals, carousels or dropdowns by itself.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one Bootstrap color, recompile and find its effect.

---

<a id="issue-056"></a>

### [056. Load the teacher's error definitions from JSON][roadmap-action-056]

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** `resurse/json/erori.json`; `index.js`.

**Prerequisites:** [044](#issue-044).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create error definitions with cale_baza, eroare_default and info_erori. Implement initErori using readFileSync, UTF-8 conversion, JSON.parse and image path composition.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The definitions distinguish HTTP errors 400/403/404 from application IDs 1/2/3 and a default fallback; referenced images exist.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a temporary error definition and explain why an identifier is not always an HTTP status.

---

<a id="issue-057"></a>

### [057. Render reusable error pages with fallback and optional overrides][roadmap-action-057]

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** `index.js`; `views/pagini/eroare.ejs`; `resurse/css/eroare.css`.

**Prerequisites:** [056](#issue-056), [047](#issue-047).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Implement afisareEroare using find, optional title/text/image arguments, default fallback, the status flag and res.render. Build the teacher's two-column image/text styling and shared fragments.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Known and unknown identifiers render; supplied overrides replace defaults. Fix the malformed stylesheet link in the teacher's error template when adapting it.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Request an undefined identifier in a practice handler and predict the fallback.

---

<a id="issue-058"></a>

### [058. Handle invalid template requests and missing pages][roadmap-action-058]

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** `index.js`.

**Prerequisites:** [049](#issue-049), [057](#issue-057).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Connect the error renderer to the named wildcard: reject direct .ejs URLs with 400, resource-folder URLs with 403 and missing views with 404. Study callback errors separately from synchronous try/catch.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The teacher's defined requests display the intended error pages and statuses. Explain that the resource check is specific to these routes, not a general access-control system.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Trigger all three cases and distinguish a render callback error from a thrown exception.

---

<a id="issue-059"></a>

### [059. Load gallery metadata into server memory][roadmap-action-059]

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** `resurse/json/galerie.json`; `index.js`.

**Prerequisites:** [044](#issue-044), [009](#issue-009).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install Sharp for the next task and implement the JSON-loading part of initImagini. Use cale_galerie and an array of filename/description/month-list objects.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Metadata comes from one JSON file instead of repeated template values. Entries without luni remain distinguishable from entries with an array.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Remove a month list in a practice JSON file and explain optional data.

---

<a id="issue-060"></a>

### [060. Generate gallery thumbnails with Sharp][roadmap-action-060]

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** `index.js`.

**Prerequisites:** [059](#issue-059).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create the mediu directory when needed, split source filenames, resize to width 300 and write WebP thumbnails. Add browser-facing original and thumbnail paths to metadata.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A thumbnail exists at the expected dimensions and format. Handle completion before relying on it; repeated server starts must not treat stale outputs as completed work.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the resize width and explain server file paths versus browser URLs.

---

<a id="issue-061"></a>

### [061. Render gallery pictures from JSON and filter them by month][roadmap-action-061]

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** `views/pagini/index.ejs`; `index.js`.

**Prerequisites:** [060](#issue-060), [033](#issue-033).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Pass imagini through the homepage route; replace only the static gallery's repeated figures with an EJS loop and picture sources. Use Date.getMonth, includes and optional chaining for month availability.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The current-month entries render with a 1000px thumbnail source. Correct the teacher's ten-month lookup to support all twelve months; entries without luni follow the documented example behavior.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Test October, November and December in a practice copy; add one month to an image.

---

<a id="issue-062"></a>

### [062. Create the PostgreSQL database and application role][roadmap-action-062]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `readme-bd.txt`; `index.js`.

**Prerequisites:** [042](#issue-042).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install or access PostgreSQL, create a dedicated UTF-8 study database and application role using pgAdmin as demonstrated by the teacher. Understand server, database, role and connection parameters; grant the needed table/sequence privileges.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The team can connect with its own database/user values; the teacher's sample credentials are not reused. Explain that PostgreSQL is a separate process from Node, even on one machine.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the database name in a practice connection and identify the resulting failure.

---

<a id="issue-063"></a>

### [063. Define subject domains and semesters as PostgreSQL enums][roadmap-action-063]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `prajituri.sql`.

**Prerequisites:** [062](#issue-062).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt categ_prajitura into subject domains and tipuri_produse into semesters, according to the agreed mapping. Use team-supplied curriculum values rather than claiming a complete official list.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The enum types exist and reject an unsupported value. Category/domain and type/semester are distinct concepts.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one practice enum value and explain where dropdown and server filtering consume it.

---

<a id="issue-064"></a>

### [064. Create the subject table with all teacher data types and constraints][roadmap-action-064]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `prajituri.sql`.

**Prerequisites:** [063](#issue-063).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the product schema into a subject schema: ID/name/description, NUMERIC study minutes, integer pages and chapters, semester/domain enums, concept-array, boolean introductory-material flag, image and addition timestamp. Preserve primary key, UNIQUE, NOT NULL, CHECK and DEFAULT roles.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All teacher column-type and constraint concepts are represented; numeric counts are nonnegative. Names for new fields are documented without renaming existing website functions.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Attempt one duplicate name, negative count and omitted defaulted value; explain each result.

---

<a id="issue-065"></a>

### [065. Populate representative subject data and inspect SQL results][roadmap-action-065]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `prajituri.sql`.

**Prerequisites:** [064](#issue-064).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Insert team-provided or clearly labeled practice data. Include concepts as PostgreSQL arrays, true/false, decimal minutes, defaults and image filenames. Use samples with equal primary numeric values, different names and values on filter boundaries.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Data covers the later sorting/filtering cases without being presented as verified curriculum or study advice. UTF-8 Romanian text and filenames survive import.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one practice row and explain array, boolean, NULL and default values.

---

<a id="issue-066"></a>

### [066. Connect Node to PostgreSQL with pg.Client][roadmap-action-066]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `index.js`.

**Prerequisites:** [065](#issue-065), [043](#issue-043).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install pg, configure pg.Client with our database parameters and connect. Run a small query to inspect the callback, errors and rows before building routes.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The Node process reads the study database; a connection failure is identified separately from a rendering failure. Explain the pg.Client role used by the teacher.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a connection parameter in a practice copy and read the resulting error.

---

<a id="issue-067"></a>

### [067. Read enum values to populate catalog options][roadmap-action-067]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `index.js`; `views/pagini/produse.ejs`.

**Prerequisites:** [066](#issue-066), [063](#issue-063).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study enum_range, unnest and the query result field. Read the subject-domain enum and pass its rows to the catalog page as dropdown options.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The dropdown options come from PostgreSQL rather than a second manually maintained list. The callback result shape is understood.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a domain in the practice database and inspect the corresponding option.

---

<a id="issue-068"></a>

### [068. Render the subject catalog from database rows][roadmap-action-068]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `index.js`; `views/pagini/produse.ejs`.

**Prerequisites:** [067](#issue-067), [047](#issue-047).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the /produse mechanism into our subject catalog route and page. Query the subjects, iterate through rows in EJS, and show name, study minutes, pages, chapters, domain, image and stable ID-based links. Handle errors from both the enum query and the catalog query using the existing error renderer.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing a database row changes the rendered catalog; the homepage overview remains a separate short overview as in the teacher's site. Literal values use escaped output where appropriate.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Trace one field from SQL to rez.rows to an EJS span.

---

<a id="issue-069"></a>

### [069. Filter catalog routes by semester query parameters][roadmap-action-069]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `index.js`; `views/fragmente/header.ejs`.

**Prerequisites:** [068](#issue-068).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt req.query.tip into a semester query parameter and add corresponding catalog submenu destinations. Keep full-catalog and semester-specific routes using the same page. Learn a parameterized WHERE query for the supplied value.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The full catalog and semester-filtered catalog return the expected rows; the browser's later filters operate on those returned rows. Do not concatenate request text into SQL.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Compare a URL query parameter with a browser-only dropdown filter.

---

<a id="issue-070"></a>

### [070. Render a subject detail route using a path parameter][roadmap-action-070]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `index.js`; `views/pagini/produs.ejs`.

**Prerequisites:** [068](#issue-068), [057](#issue-057).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt /produs/:id into the subject detail route. Read req.params, query one row using a parameter value, inspect rowCount and render all detail fields, including concept array, boolean and timestamp. Validate the requested ID before querying and reuse the database error case for failed queries.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both name and image links open the correct subject. An absent ID returns the existing 404 error page; query errors use the existing database error definition.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the requested ID and explain req.params versus req.query.

---

<a id="issue-071"></a>

### [071. Style catalog cards and selection controls][roadmap-action-071]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `resurse/css/produse.css`.

**Prerequisites:** [068](#issue-068).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's two-column product grid, rounded/clipped cards, heading color, image border, flex information row and positioned selection label to the subject cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each teacher styling mechanism appears on the corresponding existing catalog element; page-specific CSS does not unintentionally restyle the homepage.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the info row's flex sizing and the selection label's absolute offset.

---

<a id="issue-072"></a>

### [072. Style the subject detail page and alternating rows][roadmap-action-072]

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** `resurse/css/produs.css`.

**Prerequisites:** [070](#issue-070).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the centered limited-width detail article, name/value font weights, nth-of-type odd/even backgrounds, image sizing and the 700px width rule.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All subject fields are readable and the alternating row mechanism matches the teacher's detail example.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one paragraph in a practice copy and predict how the alternating colors shift.

---

<a id="issue-073"></a>

### [073. Build the catalog filter controls without filtering logic yet][roadmap-action-073]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `views/pagini/produse.ejs`.

**Prerequisites:** [068](#issue-068).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add labeled name input, grouped radio inputs for page-count intervals plus All, a minimum-study-minutes range with displayed value, domain select, filter/reset buttons and ascending/descending sort buttons. Use the teacher's structure.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Controls render with documented IDs and correct radio grouping; they do not pretend to work before later tasks. Bounds use confirmed data or marked practice fixtures.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain input.value, checked, shared name, min/max and the All options.

---

<a id="issue-074"></a>

### [074. Display the range value when it changes][roadmap-action-074]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`; `views/pagini/produse.ejs`.

**Prerequisites:** [073](#issue-073).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the catalog page script and a change handler that updates the adjacent range-value span. Learn function callbacks, this and template literals on this small feature.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing the range shows its value; the script loads only where its required controls exist.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace the displayed label formatting and explain this.value.

---

<a id="issue-075"></a>

### [075. Filter subject names by normalized prefix][roadmap-action-075]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`.

**Prerequisites:** [074](#issue-074).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Read the name input using value, trim and toLowerCase; loop through the card collection and compare normalized names with startsWith. Show/hide the cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Empty input shows all current catalog rows; mixed case and leading/trailing spaces behave as in the teacher's prefix filter. This catalog filter does not add a search feature to the homepage FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace startsWith with includes in a practice copy and explain the difference.

---

<a id="issue-076"></a>

### [076. Read radio intervals and filter numeric page counts][roadmap-action-076]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`.

**Prerequisites:** [075](#issue-075).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use getElementsByName, checked, split, destructuring or equivalent array access, parseInt and a loop with break to read the selected interval. Apply lower-inclusive, upper-exclusive page ranges and the All option.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Boundary values are handled explicitly and match the teacher's interval mechanism. Each condition's result can be explained before combining filters.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Test values exactly at both boundaries and change one range.

---

<a id="issue-077"></a>

### [077. Combine the minimum-minute and domain filters with the other conditions][roadmap-action-077]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Prerequisites:** [076](#issue-076).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Parse study minutes with parseFloat, compare against the range minimum, read the selected domain, and combine name/page/minute/domain predicates using logical AND. Study the active >= comparison versus the alternate strict > comparison.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Only subjects matching every chosen condition appear. The chosen boundary behavior is documented and follows the active teacher version; decimals are retained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Use a value equal to the threshold and explain why >= differs from >.

---

<a id="issue-078"></a>

### [078. Reset all filter controls and restore catalog visibility][roadmap-action-078]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Prerequisites:** [077](#issue-077).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Implement the reset button. Compare the active script's partial reset with the alternate script's complete reset of text, range, range label, domain and radios; restore all current catalog cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Reset restores the complete documented initial state without discarding saved subject selections. The difference between both teacher versions is explained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Leave a domain selected in a practice reset and demonstrate the inconsistent next filter.

---

<a id="issue-079"></a>

### [079. Sort cards by study minutes and then by subject name][roadmap-action-079]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Prerequisites:** [077](#issue-077).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Convert the card collection using Array.from, sort with a comparator, use the primary numeric difference and localeCompare for ties, multiply by direction, and reorder existing nodes with appendChild.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Ascending and descending order are correct including equal-minute names and decimal values. Hidden cards retain their filtering state; no duplicated nodes are created.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Reverse the direction and explain why the alternate version's parseInt can lose decimal precision.

---

<a id="issue-080"></a>

### [080. Show a temporary total through the Alt+C shortcut][roadmap-action-080]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`.

**Prerequisites:** [079](#issue-079).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Read keyboard event key/altKey, sum study minutes of visible cards, create one result paragraph, insert it and remove it after 2000ms. Compare inline display checks with the alternate getComputedStyle approach.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The total represents visible subjects; repeated shortcut presses do not add duplicate result nodes. Browser/OS interception of shortcuts is distinguished from script behavior.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Filter the cards, calculate the expected total, and change the timeout.

---

<a id="issue-081"></a>

### [081. Persist selected subject IDs and restore their checkboxes][roadmap-action-081]

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** `resurse/js/produse-cos.js`; `views/pagini/produse.ejs`.

**Prerequisites:** [068](#issue-068), [071](#issue-071), [078](#issue-078).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's virtual basket into selected subjects. Store a comma-separated ID list in localStorage; restore boxes using querySelector, and use onchange, push/indexOf/splice and join to add/remove IDs.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Selections survive reload and semester-filtered navigation; IDs not on the current page do not crash restoration. This is a saved selection, with no invented cart page or checkout.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Select two IDs, remove one and explain the exact stored string.

---

<a id="issue-082"></a>

### [082. Compare event registration and inspect DOM mutations in both catalog scripts][roadmap-action-082]

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** `resurse/js/produse.js`; `resurse/lectiile_urmatoare/js/produse.js`; `resurse/js/produse-cos.js`.

**Prerequisites:** [080](#issue-080), [081](#issue-081).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. In an isolated practice copy compare window.onload assignment with addEventListener('load'), plus DOMContentLoaded used by the theme code. Study the active script's demonstration that replaces the page title using innerHTML, rather than publishing that replacement on our site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner can explain handler replacement, coexistence and the difference between HTML markup and text. Demo globals a/b and title replacement are recognized as demonstrations.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Register two onload assignments, then two listeners, and describe the result.

---

<a id="issue-083"></a>

### [083. Study the unconnected calendar stylesheet with a small isolated fixture][roadmap-action-083]

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** `resurse/css/calendar.css`.

**Prerequisites:** [020](#issue-020), [024](#issue-024).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use a practice fixture to understand the seven-column grid, nth-child(n+8), .zi/.eveniment class combinations and container width. The stylesheet is imported by general.css but no calendar markup or calendar behavior exists in the active pages.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The CSS rules are explained and exercised without adding a calendar feature to the class website.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the first seven header cells and explain how the n+8 selector changes its targets.

---

<a id="issue-084"></a>

### [084. Compare alternate layouts and the delayed heading animation][roadmap-action-084]

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** `resurse/lectiile_urmatoare/css/general-v.css`; `resurse/lectiile_urmatoare/css/general1000-v.css`.

**Prerequisites:** [022](#issue-022), [028](#issue-028), [031](#issue-031), [032](#issue-032).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Compare the alternate grid maps, spacing variables, Roman row counter, circular back-to-top style and row-reversed iframe layout with active CSS. In a practice copy exercise the heading animation's delay, fill-mode, translateX and opacity.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both variants' unique mechanisms are understood without installing a second homepage or duplicate navigation. Only the practice fixture uses the alternate variant.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change animation-delay and fill-mode; predict the heading before and after the animation.

---

<a id="issue-085"></a>

### [085. Study the unused ingredient JSON as grouped and indexed concept data][roadmap-action-085]

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** `resurse/lectiile_urmatoare/json/ingrediente.json`; `resurse/lectiile_urmatoare/json/anunturi.json`.

**Prerequisites:** [059](#issue-059), [064](#issue-064).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Analyze the ingredient group's arrays and ingredient-name dictionary with quantity/unit/calories. In a practice copy map these structures to concept groups and per-concept properties without creating a new study calculator. Note that anunturi.json is empty.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner distinguishes arrays, nested objects, keyed lookup and numeric properties. No behavior is claimed for files that no route or script reads.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Retrieve one dictionary entry through a group member's name and modify one nested value.

---

<a id="issue-086"></a>

### [086. Study the supplied user and access-log database schema][roadmap-action-086]

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** `utilizatori.sql`; `index.js`; `views/fragmente/header.ejs`.

**Prerequisites:** [064](#issue-064).

**Steps**

1. Open and read the referenced example and identify the elements, selectors, functions or data used by this task.
2. In a disposable study database inspect the roles enum, users table, serial IDs, required values, unique username, defaults and access-log foreign key with nullable user_id. Do not add login, registration, email confirmation or tracking routes: the archive has no such implementations.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner explains the schema and relationship; menu placeholders, uploaded-image folders and MongoDB null fields are not presented as implemented features.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Attempt an access row with a nonexistent user ID and explain the foreign-key failure.

---

## Technical references for necessary corrections

Parameter values from URLs should be passed separately to SQL, using [node-postgres parameterized queries](https://node-postgres.com/features/queries); this keeps the same teacher feature while correcting direct string interpolation. Template syntax is documented by [EJS](https://ejs.co/). The teacher uses Express 5.1.0; named wildcard matching and root handling are documented in the [Express 5 migration guide](https://expressjs.com/en/guide/migrating-5/). These references support implementation correctness, not additional product features.


<!-- roadmap-action-links:start -->
[roadmap-action-001]: https://github.com/infoid26/Website/issues/new?title=001.%20Organize%20static%20assets%20under%20the%20teacher%27s%20resource%20folders&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20001%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Ffragmente%2Fhead.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20Current%20main-branch%20website.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Move%20our%20existing%20CSS%2C%20JavaScript%20and%20images%20into%20resurse%2Fcss%2C%20resurse%2Fjs%20and%20resurse%2Fimagini.%20Update%20their%20references%20in%20index.html%20and%20faq.html.%20Keep%20existing%20variable%20and%20function%20names.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20existing%20pages%20retain%20their%20appearance%20and%20behavior%3B%20all%20moved%20assets%20load.%20Do%20not%20copy%20node_modules%2C%20backup%2C%20encoded%20file-URL%20folders%20or%20generated%20outputs.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20relative%20asset%20path%2C%20inspect%20the%20failed%20request%2C%20then%20restore%20it.
[roadmap-action-002]: https://github.com/infoid26/Website/issues/28
[roadmap-action-003]: https://github.com/infoid26/Website/issues/new?title=003.%20Build%20the%20welcome%20section%20using%20semantic%20headings&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20003%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Replace%20the%20homepage%20construction%20placeholder%20with%20one%20welcome%20section%2C%20using%20hgroup%2C%20h2%2C%20a%20subtitle%20and%20introductory%20paragraphs.%20Retain%20the%20existing%20page%20h1.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20heading%20hierarchy%20follows%20the%20teacher%27s%20welcome%20example%20and%20the%20content%20describes%20our%20class%20without%20fabricated%20institutional%20claims.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20subtitle%20and%20explain%20the%20role%20of%20h1%2C%20h2%2C%20hgroup%20and%20p.
[roadmap-action-004]: https://github.com/infoid26/Website/issues/new?title=004.%20Build%20the%20class%20activities%20section%20with%20articles%20and%20text%20semantics&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20004%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-004%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20teacher%27s%20promotions%20articles%20into%20class%20study%20activities%20or%20opportunities%20supplied%20by%20the%20team.%20Use%20article%2C%20h3%2C%20ordered%20lists%2C%20b%2Fstrong%2C%20i%20with%20lang%2C%20abbr%20with%20title%2C%20and%20s%2Fins%20only%20where%20their%20meaning%20is%20justified.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20article%20has%20a%20heading%3B%20a%20genuine%20correction%20can%20demonstrate%20s%2Fins.%20No%20invented%20dates%2C%20discounts%2C%20scholarships%20or%20official%20facts%20are%20published.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20the%20semantic%20differences%20between%20b%2Fstrong%20and%20s%2Fins%3B%20modify%20one%20list%20and%20abbreviation.
[roadmap-action-005]: https://github.com/infoid26/Website/issues/new?title=005.%20Add%20a%20subject%20overview%20with%20nested%20sections%20and%20lists&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20005%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-005%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20homepage%20product%20overview%20into%20a%20short%20overview%20of%20subjects%20and%20concepts.%20Use%20nested%20sections%2C%20h3%20and%20unordered%20lists.%20This%20is%20an%20overview%2C%20distinct%20from%20the%20later%20full%20database%20catalog%2C%20as%20in%20the%20teacher%27s%20homepage%20and%20products%20page.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20overview%20groups%20team-confirmed%20content%20and%20does%20not%20duplicate%20the%20complete%20catalog%20or%20the%20FAQ.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20concept%20to%20one%20subject%20list%20and%20explain%20nested%20headings.
[roadmap-action-006]: https://github.com/infoid26/Website/issues/new?title=006.%20Represent%20the%20class%20schedule%20as%20an%20HTML%20table&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20006%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-006%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20the%20teacher%27s%20thead%2Ftbody%2C%20th%2Ftd%2C%20br%20and%20rowspan%20structure%20to%20show%20a%20team-confirmed%20class%20schedule.%20Keep%20the%20existing%20PDF%20link.%20Choose%20merged%20cells%20that%20reflect%20the%20real%20schedule.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20table%20is%20readable%20before%20styling%2C%20row%20spans%20align%20correctly%2C%20and%20schedule%20entries%20are%20supplied%20or%20verified%20by%20the%20team.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20rowspan%20and%20repair%20the%20resulting%20row%20alignment.
[roadmap-action-007]: https://github.com/infoid26/Website/issues/new?title=007.%20Add%20dated%20class%20announcements%20with%20time%20elements&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20007%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20announcements%20section%20into%20class%20notices.%20Use%20time%20with%20machine-readable%20datetime%2C%20strong%20and%20adjacent%20span%20elements%20as%20in%20the%20example.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Dates%20and%20notice%20text%20come%20from%20the%20team%3B%20the%20markup%20supports%20the%20teacher%27s%20later%20date%20attribute%20selectors.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20datetime%20independently%20of%20visible%20text%20and%20explain%20why%20both%20must%20agree.
[roadmap-action-008]: https://github.com/infoid26/Website/issues/new?title=008.%20Move%20the%20existing%20FAQ%20into%20the%20homepage%2C%20matching%20the%20teacher%27s%20structure&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20008%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Read%20the%20teacher%27s%20index-intrebari%20section%3A%20details%2Fsummary%20questions%20are%20part%20of%20the%20homepage%2C%20not%20a%20separate%20page.%0A2.%20Move%20reusable%20question%2Fanswer%20content%20from%20our%20current%20faq.html%20into%20one%20homepage%20section%20with%20id%20index-intrebari%20and%20an%20h2.%20Retain%20native%20details%2Fsummary%20behavior%20and%20the%20agreed%20class%20content.%20Remove%20the%20dedicated%20FAQ%20destination%2C%20search%20panel%2C%20category%20controls%2C%20sidebar%20and%20faq.js%20inclusion%20from%20the%20target%20site%3B%20those%20features%20are%20not%20implemented%20in%20the%20teacher%27s%20FAQ.%20Preserve%20reusable%20names%20and%20do%20not%20rename%20functions%20as%20part%20of%20this%20task.%0A3.%20Update%20FAQ%20navigation%20to%20the%20homepage%20section%20anchor.%20Remove%20the%20obsolete%20standalone%20FAQ%20file%20from%20the%20target%20site%20once%20its%20content%20has%20been%20transferred%3B%20Git%20history%20preserves%20the%20previous%20implementation.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20FAQ%20questions%20appear%20exactly%20once%2C%20on%20the%20homepage%2C%20and%20open%2Fclose%20using%20native%20details%2Fsummary.%20The%20FAQ%20navigation%20targets%20%23index-intrebari%20from%20the%20homepage%20and%20the%20corresponding%20homepage%20anchor%20from%20other%20pages%20once%20they%20exist.%0A-%20%5B%20%5D%20No%20dedicated%20FAQ%20page%2C%20FAQ%20search%20script%2C%20category%20filter%2C%20sidebar%20or%20duplicated%20answers%20remain%20in%20the%20target%20structure.%20Subsequent%20EJS%20conversion%20keeps%20the%20FAQ%20in%20views%2Fpagini%2Findex.ejs.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20details%2Fsummary%20pair%20inside%20index-intrebari%20and%20change%20its%20answer%3B%20explain%20why%20no%20separate%20page%20or%20JavaScript%20handler%20is%20required.
[roadmap-action-009]: https://github.com/infoid26/Website/issues/new?title=009.%20Add%20presentation%20figures%20and%20a%20static%20gallery&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20009%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20figure%2C%20img%20and%20figcaption%20for%20presentation%20images%20and%20one%20static%20gallery.%20The%20teacher%20has%20three%20explicitly%20placed%20figures%20plus%20a%20fourth%20unassigned%20figure%20in%20the%20current%20version%3B%20study%20that%20distinction.%20Use%20supplied%20class-related%20images.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20meaningful%20image%20has%20suitable%20alt%20text%20and%20a%20caption.%20The%20presentation%20and%20gallery%20reuse%20images%20only%20when%20intentional%3B%20no%20second%20gallery%20page%20is%20created.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20caption%20and%20explain%20why%20the%20fourth%20figure%20does%20not%20have%20a%20named%20grid%20area.
[roadmap-action-010]: https://github.com/infoid26/Website/issues/new?title=010.%20Use%20picture%20and%20source%20for%20responsive%20presentation%20images&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20010%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-010%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B009%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Create%20suitable%20versions%20of%20one%20supplied%20presentation%20image.%20Add%20picture%20with%20ordered%20source%20elements%20and%20the%20teacher%27s%20700px%20and%201200px%20media%20conditions%2C%20followed%20by%20an%20img%20fallback.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Narrow%2C%20medium%20and%20wide%20viewports%20select%20the%20expected%20source%3B%20fallback%20alt%20text%20remains%20meaningful.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Swap%20source%20order%2C%20observe%20which%20rule%20wins%2C%20then%20restore%20it.
[roadmap-action-011]: https://github.com/infoid26/Website/issues/new?title=011.%20Add%20the%20local%20video%20example%20with%20alternate%20formats&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20011%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20a%20team-supplied%20presentation%20or%20study%20clip%20to%20reproduce%20video%2C%20multiple%20source%20formats%2C%20playsinline%2C%20autoplay%2C%20loop%20and%20muted.%20Keep%20the%20markup%20separate%20from%20the%20later%20video%20decoration%20styles.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Available%20formats%20load%3B%20the%20muted%20loop%20behaves%20as%20intended%20in%20a%20browser%20that%20permits%20autoplay.%20The%20media%20type%20matches%20the%20actual%20file%20format.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20why%20muted%20matters%20for%20autoplay%20and%20change%20loop%20behavior.
[roadmap-action-012]: https://github.com/infoid26/Website/issues/new?title=012.%20Add%20bilingual%20timed%20video%20captions&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20012%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-012%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fvideo%2Ftracks%2Fcaptions-ciocolata.vtt%60%3B%20%60resurse%2Fvideo%2Ftracks%2Fcaptions-ciocolata-en.vtt%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B011%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Write%20Romanian%20and%20English%20WebVTT%20captions%20for%20the%20chosen%20clip%20and%20connect%20them%20through%20track%2C%20kind%2C%20srclang%2C%20label%20and%20default.%20Study%20the%20embedded%20caption%20data%20URLs%20in%20the%20teacher%27s%20EJS%20page%20as%20an%20alternate%20representation.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20tracks%20have%20valid%20timings%20and%20can%20be%20enabled%20during%20a%20temporary%20controls-enabled%20browser%20check.%20Avoid%20copying%20the%20teacher%27s%20image%2Fpng%20MIME%20label%20for%20WebVTT%20data.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20one%20cue%20boundary%20and%20explain%20the%20relationship%20between%20track%20and%20a%20VTT%20file.
[roadmap-action-013]: https://github.com/infoid26/Website/issues/new?title=013.%20Switch%20embedded%20study%20videos%20through%20a%20named%20iframe&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20013%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-013%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B003%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-003%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20recipe%20links%20into%20team-selected%20study%20video%20links.%20Use%20one%20iframe%20with%20a%20name%20and%20multiple%20anchors%20whose%20target%20matches%20it%3B%20preserve%20the%20teacher%27s%20mechanism%20without%20JavaScript.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20link%20changes%20the%20same%20embedded%20player%3B%20no%20extra%20video%20page%20or%20player%20is%20added.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20an%20anchor%20target%20and%20explain%20why%20it%20no%20longer%20updates%20the%20iframe.
[roadmap-action-014]: https://github.com/infoid26/Website/issues/new?title=014.%20Extend%20footer%20links%20with%20address%20and%20downloadable%20content&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20014%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.html%60%3B%20%60views%2Ffragmente%2Ffooter.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Retain%20our%20existing%20community%20links%20and%20copyright.%20Add%20a%20legitimate%20contact%20address%2Fmailto%20or%20tel%20link%20where%20the%20team%20supplies%20one%2C%20and%20a%20same-origin%20download%20example%20using%20our%20existing%20schedule%20or%20an%20approved%20asset.%20Study%20the%20teacher%27s%20character%20entities.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20footer%20uses%20address%20appropriately%3B%20download%20has%20a%20meaningful%20filename%3B%20no%20fictitious%20email%20or%20phone%20is%20published.%20Correct%20tel%20syntax%20rather%20than%20copying%20the%20teacher%27s%20bare%20phone%20href.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20download%20filename%3B%20explain%20mailto%2C%20tel%2C%20download%2C%20%26lt%3B%20and%20%26copy%3B.
[roadmap-action-015]: https://github.com/infoid26/Website/issues/new?title=015.%20Complete%20the%20favicon%20family%20and%20web%20manifest&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20015%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-015%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20HTML.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60resurse%2Fimagini%2Ffavicon%2Fsite.webmanifest%60%3B%20%60exemplu-1.html%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Extend%20the%20already%20completed%20favicon%20issue%20%2312%20with%20the%20teacher%27s%20PNG%2FSVG%2FICO%20links%2C%20apple-touch-icon%20and%20manifest%20where%20generated%20formats%20are%20available.%20Set%20our%20site%27s%20name%20and%20matching%20icon%20paths.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Existing%20favicon%20work%20is%20reused%3B%20every%20declared%20format%20exists%20and%20manifest%20paths%20resolve.%20A%20manifest%20does%20not%20imply%20an%20offline%20application.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20manifest%20icon%20path%20and%20locate%20the%20resulting%20failed%20request.
[roadmap-action-016]: https://github.com/infoid26/Website/issues/new?title=016.%20Separate%20shared%2C%20page-specific%20and%20responsive%20CSS&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20016%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60%3B%20%60views%2Ffragmente%2Fhead.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Separate%20navigation%2C%20schedule%2C%20homepage%20FAQ%2C%20gallery%20and%20video%20styles%20following%20the%20teacher%27s%20stylesheet%20responsibilities.%20Preserve%20existing%20names%20where%20they%20are%20reused.%20Use%20CSS%20imports%20and%20linked%20responsive%20files%20as%20in%20the%20teacher%27s%20project%3B%20record%20load%20order%20before%20moving%20rules.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%2C%20including%20its%20FAQ%20section%2C%20renders%20correctly.%20No%20stylesheet%20is%20renamed%20solely%20to%20match%20the%20teacher%3B%20the%20folder%20roles%20and%20CSS%20cascade%20are%20understood.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Disable%20one%20import%20and%20identify%20the%20affected%20component%3B%20explain%20why%20later%20rules%20can%20override%20earlier%20ones.
[roadmap-action-017]: https://github.com/infoid26/Website/issues/new?title=017.%20Introduce%20theme%20variables%2C%20root%20units%20and%20the%20box%20model&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20017%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B016%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Replace%20repeated%20theme%20values%20with%20CSS%20custom%20properties%2C%20without%20gratuitously%20renaming%20existing%20properties.%20Use%20root%20font-size%2C%20rem%2Fem%2C%20padding%2C%20margins%2C%20borders%2C%20min-width%20and%20box-sizing%20as%20illustrated%20by%20the%20teacher.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20one%20variable%20updates%20its%20intended%20components.%20The%20base%20text%20color%20is%20valid%3B%20do%20not%20copy%20the%20self-referencing%20--cl-text%20value%20from%20the%20source.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20inheritance%20and%20rem%20versus%20em%3B%20calculate%20the%20rendered%20size%20of%20one%20element.
[roadmap-action-018]: https://github.com/infoid26/Website/issues/new?title=018.%20Load%20external%20fonts%20and%20icon%20styles&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20018%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-018%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20the%20teacher%27s%20preconnect%2Ffont%20stylesheet%20and%20Font%20Awesome%20stylesheet%20mechanisms%20for%20a%20team-selected%20font%20and%20the%20existing%20navigation.%20Match%20the%20CSS%20font-family%20to%20a%20family%20actually%20loaded.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20font%20and%20a%20navigation%20icon%20appear%3B%20existing%20image%20links%20remain%20functional.%20No%20new%20icon%20library%20or%20unrelated%20interface%20is%20introduced.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Temporarily%20remove%20the%20font%20link%20and%20explain%20the%20fallback%20font.
[roadmap-action-019]: https://github.com/infoid26/Website/issues/new?title=019.%20Layer%20a%20fixed%20background%20image%20and%20a%20gradient&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20019%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20teacher%27s%20multiple%20background-image%20layers%2C%20repeat%2C%20size%2C%20fixed%20attachment%20and%20translucent%20main%20background%20to%20approved%20class%20visuals.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20gradient%20and%20image%20are%20both%20visible%20and%20content%20remains%20readable%3B%20their%20layer%20order%20is%20explained.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Reverse%20the%20background%20layers%20and%20change%20one%20gradient%20stop.
[roadmap-action-020]: https://github.com/infoid26/Website/issues/new?title=020.%20Build%20the%20desktop%20homepage%20grid%20with%20named%20areas&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20020%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60%3B%20%60index.html%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B008%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%29%2C%20%5B004%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-004%29%2C%20%5B005%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-005%29%2C%20%5B006%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-006%29%2C%20%5B007%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%29%2C%20%5B009%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20three%20columns%2C%20grid-template-areas%2C%20grid-area%20and%20gaps%20for%20our%20homepage%20sections.%20Place%20the%20actual%20FAQ%20section%20in%20the%20index-intrebari%20named%20area%2C%20as%20in%20the%20teacher%27s%20homepage%3B%20do%20not%20substitute%20a%20link%20to%20a%20separate%20page.%20Account%20for%20the%20fourth%20figure%27s%20automatic%20placement.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Every%20included%20section%20has%20a%20deliberate%20position%3B%20no%20duplicated%20FAQ%20content%20is%20added.%20The%20author%20can%20map%20each%20child%20to%20the%20grid.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20announcements%20by%20editing%20only%20the%20grid%20area%20map.
[roadmap-action-021]: https://github.com/infoid26/Website/issues/new?title=021.%20Adapt%20the%20homepage%20grid%20at%20the%20medium%20breakpoint&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20021%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-021%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral1000.css%60%3B%20%60views%2Ffragmente%2Fhead.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B020%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20the%20teacher%27s%201000px%20responsive%20stylesheet%20mechanism%3A%20two%20columns%2C%20rearranged%20areas%2C%20reduced%20root%20font%20size%20and%20outer%20padding%3B%20include%20the%20circular%20presentation-image%20treatment.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20At%20medium%20width%20the%20sections%20rearrange%20without%20changes%20to%20their%20HTML%3B%20the%20circular%20image%20styles%20apply%20only%20where%20intended.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20the%20schedule%20row%20and%20explain%20why%20media-specific%20CSS%20wins.
[roadmap-action-022]: https://github.com/infoid26/Website/issues/new?title=022.%20Adapt%20the%20layout%20at%20the%20small%20breakpoint&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20022%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral700.css%60%3B%20%60resurse%2Fcss%2Fgalerie-statica-500.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B021%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-021%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20the%20teacher%27s%20700px%20block%20flow%20and%20500px%20gallery%20rules%2C%20reduced%20root%20font%20size%2C%20and%20hiding%20of%20the%20decorated%20local%20video%2Fiframe%20area%20at%20the%20illustrated%20breakpoints.%20Do%20not%20invent%20a%20separate%20mobile%20site.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Check%20widths%20above%20and%20below%201000px%2C%20700px%20and%20500px%2C%20including%20the%20teacher%27s%20minimum%20width.%20The%20homepage%20FAQ%20participates%20in%20the%20same%20responsive%20page%20flow%20as%20the%20teacher%27s%20FAQ.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20breakpoint%20and%20predict%20which%20styles%20now%20apply.
[roadmap-action-023]: https://github.com/infoid26/Website/issues/new?title=023.%20Style%20sections%20with%20border%20images%2C%20rounded%20corners%20and%20shadows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20023%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-023%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B020%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Apply%20the%20teacher%27s%20border-image%20example%20to%20a%20suitable%20class%20section%20and%20border%2Fradius%2Fshadow%20treatment%20to%20nested%20overview%20sections.%20Use%20an%20approved%20decorative%20asset.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20image%20border%2C%20ordinary%20border%20and%20nested%20card%20styles%20can%20each%20be%20identified%3B%20the%20decoration%20does%20not%20create%20new%20content.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20a%20border-image%20with%20a%20normal%20border%20and%20explain%20the%20difference.
[roadmap-action-024]: https://github.com/infoid26/Website/issues/new?title=024.%20Style%20announcement%20dates%20with%20attribute%20and%20sibling%20selectors&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20024%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-024%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B007%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-007%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Apply%20datetime%20attribute%20substring%20selectors%20and%20adjacent-sibling%20selectors%20to%20selected%20announcement%20months.%20Use%20descendant%20and%20direct-child%20selectors%20where%20illustrated.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Only%20matching%20dates%20and%20their%20intended%20adjacent%20spans%20receive%20the%20styles.%20No%20JavaScript%20date%20filter%20is%20added.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20datetime%20month%20and%20explain%20why%20the%20neighboring%20span%20changes%20color.
[roadmap-action-025]: https://github.com/infoid26/Website/issues/new?title=025.%20Reproduce%20the%20floated%20presentation%20and%20gradient%20masks&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20025%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B010%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-010%29%2C%20%5B019%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-019%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20float%2C%20width%2C%20nested%20masks%2C%20mask-repeat%20and%20mask-size%20for%20the%20presentation%20image%20and%20adjacent%20introduction%20text%2C%20following%20the%20teacher%27s%20two%20mask%20directions.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20image%20fades%20at%20the%20intended%20edges%20and%20surrounding%20text%20flows%20correctly%3B%20explain%20the%20nested%20wrappers.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Remove%20one%20mask%2C%20then%20change%20the%20float%20direction%20and%20restore%20it.
[roadmap-action-026]: https://github.com/infoid26/Website/issues/new?title=026.%20Build%20the%20decorative%20separator%20with%20multiple%20repeating%20images&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20026%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-026%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B025%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-025%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20hr.prajituri%20with%20two%20approved%20images%2C%20independent%20background%20sizes%2C%20repeat-x%2Fspace%20and%20clear%3Aboth.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20separator%20is%20decorative%2C%20repeats%20as%20intended%20and%20clears%20the%20preceding%20floated%20content.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20background%20repeat%20mode%20and%20explain%20clear%3Aboth.
[roadmap-action-027]: https://github.com/infoid26/Website/issues/new?title=027.%20Adapt%20the%20existing%20desktop%20menu%20to%20the%20teacher%27s%20sizing%20variables&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20027%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-027%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fnav.css%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B016%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Reshape%20our%20existing%20navigation%20to%20follow%20the%20teacher%27s%20arrangement%3A%20navigation%20before%20the%20header%2C%20a%20homepage%20submenu%20with%20section%20anchors%20including%20FAQ%2C%20a%20secondary-page%20menu%2C%20and%20a%20catalog%20menu.%20Use%20the%20teacher%27s%20width%2Fheight%20variables%2C%20line-height%2C%20list%20reset%20and%20flex%20arrangement.%20Community%20URLs%20remain%20footer%20content%3B%20no%20separate%20FAQ%20menu%20destination%20remains.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Menu%20groups%20follow%20the%20teacher%27s%20page%2Fsection%20organization%2C%20the%20homepage%20FAQ%20link%20targets%20its%20section%2C%20and%20shared%20variables%20control%20sizing.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20button%20height%20and%20explain%20why%20line-height%20also%20matters.
[roadmap-action-028]: https://github.com/infoid26/Website/issues/new?title=028.%20Animate%20submenu%20opening%20with%20keyframes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20028%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fnav.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B027%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-027%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20scaleY%2C%20transform-origin%2C%20opacity%2C%20animation%20duration%20and%20transitions%20from%20the%20teacher%27s%20submenu%20example%20to%20our%20existing%20submenus.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Opening%20a%20submenu%20animates%20from%20its%20top%20edge%20and%20layers%20correctly%20above%20page%20content.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20transform-origin%20and%20duration%2C%20then%20distinguish%20animation%20from%20transition.
[roadmap-action-029]: https://github.com/infoid26/Website/issues/new?title=029.%20Switch%20menu%20labels%20to%20icons%20at%20medium%20widths&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20029%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-029%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fnav1000.css%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B018%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-018%29%2C%20%5B027%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-027%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20separate%20text%2Ficon%20representations%20and%20the%20teacher%27s%201000px%20stylesheet%20rules%3B%20reuse%20existing%20labels%20and%20destinations.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20At%20medium%20widths%20the%20intended%20icons%20replace%20text%20while%20their%20destination%20and%20accessible%20meaning%20remain%20clear.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20display%3Anone%20and%20change%20the%20medium%20menu%20width%20variable.
[roadmap-action-030]: https://github.com/infoid26/Website/issues/new?title=030.%20Add%20the%20CSS-only%20hamburger%20menu%20for%20small%20screens&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20030%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-030%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fnav700.css%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B028%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%29%2C%20%5B029%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-029%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20label%2Ffor%2C%20a%20hidden%20checkbox%2C%20the%20adjacent%20sibling%20%3Achecked%20selector%2C%20absolute%20positioning%20and%20the%20teacher%27s%20scale%20opening%20animation.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20hamburger%20opens%20and%20closes%20the%20existing%20menu%20at%20small%20widths%20without%20JavaScript.%20Submenus%20still%20lead%20to%20real%20targets.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20how%20label%20toggles%20the%20checkbox%20and%20why%20DOM%20order%20matters%20for%20the%20%2B%20selector.
[roadmap-action-031]: https://github.com/infoid26/Website/issues/new?title=031.%20Add%20the%20fixed%20back-to-top%20control%20and%20CSS%20triangle&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20031%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-031%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60%3B%20%60views%2Ffragmente%2Ffooter.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B014%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20teacher%27s%20top%20anchor%2C%20fixed%20placement%2C%20absolute%20child%20triangle%2C%20border%20geometry%2C%20pseudo-element%20decoration%2C%20opacity%20and%20hover%20effect.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20control%20returns%20to%20the%20top%20and%20stays%20visible%20while%20scrolling.%20Decorative%20content%20is%20implemented%20in%20CSS%20rather%20than%20an%20extra%20page.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20triangle%20borders%20and%20explain%20fixed%20versus%20absolute%20positioning.
[roadmap-action-032]: https://github.com/infoid26/Website/issues/new?title=032.%20Style%20the%20named%20iframe%20tabs%20using%20flex%20and%20gradients&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20032%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-032%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgeneral.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B013%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-013%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20flex-direction%2C%20block%20links%2C%20rounded%20top%20corners%2C%20gradient%20backgrounds%20and%20hover%20transitions%20for%20the%20existing%20named-iframe%20links.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20tabs%20still%20switch%20the%20same%20iframe%20and%20exhibit%20the%20teacher%27s%20visual%20mechanisms%3B%20small-screen%20behavior%20follows%20the%20responsive%20issue.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20flex-direction%20and%20explain%20the%20visual%20order%20without%20changing%20HTML.
[roadmap-action-033]: https://github.com/infoid26/Website/issues/new?title=033.%20Style%20the%20static%20gallery%20with%20grid%20and%20CSS%20counters&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20033%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-033%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fgalerie-statica.css%60%3B%20%60resurse%2Fcss%2Fgalerie-statica-500.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B009%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29%2C%20%5B022%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20three%20columns%2C%20separate%20gaps%2C%20counter-reset%2C%20counter-increment%20and%20upper-alpha%20generated%20caption%20prefixes.%20Study%20the%20unusual%20initial%20counter%20value%203%20and%20increment%202%20in%20the%20source.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Captions%20follow%20the%20chosen%20documented%20numbering%3B%20the%20gallery%20becomes%20block%20flow%20at%20500px.%20Duplicate%20source%20media%20rules%20are%20understood%20without%20duplicate%20tasks.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Predict%20the%20first%20two%20caption%20prefixes%3B%20change%20the%20counter%20style.
[roadmap-action-034]: https://github.com/infoid26/Website/issues/new?title=034.%20Style%20the%20homepage%20FAQ%20with%20the%20teacher%27s%20counters%20and%20open-state%20indicator&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20034%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-034%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Ffaq.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B008%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%29%2C%20%5B016%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Style%20the%20migrated%20homepage%20details%2Fsummary%20section%20with%20generated%20numbering%2C%20the%20teacher%27s%20rotated%20image%20marker%2C%20details%5Bopen%5D%2C%20custom%20summary%20marker%20and%20answer%20border.%20Scope%20the%20rules%20to%20the%20homepage%20FAQ%20section.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20FAQ%20questions%20exist%20only%20on%20the%20homepage.%20Opening%20a%20question%20changes%20its%20indicator%20and%20generated%20numbering%20is%20not%20duplicated%20by%20hardcoded%20numbers.%20No%20FAQ%20search%2C%20category%20filtering%20or%20dedicated-page%20layout%20remains.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20counter%20placement%20and%20explain%20why%20hidden%20questions%20may%20affect%20numbering.
[roadmap-action-035]: https://github.com/infoid26/Website/issues/new?title=035.%20Style%20the%20schedule%20and%20generate%20row%20codes%20with%20counters&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20035%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-035%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Forar.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B006%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-006%29%2C%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Apply%20border-collapse%2C%20cell%20borders%2C%20padding%2C%20counter%20reset%2Fincrement%2C%20first-child%20and%20nth-child%20selectors%20and%20generated%20row-code%20prefixes.%20Choose%20actual%20schedule%20grouping%20rather%20than%20inventing%20a%20weekday%2Fweekend%20split.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20code%20column%20is%20generated%20in%20CSS%3B%20merged%20cells%20remain%20aligned.%20The%20author%20explains%20the%20teacher%27s%20reset%20at%20row%20six%20and%20changed%20prefix.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20reset%20position%20and%20predict%20the%20resulting%20row%20codes.
[roadmap-action-036]: https://github.com/infoid26/Website/issues/new?title=036.%20Build%20the%20decorated%20video%20composition%20with%20positioning%20and%20transforms&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20036%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-036%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fvideo.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B011%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-011%29%2C%20%5B022%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Reproduce%20the%20relative%20container%2C%20transformed%20decorative%20image%2C%20absolute%20centering%20wrapper%2C%20flex%20centering%2C%20clipping%2C%20rounded%20video%20and%20pseudo-element%20shadow.%20Use%20an%20approved%20class%20visual%20in%20place%20of%20the%20plate.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20same%20video%20is%20decorated%20without%20an%20extra%20player%3B%20its%20responsive%20hiding%20behavior%20remains%20consistent.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20rotateX%20and%20explain%20the%20stacking%20and%20positioning%20of%20each%20wrapper.
[roadmap-action-037]: https://github.com/infoid26/Website/issues/new?title=037.%20Style%20video%20captions%20with%20cue%20selectors&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20037%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-037%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20CSS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fvideo.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B012%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-012%29%2C%20%5B036%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-036%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20%3A%3Acue%20to%20style%20caption%20background%2C%20color%20and%20font%20size%2C%20including%20the%20teacher%27s%201000px%20media%20variation.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20When%20captions%20are%20enabled%2C%20both%20language%20tracks%20use%20the%20intended%20cue%20style.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20only%20caption%20text%20color%20and%20explain%20why%20an%20ordinary%20p%20selector%20cannot%20style%20the%20cues.
[roadmap-action-038]: https://github.com/infoid26/Website/issues/new?title=038.%20Switch%20light%20and%20dark%20themes%20through%20a%20button%20event&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20038%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-038%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Browser%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fschimba_tema.js%60%3B%20%60resurse%2Fcss%2Fgeneral.css%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B017%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-017%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20one%20theme%20button%20and%20a%20DOMContentLoaded%20handler.%20Use%20getElementById%20and%20classList.toggle%20on%20body.dark%2C%20starting%20with%20event%20handling%20and%20conditions%20before%20persistence.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20button%20toggles%20both%20color%20and%20background%20variables.%20One%20listener%20owns%20the%20button%3B%20it%20coexists%20with%20the%20teacher%27s%20other%20page%20scripts.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20browser%20versus%20server%20JavaScript%3B%20change%20one%20dark-theme%20variable.
[roadmap-action-039]: https://github.com/infoid26/Website/issues/new?title=039.%20Persist%20and%20restore%20the%20theme%20with%20localStorage&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20039%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-039%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Browser%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Ftema.js%60%3B%20%60resurse%2Fjs%2Fschimba_tema.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Ftema.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B038%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-038%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Save%20the%20dark%20preference%20using%20setItem%2FremoveItem%20and%20restore%20it%20when%20the%20body%20exists.%20Compare%20the%20teacher%27s%20active%20split%20scripts%20with%20the%20alternate%20combined%20script%2C%20using%20only%20one%20implementation%20in%20our%20site.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Theme%20choice%20survives%20reload%20and%20navigation.%20Stored%20strings%20and%20CSS%20body%20classes%20are%20distinguished%3B%20no%20duplicate%20click%20handlers%20are%20installed.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Delete%20the%20stored%20preference%20in%20browser%20tools%20and%20predict%20the%20next%20load.
[roadmap-action-040]: https://github.com/infoid26/Website/issues/new?title=040.%20Implement%20the%20teacher%27s%20cookie%20helper%20functions&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20040%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-040%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Browser%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B038%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-038%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Study%20and%20implement%20setCookie%2C%20getCookie%20and%20deleteCookie%2C%20using%20Date%2C%20UTC%20expiry%2C%20template%20literals%2C%20split%2C%20trim%2C%20startsWith%20and%20return.%20Keep%20the%20teacher%27s%20function%20names%20when%20using%20them.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20cookie%20can%20be%20created%2C%20read%20and%20expired%20on%20the%20same%20HTTP%20origin.%20Explain%20cookies%20versus%20localStorage%20and%20test%20the%20effective%20cookie%20path.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Create%20a%20short-lived%20practice%20cookie%2C%20retrieve%20it%2C%20expire%20it%20and%20explain%20each%20result.
[roadmap-action-041]: https://github.com/infoid26/Website/issues/new?title=041.%20Add%20the%20school-project%20banner%20and%20remember%20acceptance&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20041%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-041%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Browser%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fcookies.js%60%3B%20%60views%2Ffragmente%2Ffooter.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B040%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-040%29%2C%20%5B014%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-014%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20the%20teacher%27s%20project%20banner%20and%20acceptance%20button%20to%20the%20footer.%20Read%20acceptat_banner%20on%20load%20and%20hide%20the%20banner%20when%20accepted%3B%20preserve%20the%20example%27s%2060000ms%20expiry.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20banner%20hides%20after%20acceptance%2C%20stays%20hidden%20on%20reload%20while%20the%20cookie%20remains%20valid%2C%20and%20reappears%20after%20expiry.%20Verify%20behavior%20across%20homepage%20and%20secondary-page%20paths.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20expiry%20to%20a%20short%20interval%20and%20explain%20the%20resulting%20behavior.
[roadmap-action-042]: https://github.com/infoid26/Website/issues/new?title=042.%20Create%20the%20Node%20package%20and%20understand%20dependency%20installation&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20042%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-042%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60package.json%60%3B%20%60package-lock.json%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B001%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-001%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Create%20our%20package.json%20for%20the%20server%20stage%20and%20initially%20install%20Express%20and%20EJS.%20Inspect%20the%20teacher%27s%20remaining%20dependencies%2C%20installing%20them%20in%20their%20own%20later%20tasks.%20Keep%20node_modules%20excluded%20by%20the%20existing%20.gitignore.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20package.json%20and%20the%20lockfile%20are%20versioned%3B%20node_modules%20is%20not.%20The%20author%20can%20explain%20require%2C%20dependency%20versions%20and%20why%20the%20teacher%27s%20test%20script%20is%20a%20placeholder.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20what%20npm%20install%20restores%20from%20a%20clean%20checkout%20and%20why%20node_modules%20is%20not%20a%20source%20file.
[roadmap-action-043]: https://github.com/infoid26/Website/issues/new?title=043.%20Run%20an%20Express%20server%20and%20serve%20existing%20static%20resources&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20043%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B042%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-042%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Create%20the%20server%20entry%20point%20using%20require%2C%20express%2C%20path%2C%20express.static%20and%20listen.%20Serve%20the%20current%20homepage%20for%20this%20intermediate%20step%20and%20resources%20at%20%2Fresurse.%20Use%20localhost%3A8080%20as%20in%20the%20example.%20Add%20the%20teacher%27s%20explicit%20%2Ffavicon.ico%20route%20using%20res.sendFile.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%20can%20be%20opened%20over%20HTTP%20and%20their%20assets%20load%20through%20the%20server.%20Explain%20that%20shared%20development%20uses%20Git%20branches%2FPRs%20rather%20than%20simultaneous%20edits%20to%20one%20checkout.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20port%20and%20one%20resource%20route%3B%20explain%20which%20URLs%20change.
[roadmap-action-044]: https://github.com/infoid26/Website/issues/new?title=044.%20Use%20server%20paths%2C%20global%20configuration%20and%20startup%20folders&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20044%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B043%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Study%20__dirname%2C%20__filename%2C%20process.cwd%2C%20path.join%20and%20the%20teacher%27s%20obGlobal%20object.%20Reproduce%20only%20directories%20needed%20by%20active%20behavior%3B%20inspect%20temp%2Ftemp1%2Fpoze_uploadate%20as%20preparatory%20folders%2C%20not%20upload%20features.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Required%20directories%20are%20created%20only%20when%20missing%20and%20paths%20remain%20valid%20when%20the%20working%20directory%20changes.%20MongoDB%20placeholders%20stay%20identified%20as%20unused.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Run%20a%20path%20demonstration%20from%20another%20working%20directory%20and%20explain%20__dirname%20versus%20cwd.
[roadmap-action-045]: https://github.com/infoid26/Website/issues/new?title=045.%20Render%20the%20homepage%20with%20EJS%20instead%20of%20serving%20its%20HTML%20file&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20045%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-045%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B043%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Set%20view%20engine%20to%20ejs%2C%20move%20our%20homepage%20markup%20into%20views%2Fpagini%2C%20and%20introduce%20res.render.%20Explain%20server-rendered%20HTML%20and%20why%20EJS%20files%20are%20not%20directly%20opened%20in%20the%20browser.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20HTTP%20homepage%20preserves%20existing%20content%20and%20assets%3B%20the%20EJS%20source%20is%20processed%20on%20the%20server.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20text%20in%20the%20EJS%20template%20and%20explain%20where%20it%20becomes%20HTML.
[roadmap-action-046]: https://github.com/infoid26/Website/issues/new?title=046.%20Extract%20the%20shared%20head%20fragment&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20046%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-046%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B045%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-045%29%2C%20%5B015%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-015%29%2C%20%5B016%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-016%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Move%20shared%20charset%2C%20viewport%2C%20favicon%2C%20CSS%2C%20font%20and%20script%20references%20into%20views%2Ffragmente%2Fhead.ejs.%20Keep%20page-specific%20title%2C%20description%20and%20script%2Fstyle%20needs%20at%20the%20appropriate%20page%20level.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20homepage%20includes%20the%20head%20fragment%20and%20keeps%20one%20correct%20set%20of%20required%20references.%20Asset%20paths%20are%20root-relative%20under%20Express.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20shared%20stylesheet%20reference%20and%20explain%20the%20include%20path.
[roadmap-action-047]: https://github.com/infoid26/Website/issues/new?title=047.%20Extract%20shared%20navigation%2C%20header%20and%20footer%20fragments&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20047%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Ffragmente%2Fheader.ejs%60%3B%20%60views%2Ffragmente%2Ffooter.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B046%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-046%29%2C%20%5B002%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-002%29%2C%20%5B041%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-041%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Move%20the%20navigation%20followed%20by%20the%20header%20into%20one%20header%20fragment%20and%20the%20footer%20into%20one%20footer%20fragment%2C%20following%20the%20teacher%27s%20order%20and%20include%20mechanism.%20Retain%20current%20element%20IDs%2C%20variables%20and%20functions.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20One%20fragment%20owns%20the%20logo%2C%20menu%2C%20theme%20button%20and%20footer%20banner.%20A%20shared%20change%20no%20longer%20requires%20separate%20copies%20in%20pages.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20why%20%3C%25-%20include%28...%29%20%25%3E%20inserts%20markup%3B%20change%20one%20footer%20phrase.
[roadmap-action-048]: https://github.com/infoid26/Website/issues/new?title=048.%20Pass%20locals%20to%20a%20simple%20secondary%20page&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20048%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-048%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Fpagini%2Fdespre.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B047%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20the%20teacher%27s%20minimal%20despre%20page%20to%20learn%20res.render%20locals%20and%20include%20reuse.%20Supply%20a%20small%20confirmed%20class%20description%20or%20welcome%20value.%20Study%20%3C%25%20code%20%25%3E%2C%20escaped%20%3C%25%3D%20value%20%25%3E%20and%20raw%20%3C%25-%20markup%20%25%3E.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20supplied%20value%20appears%20in%20the%20page%3B%20changing%20the%20server%20value%20changes%20the%20render.%20Do%20not%20invent%20history%2Fmotivation%2Fgallery%20sections%20just%20because%20incomplete%20menu%20anchors%20mention%20them.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Pass%20a%20string%20containing%20%3Cb%3E%20and%20compare%20escaped%20and%20raw%20output%20without%20publishing%20untrusted%20HTML.
[roadmap-action-049]: https://github.com/infoid26/Website/issues/new?title=049.%20Add%20homepage%20aliases%20and%20the%20generic%20EJS%20page%20route&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20049%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-049%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Node%20and%20EJS.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B008%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-008%29%2C%20%5B048%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-048%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Reproduce%20%2F%2C%20%2Findex%20and%20%2Fhome%20aliases%20and%20the%20Express%205%20named%20wildcard%20route%20after%20specific%20routes.%20Use%20the%20teacher%27s%20res.render%20callback%20and%20res.send%20behavior%20for%20generic%20page%20lookup.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20homepage%20aliases%20render%20the%20same%20page%3B%20the%20secondary%20page%20resolves%2C%20and%20FAQ%20remains%20an%20anchor%20within%20the%20homepage.%20The%20root%20is%20handled%20explicitly%20because%20%2F%2Apagina%20does%20not%20include%20it.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Move%20the%20wildcard%20before%20a%20specific%20route%20in%20a%20practice%20copy%20and%20explain%20the%20effect.
[roadmap-action-050]: https://github.com/infoid26/Website/issues/new?title=050.%20Compile%20a%20SCSS%20file%20to%20CSS%20through%20Node&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20050%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-050%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60resurse%2Fscss%2Fexemplu.scss%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B044%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Install%20Sass%20and%20implement%20compileazaScss%20with%20optional%20output%20path%2C%20basename%2Fextname%20handling%2C%20isAbsolute%2Fpath.join%2C%20sass.compile%20and%20writeFileSync.%20Begin%20with%20the%20teacher%27s%20small%20example.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20deliberate%20SCSS%20input%20generates%20its%20CSS%20output%20in%20resurse%2Fcss%3B%20relative%20and%20absolute%20paths%20are%20understood.%20The%20source%20map%20option%20is%20explained%20separately%20from%20writing%20a%20map%20file.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20output%20path%20argument%20and%20predict%20the%20output%20filename.
[roadmap-action-051]: https://github.com/infoid26/Website/issues/new?title=051.%20Back%20up%20existing%20CSS%20before%20recompiling&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20051%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60backup%2Fresurse%2Fcss%2Fexemplu.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B050%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-050%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Extend%20the%20compilation%20function%20with%20existsSync%2C%20recursive%20mkdirSync%20and%20copyFileSync%20before%20replacing%20an%20existing%20CSS%20file.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20previous%20output%20is%20saved%20under%20backup%2Fresurse%2Fcss.%20Explain%20that%20the%20teacher%20overwrites%20one%20backup%20file%20rather%20than%20keeping%20timestamped%20history.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compile%20twice%20and%20compare%20current%20CSS%20with%20the%20single%20backup.
[roadmap-action-052]: https://github.com/infoid26/Website/issues/new?title=052.%20Compile%20SCSS%20at%20startup%20and%20watch%20for%20file%20changes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20052%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-052%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B051%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-051%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20readdirSync%20and%20extname%20to%20compile%20source%20SCSS%20files%20at%20startup%2C%20then%20fs.watch%20change%2Frename%20events%20and%20an%20existence%20check%20to%20recompile%20changed%20files.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20source%20edit%20produces%20updated%20CSS%3B%20deletion%20does%20not%20attempt%20to%20compile%20a%20missing%20file.%20Explain%20why%20a%20browser%20may%20still%20need%20a%20reload.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Rename%20a%20practice%20SCSS%20file%20and%20observe%20the%20watcher%20events.
[roadmap-action-053]: https://github.com/infoid26/Website/issues/new?title=053.%20Express%20the%20existing%20menu%20styles%20with%20SCSS%20nesting&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20053%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-053%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fscss%2Fnav1.scss%60%3B%20%60resurse%2Fcss%2Fnav1.css%60%3B%20%60resurse%2Fcss%2Fnav.css%60%3B%20%60resurse%2Flectiile_urmatoare%2Fscss%2Fnav.scss%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B028%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%29%2C%20%5B052%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-052%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Translate%20our%20existing%20menu%20rules%20into%20nested%20SCSS%20with%20%26%20hover%20selectors%2C%20preserving%20selectors.%20Inspect%20the%20teacher%27s%20nav1.scss%20versus%20linked%20nav.css%20mismatch%20and%20deliberately%20choose%20the%20output%20the%20page%20loads.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Compiled%20CSS%20preserves%20the%20menu%20behavior%3B%20the%20page%20references%20the%20generated%20file%20that%20actually%20changes.%20Do%20not%20maintain%20two%20competing%20editable%20menu%20implementations.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Expand%20one%20nested%20selector%20by%20hand%20and%20check%20the%20compiled%20result.
[roadmap-action-054]: https://github.com/infoid26/Website/issues/new?title=054.%20Study%20SCSS%20placeholders%20and%20extend%20in%20the%20small%20example&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20054%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-054%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fscss%2Fexemplu.scss%60%3B%20%60resurse%2Fcss%2Fexemplu.css%60%3B%20%60resurse%2Fscss%2Foutput.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B050%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-050%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20the%20teacher%27s%20%25grup-util%20and%20%40extend%20example%20in%20an%20isolated%20practice%20copy.%20Explain%20reusable%20declarations%20and%20the%20generated%20%23box%20rules%3B%20no%20arbitrary%20extra%20box%20is%20added%20to%20the%20class%20homepage.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20exercise%20compiles%20and%20the%20author%20can%20match%20source%20declarations%20to%20generated%20selectors.%20Generated%20duplicates%20and%20map%20references%20are%20recorded%20as%20outputs%2C%20not%20separate%20features.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20declaration%20to%20the%20placeholder%20and%20predict%20which%20rules%20receive%20it.
[roadmap-action-055]: https://github.com/infoid26/Website/issues/new?title=055.%20Customize%20Bootstrap%20through%20Sass%20and%20serve%20its%20distribution&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20055%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-055%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20SCSS%20and%20Bootstrap.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fscss%2Fcustomizare_bootstrap.scss%60%3B%20%60views%2Ffragmente%2Fhead.ejs%60%3B%20%60views%2Fpagini%2Findex.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B052%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-052%29%2C%20%5B046%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-046%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Install%20the%20teacher%27s%20Bootstrap%20dependency%2C%20expose%20its%20dist%20directory%20at%20%2Fdist%2C%20compile%20%40use%20with%20primary%2Fsecondary%20color%20overrides%20and%20load%20the%20customized%20CSS.%20Use%20the%20same%20single%20button%20example%20and%20script%20inclusion.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20the%20SCSS%20primary%20color%20affects%20the%20btn-primary%20example.%20Explain%20that%20loading%20Bootstrap%20JavaScript%20does%20not%20implement%20modals%2C%20carousels%20or%20dropdowns%20by%20itself.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20one%20Bootstrap%20color%2C%20recompile%20and%20find%20its%20effect.
[roadmap-action-056]: https://github.com/infoid26/Website/issues/new?title=056.%20Load%20the%20teacher%27s%20error%20definitions%20from%20JSON&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20056%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-056%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Errors.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjson%2Ferori.json%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B044%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Create%20error%20definitions%20with%20cale_baza%2C%20eroare_default%20and%20info_erori.%20Implement%20initErori%20using%20readFileSync%2C%20UTF-8%20conversion%2C%20JSON.parse%20and%20image%20path%20composition.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20definitions%20distinguish%20HTTP%20errors%20400%2F403%2F404%20from%20application%20IDs%201%2F2%2F3%20and%20a%20default%20fallback%3B%20referenced%20images%20exist.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20temporary%20error%20definition%20and%20explain%20why%20an%20identifier%20is%20not%20always%20an%20HTTP%20status.
[roadmap-action-057]: https://github.com/infoid26/Website/issues/new?title=057.%20Render%20reusable%20error%20pages%20with%20fallback%20and%20optional%20overrides&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20057%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-057%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Errors.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Feroare.ejs%60%3B%20%60resurse%2Fcss%2Feroare.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B056%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-056%29%2C%20%5B047%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Implement%20afisareEroare%20using%20find%2C%20optional%20title%2Ftext%2Fimage%20arguments%2C%20default%20fallback%2C%20the%20status%20flag%20and%20res.render.%20Build%20the%20teacher%27s%20two-column%20image%2Ftext%20styling%20and%20shared%20fragments.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Known%20and%20unknown%20identifiers%20render%3B%20supplied%20overrides%20replace%20defaults.%20Fix%20the%20malformed%20stylesheet%20link%20in%20the%20teacher%27s%20error%20template%20when%20adapting%20it.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Request%20an%20undefined%20identifier%20in%20a%20practice%20handler%20and%20predict%20the%20fallback.
[roadmap-action-058]: https://github.com/infoid26/Website/issues/new?title=058.%20Handle%20invalid%20template%20requests%20and%20missing%20pages&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20058%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-058%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Errors.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B049%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-049%29%2C%20%5B057%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-057%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Connect%20the%20error%20renderer%20to%20the%20named%20wildcard%3A%20reject%20direct%20.ejs%20URLs%20with%20400%2C%20resource-folder%20URLs%20with%20403%20and%20missing%20views%20with%20404.%20Study%20callback%20errors%20separately%20from%20synchronous%20try%2Fcatch.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20teacher%27s%20defined%20requests%20display%20the%20intended%20error%20pages%20and%20statuses.%20Explain%20that%20the%20resource%20check%20is%20specific%20to%20these%20routes%2C%20not%20a%20general%20access-control%20system.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trigger%20all%20three%20cases%20and%20distinguish%20a%20render%20callback%20error%20from%20a%20thrown%20exception.
[roadmap-action-059]: https://github.com/infoid26/Website/issues/new?title=059.%20Load%20gallery%20metadata%20into%20server%20memory&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20059%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Gallery%20JSON%20and%20images.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjson%2Fgalerie.json%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B044%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-044%29%2C%20%5B009%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-009%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Install%20Sharp%20for%20the%20next%20task%20and%20implement%20the%20JSON-loading%20part%20of%20initImagini.%20Use%20cale_galerie%20and%20an%20array%20of%20filename%2Fdescription%2Fmonth-list%20objects.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Metadata%20comes%20from%20one%20JSON%20file%20instead%20of%20repeated%20template%20values.%20Entries%20without%20luni%20remain%20distinguishable%20from%20entries%20with%20an%20array.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Remove%20a%20month%20list%20in%20a%20practice%20JSON%20file%20and%20explain%20optional%20data.
[roadmap-action-060]: https://github.com/infoid26/Website/issues/new?title=060.%20Generate%20gallery%20thumbnails%20with%20Sharp&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20060%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-060%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Gallery%20JSON%20and%20images.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B059%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Create%20the%20mediu%20directory%20when%20needed%2C%20split%20source%20filenames%2C%20resize%20to%20width%20300%20and%20write%20WebP%20thumbnails.%20Add%20browser-facing%20original%20and%20thumbnail%20paths%20to%20metadata.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20A%20thumbnail%20exists%20at%20the%20expected%20dimensions%20and%20format.%20Handle%20completion%20before%20relying%20on%20it%3B%20repeated%20server%20starts%20must%20not%20treat%20stale%20outputs%20as%20completed%20work.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20resize%20width%20and%20explain%20server%20file%20paths%20versus%20browser%20URLs.
[roadmap-action-061]: https://github.com/infoid26/Website/issues/new?title=061.%20Render%20gallery%20pictures%20from%20JSON%20and%20filter%20them%20by%20month&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20061%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-061%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Gallery%20JSON%20and%20images.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Fpagini%2Findex.ejs%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B060%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-060%29%2C%20%5B033%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-033%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Pass%20imagini%20through%20the%20homepage%20route%3B%20replace%20only%20the%20static%20gallery%27s%20repeated%20figures%20with%20an%20EJS%20loop%20and%20picture%20sources.%20Use%20Date.getMonth%2C%20includes%20and%20optional%20chaining%20for%20month%20availability.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20current-month%20entries%20render%20with%20a%201000px%20thumbnail%20source.%20Correct%20the%20teacher%27s%20ten-month%20lookup%20to%20support%20all%20twelve%20months%3B%20entries%20without%20luni%20follow%20the%20documented%20example%20behavior.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Test%20October%2C%20November%20and%20December%20in%20a%20practice%20copy%3B%20add%20one%20month%20to%20an%20image.
[roadmap-action-062]: https://github.com/infoid26/Website/issues/new?title=062.%20Create%20the%20PostgreSQL%20database%20and%20application%20role&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20062%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-062%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60readme-bd.txt%60%3B%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B042%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-042%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Install%20or%20access%20PostgreSQL%2C%20create%20a%20dedicated%20UTF-8%20study%20database%20and%20application%20role%20using%20pgAdmin%20as%20demonstrated%20by%20the%20teacher.%20Understand%20server%2C%20database%2C%20role%20and%20connection%20parameters%3B%20grant%20the%20needed%20table%2Fsequence%20privileges.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20team%20can%20connect%20with%20its%20own%20database%2Fuser%20values%3B%20the%20teacher%27s%20sample%20credentials%20are%20not%20reused.%20Explain%20that%20PostgreSQL%20is%20a%20separate%20process%20from%20Node%2C%20even%20on%20one%20machine.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20database%20name%20in%20a%20practice%20connection%20and%20identify%20the%20resulting%20failure.
[roadmap-action-063]: https://github.com/infoid26/Website/issues/new?title=063.%20Define%20subject%20domains%20and%20semesters%20as%20PostgreSQL%20enums&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20063%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B062%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-062%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20categ_prajitura%20into%20subject%20domains%20and%20tipuri_produse%20into%20semesters%2C%20according%20to%20the%20agreed%20mapping.%20Use%20team-supplied%20curriculum%20values%20rather%20than%20claiming%20a%20complete%20official%20list.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20enum%20types%20exist%20and%20reject%20an%20unsupported%20value.%20Category%2Fdomain%20and%20type%2Fsemester%20are%20distinct%20concepts.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20practice%20enum%20value%20and%20explain%20where%20dropdown%20and%20server%20filtering%20consume%20it.
[roadmap-action-064]: https://github.com/infoid26/Website/issues/new?title=064.%20Create%20the%20subject%20table%20with%20all%20teacher%20data%20types%20and%20constraints&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20064%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B063%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20product%20schema%20into%20a%20subject%20schema%3A%20ID%2Fname%2Fdescription%2C%20NUMERIC%20study%20minutes%2C%20integer%20pages%20and%20chapters%2C%20semester%2Fdomain%20enums%2C%20concept-array%2C%20boolean%20introductory-material%20flag%2C%20image%20and%20addition%20timestamp.%20Preserve%20primary%20key%2C%20UNIQUE%2C%20NOT%20NULL%2C%20CHECK%20and%20DEFAULT%20roles.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20teacher%20column-type%20and%20constraint%20concepts%20are%20represented%3B%20numeric%20counts%20are%20nonnegative.%20Names%20for%20new%20fields%20are%20documented%20without%20renaming%20existing%20website%20functions.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Attempt%20one%20duplicate%20name%2C%20negative%20count%20and%20omitted%20defaulted%20value%3B%20explain%20each%20result.
[roadmap-action-065]: https://github.com/infoid26/Website/issues/new?title=065.%20Populate%20representative%20subject%20data%20and%20inspect%20SQL%20results&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20065%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-065%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60prajituri.sql%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B064%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Insert%20team-provided%20or%20clearly%20labeled%20practice%20data.%20Include%20concepts%20as%20PostgreSQL%20arrays%2C%20true%2Ffalse%2C%20decimal%20minutes%2C%20defaults%20and%20image%20filenames.%20Use%20samples%20with%20equal%20primary%20numeric%20values%2C%20different%20names%20and%20values%20on%20filter%20boundaries.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Data%20covers%20the%20later%20sorting%2Ffiltering%20cases%20without%20being%20presented%20as%20verified%20curriculum%20or%20study%20advice.%20UTF-8%20Romanian%20text%20and%20filenames%20survive%20import.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20practice%20row%20and%20explain%20array%2C%20boolean%2C%20NULL%20and%20default%20values.
[roadmap-action-066]: https://github.com/infoid26/Website/issues/new?title=066.%20Connect%20Node%20to%20PostgreSQL%20with%20pg.Client&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20066%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-066%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B065%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-065%29%2C%20%5B043%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-043%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Install%20pg%2C%20configure%20pg.Client%20with%20our%20database%20parameters%20and%20connect.%20Run%20a%20small%20query%20to%20inspect%20the%20callback%2C%20errors%20and%20rows%20before%20building%20routes.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20Node%20process%20reads%20the%20study%20database%3B%20a%20connection%20failure%20is%20identified%20separately%20from%20a%20rendering%20failure.%20Explain%20the%20pg.Client%20role%20used%20by%20the%20teacher.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20a%20connection%20parameter%20in%20a%20practice%20copy%20and%20read%20the%20resulting%20error.
[roadmap-action-067]: https://github.com/infoid26/Website/issues/new?title=067.%20Read%20enum%20values%20to%20populate%20catalog%20options&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20067%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-067%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B066%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-066%29%2C%20%5B063%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-063%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Study%20enum_range%2C%20unnest%20and%20the%20query%20result%20field.%20Read%20the%20subject-domain%20enum%20and%20pass%20its%20rows%20to%20the%20catalog%20page%20as%20dropdown%20options.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20dropdown%20options%20come%20from%20PostgreSQL%20rather%20than%20a%20second%20manually%20maintained%20list.%20The%20callback%20result%20shape%20is%20understood.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20a%20domain%20in%20the%20practice%20database%20and%20inspect%20the%20corresponding%20option.
[roadmap-action-068]: https://github.com/infoid26/Website/issues/new?title=068.%20Render%20the%20subject%20catalog%20from%20database%20rows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20068%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B067%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-067%29%2C%20%5B047%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-047%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20%2Fproduse%20mechanism%20into%20our%20subject%20catalog%20route%20and%20page.%20Query%20the%20subjects%2C%20iterate%20through%20rows%20in%20EJS%2C%20and%20show%20name%2C%20study%20minutes%2C%20pages%2C%20chapters%2C%20domain%2C%20image%20and%20stable%20ID-based%20links.%20Handle%20errors%20from%20both%20the%20enum%20query%20and%20the%20catalog%20query%20using%20the%20existing%20error%20renderer.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20a%20database%20row%20changes%20the%20rendered%20catalog%3B%20the%20homepage%20overview%20remains%20a%20separate%20short%20overview%20as%20in%20the%20teacher%27s%20site.%20Literal%20values%20use%20escaped%20output%20where%20appropriate.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Trace%20one%20field%20from%20SQL%20to%20rez.rows%20to%20an%20EJS%20span.
[roadmap-action-069]: https://github.com/infoid26/Website/issues/new?title=069.%20Filter%20catalog%20routes%20by%20semester%20query%20parameters&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20069%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-069%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20req.query.tip%20into%20a%20semester%20query%20parameter%20and%20add%20corresponding%20catalog%20submenu%20destinations.%20Keep%20full-catalog%20and%20semester-specific%20routes%20using%20the%20same%20page.%20Learn%20a%20parameterized%20WHERE%20query%20for%20the%20supplied%20value.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20full%20catalog%20and%20semester-filtered%20catalog%20return%20the%20expected%20rows%3B%20the%20browser%27s%20later%20filters%20operate%20on%20those%20returned%20rows.%20Do%20not%20concatenate%20request%20text%20into%20SQL.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Compare%20a%20URL%20query%20parameter%20with%20a%20browser-only%20dropdown%20filter.
[roadmap-action-070]: https://github.com/infoid26/Website/issues/new?title=070.%20Render%20a%20subject%20detail%20route%20using%20a%20path%20parameter&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20070%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-070%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60index.js%60%3B%20%60views%2Fpagini%2Fprodus.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29%2C%20%5B057%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-057%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20%2Fprodus%2F%3Aid%20into%20the%20subject%20detail%20route.%20Read%20req.params%2C%20query%20one%20row%20using%20a%20parameter%20value%2C%20inspect%20rowCount%20and%20render%20all%20detail%20fields%2C%20including%20concept%20array%2C%20boolean%20and%20timestamp.%20Validate%20the%20requested%20ID%20before%20querying%20and%20reuse%20the%20database%20error%20case%20for%20failed%20queries.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20name%20and%20image%20links%20open%20the%20correct%20subject.%20An%20absent%20ID%20returns%20the%20existing%20404%20error%20page%3B%20query%20errors%20use%20the%20existing%20database%20error%20definition.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20requested%20ID%20and%20explain%20req.params%20versus%20req.query.
[roadmap-action-071]: https://github.com/infoid26/Website/issues/new?title=071.%20Style%20catalog%20cards%20and%20selection%20controls&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20071%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fproduse.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20teacher%27s%20two-column%20product%20grid%2C%20rounded%2Fclipped%20cards%2C%20heading%20color%2C%20image%20border%2C%20flex%20information%20row%20and%20positioned%20selection%20label%20to%20the%20subject%20cards.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Each%20teacher%20styling%20mechanism%20appears%20on%20the%20corresponding%20existing%20catalog%20element%3B%20page-specific%20CSS%20does%20not%20unintentionally%20restyle%20the%20homepage.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20info%20row%27s%20flex%20sizing%20and%20the%20selection%20label%27s%20absolute%20offset.
[roadmap-action-072]: https://github.com/infoid26/Website/issues/new?title=072.%20Style%20the%20subject%20detail%20page%20and%20alternating%20rows&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20072%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-072%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20PostgreSQL%20and%20catalog.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fprodus.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B070%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-070%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20centered%20limited-width%20detail%20article%2C%20name%2Fvalue%20font%20weights%2C%20nth-of-type%20odd%2Feven%20backgrounds%2C%20image%20sizing%20and%20the%20700px%20width%20rule.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20All%20subject%20fields%20are%20readable%20and%20the%20alternating%20row%20mechanism%20matches%20the%20teacher%27s%20detail%20example.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Add%20one%20paragraph%20in%20a%20practice%20copy%20and%20predict%20how%20the%20alternating%20colors%20shift.
[roadmap-action-073]: https://github.com/infoid26/Website/issues/new?title=073.%20Build%20the%20catalog%20filter%20controls%20without%20filtering%20logic%20yet&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20073%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-073%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20labeled%20name%20input%2C%20grouped%20radio%20inputs%20for%20page-count%20intervals%20plus%20All%2C%20a%20minimum-study-minutes%20range%20with%20displayed%20value%2C%20domain%20select%2C%20filter%2Freset%20buttons%20and%20ascending%2Fdescending%20sort%20buttons.%20Use%20the%20teacher%27s%20structure.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Controls%20render%20with%20documented%20IDs%20and%20correct%20radio%20grouping%3B%20they%20do%20not%20pretend%20to%20work%20before%20later%20tasks.%20Bounds%20use%20confirmed%20data%20or%20marked%20practice%20fixtures.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Explain%20input.value%2C%20checked%2C%20shared%20name%2C%20min%2Fmax%20and%20the%20All%20options.
[roadmap-action-074]: https://github.com/infoid26/Website/issues/new?title=074.%20Display%20the%20range%20value%20when%20it%20changes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20074%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-074%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B073%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-073%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Add%20the%20catalog%20page%20script%20and%20a%20change%20handler%20that%20updates%20the%20adjacent%20range-value%20span.%20Learn%20function%20callbacks%2C%20this%20and%20template%20literals%20on%20this%20small%20feature.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Changing%20the%20range%20shows%20its%20value%3B%20the%20script%20loads%20only%20where%20its%20required%20controls%20exist.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20the%20displayed%20label%20formatting%20and%20explain%20this.value.
[roadmap-action-075]: https://github.com/infoid26/Website/issues/new?title=075.%20Filter%20subject%20names%20by%20normalized%20prefix&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20075%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-075%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B074%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-074%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Read%20the%20name%20input%20using%20value%2C%20trim%20and%20toLowerCase%3B%20loop%20through%20the%20card%20collection%20and%20compare%20normalized%20names%20with%20startsWith.%20Show%2Fhide%20the%20cards.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Empty%20input%20shows%20all%20current%20catalog%20rows%3B%20mixed%20case%20and%20leading%2Ftrailing%20spaces%20behave%20as%20in%20the%20teacher%27s%20prefix%20filter.%20This%20catalog%20filter%20does%20not%20add%20a%20search%20feature%20to%20the%20homepage%20FAQ.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Replace%20startsWith%20with%20includes%20in%20a%20practice%20copy%20and%20explain%20the%20difference.
[roadmap-action-076]: https://github.com/infoid26/Website/issues/new?title=076.%20Read%20radio%20intervals%20and%20filter%20numeric%20page%20counts&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20076%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-076%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B075%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-075%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20getElementsByName%2C%20checked%2C%20split%2C%20destructuring%20or%20equivalent%20array%20access%2C%20parseInt%20and%20a%20loop%20with%20break%20to%20read%20the%20selected%20interval.%20Apply%20lower-inclusive%2C%20upper-exclusive%20page%20ranges%20and%20the%20All%20option.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Boundary%20values%20are%20handled%20explicitly%20and%20match%20the%20teacher%27s%20interval%20mechanism.%20Each%20condition%27s%20result%20can%20be%20explained%20before%20combining%20filters.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Test%20values%20exactly%20at%20both%20boundaries%20and%20change%20one%20range.
[roadmap-action-077]: https://github.com/infoid26/Website/issues/new?title=077.%20Combine%20the%20minimum-minute%20and%20domain%20filters%20with%20the%20other%20conditions&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20077%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-077%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B076%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-076%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Parse%20study%20minutes%20with%20parseFloat%2C%20compare%20against%20the%20range%20minimum%2C%20read%20the%20selected%20domain%2C%20and%20combine%20name%2Fpage%2Fminute%2Fdomain%20predicates%20using%20logical%20AND.%20Study%20the%20active%20%3E%3D%20comparison%20versus%20the%20alternate%20strict%20%3E%20comparison.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Only%20subjects%20matching%20every%20chosen%20condition%20appear.%20The%20chosen%20boundary%20behavior%20is%20documented%20and%20follows%20the%20active%20teacher%20version%3B%20decimals%20are%20retained.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Use%20a%20value%20equal%20to%20the%20threshold%20and%20explain%20why%20%3E%3D%20differs%20from%20%3E.
[roadmap-action-078]: https://github.com/infoid26/Website/issues/new?title=078.%20Reset%20all%20filter%20controls%20and%20restore%20catalog%20visibility&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20078%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-078%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B077%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-077%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Implement%20the%20reset%20button.%20Compare%20the%20active%20script%27s%20partial%20reset%20with%20the%20alternate%20script%27s%20complete%20reset%20of%20text%2C%20range%2C%20range%20label%2C%20domain%20and%20radios%3B%20restore%20all%20current%20catalog%20cards.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Reset%20restores%20the%20complete%20documented%20initial%20state%20without%20discarding%20saved%20subject%20selections.%20The%20difference%20between%20both%20teacher%20versions%20is%20explained.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Leave%20a%20domain%20selected%20in%20a%20practice%20reset%20and%20demonstrate%20the%20inconsistent%20next%20filter.
[roadmap-action-079]: https://github.com/infoid26/Website/issues/new?title=079.%20Sort%20cards%20by%20study%20minutes%20and%20then%20by%20subject%20name&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20079%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-079%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B077%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-077%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Convert%20the%20card%20collection%20using%20Array.from%2C%20sort%20with%20a%20comparator%2C%20use%20the%20primary%20numeric%20difference%20and%20localeCompare%20for%20ties%2C%20multiply%20by%20direction%2C%20and%20reorder%20existing%20nodes%20with%20appendChild.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Ascending%20and%20descending%20order%20are%20correct%20including%20equal-minute%20names%20and%20decimal%20values.%20Hidden%20cards%20retain%20their%20filtering%20state%3B%20no%20duplicated%20nodes%20are%20created.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Reverse%20the%20direction%20and%20explain%20why%20the%20alternate%20version%27s%20parseInt%20can%20lose%20decimal%20precision.
[roadmap-action-080]: https://github.com/infoid26/Website/issues/new?title=080.%20Show%20a%20temporary%20total%20through%20the%20Alt%2BC%20shortcut&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20080%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-080%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B079%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-079%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Read%20keyboard%20event%20key%2FaltKey%2C%20sum%20study%20minutes%20of%20visible%20cards%2C%20create%20one%20result%20paragraph%2C%20insert%20it%20and%20remove%20it%20after%202000ms.%20Compare%20inline%20display%20checks%20with%20the%20alternate%20getComputedStyle%20approach.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20total%20represents%20visible%20subjects%3B%20repeated%20shortcut%20presses%20do%20not%20add%20duplicate%20result%20nodes.%20Browser%2FOS%20interception%20of%20shortcuts%20is%20distinguished%20from%20script%20behavior.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Filter%20the%20cards%2C%20calculate%20the%20expected%20total%2C%20and%20change%20the%20timeout.
[roadmap-action-081]: https://github.com/infoid26/Website/issues/new?title=081.%20Persist%20selected%20subject%20IDs%20and%20restore%20their%20checkboxes&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20081%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-081%0A%0A%2A%2AType%3A%2A%2A%20Website%20task.%20%2A%2AStage%3A%2A%2A%20Catalog%20JavaScript.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse-cos.js%60%3B%20%60views%2Fpagini%2Fproduse.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B068%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-068%29%2C%20%5B071%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-071%29%2C%20%5B078%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-078%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Adapt%20the%20teacher%27s%20virtual%20basket%20into%20selected%20subjects.%20Store%20a%20comma-separated%20ID%20list%20in%20localStorage%3B%20restore%20boxes%20using%20querySelector%2C%20and%20use%20onchange%2C%20push%2FindexOf%2Fsplice%20and%20join%20to%20add%2Fremove%20IDs.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Selections%20survive%20reload%20and%20semester-filtered%20navigation%3B%20IDs%20not%20on%20the%20current%20page%20do%20not%20crash%20restoration.%20This%20is%20a%20saved%20selection%2C%20with%20no%20invented%20cart%20page%20or%20checkout.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Select%20two%20IDs%2C%20remove%20one%20and%20explain%20the%20exact%20stored%20string.
[roadmap-action-082]: https://github.com/infoid26/Website/issues/new?title=082.%20Compare%20event%20registration%20and%20inspect%20DOM%20mutations%20in%20both%20catalog%20scripts&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20082%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-082%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20Study-only%20source%20files.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjs%2Fproduse.js%60%3B%20%60resurse%2Fjs%2Fproduse-cos.js%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B080%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-080%29%2C%20%5B081%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-081%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20In%20an%20isolated%20practice%20copy%20compare%20window.onload%20assignment%20with%20addEventListener%28%27load%27%29%2C%20plus%20DOMContentLoaded%20used%20by%20the%20theme%20code.%20Study%20the%20active%20script%27s%20demonstration%20that%20replaces%20the%20page%20title%20using%20innerHTML%2C%20rather%20than%20publishing%20that%20replacement%20on%20our%20site.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20can%20explain%20handler%20replacement%2C%20coexistence%20and%20the%20difference%20between%20HTML%20markup%20and%20text.%20Demo%20globals%20a%2Fb%20and%20title%20replacement%20are%20recognized%20as%20demonstrations.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Register%20two%20onload%20assignments%2C%20then%20two%20listeners%2C%20and%20describe%20the%20result.
[roadmap-action-083]: https://github.com/infoid26/Website/issues/new?title=083.%20Study%20the%20unconnected%20calendar%20stylesheet%20with%20a%20small%20isolated%20fixture&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20083%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-083%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20Study-only%20source%20files.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Fcss%2Fcalendar.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B020%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-020%29%2C%20%5B024%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-024%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Use%20a%20practice%20fixture%20to%20understand%20the%20seven-column%20grid%2C%20nth-child%28n%2B8%29%2C%20.zi%2F.eveniment%20class%20combinations%20and%20container%20width.%20The%20stylesheet%20is%20imported%20by%20general.css%20but%20no%20calendar%20markup%20or%20calendar%20behavior%20exists%20in%20the%20active%20pages.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20CSS%20rules%20are%20explained%20and%20exercised%20without%20adding%20a%20calendar%20feature%20to%20the%20class%20website.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20the%20first%20seven%20header%20cells%20and%20explain%20how%20the%20n%2B8%20selector%20changes%20its%20targets.
[roadmap-action-084]: https://github.com/infoid26/Website/issues/new?title=084.%20Compare%20alternate%20layouts%20and%20the%20delayed%20heading%20animation&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20084%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-084%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20Study-only%20source%20files.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fgeneral-v.css%60%3B%20%60resurse%2Flectiile_urmatoare%2Fcss%2Fgeneral1000-v.css%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B022%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-022%29%2C%20%5B028%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-028%29%2C%20%5B031%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-031%29%2C%20%5B032%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-032%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Compare%20the%20alternate%20grid%20maps%2C%20spacing%20variables%2C%20Roman%20row%20counter%2C%20circular%20back-to-top%20style%20and%20row-reversed%20iframe%20layout%20with%20active%20CSS.%20In%20a%20practice%20copy%20exercise%20the%20heading%20animation%27s%20delay%2C%20fill-mode%2C%20translateX%20and%20opacity.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20Both%20variants%27%20unique%20mechanisms%20are%20understood%20without%20installing%20a%20second%20homepage%20or%20duplicate%20navigation.%20Only%20the%20practice%20fixture%20uses%20the%20alternate%20variant.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Change%20animation-delay%20and%20fill-mode%3B%20predict%20the%20heading%20before%20and%20after%20the%20animation.
[roadmap-action-085]: https://github.com/infoid26/Website/issues/new?title=085.%20Study%20the%20unused%20ingredient%20JSON%20as%20grouped%20and%20indexed%20concept%20data&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20085%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-085%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20Study-only%20source%20files.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60resurse%2Flectiile_urmatoare%2Fjson%2Fingrediente.json%60%3B%20%60resurse%2Flectiile_urmatoare%2Fjson%2Fanunturi.json%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B059%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-059%29%2C%20%5B064%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20Analyze%20the%20ingredient%20group%27s%20arrays%20and%20ingredient-name%20dictionary%20with%20quantity%2Funit%2Fcalories.%20In%20a%20practice%20copy%20map%20these%20structures%20to%20concept%20groups%20and%20per-concept%20properties%20without%20creating%20a%20new%20study%20calculator.%20Note%20that%20anunturi.json%20is%20empty.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20distinguishes%20arrays%2C%20nested%20objects%2C%20keyed%20lookup%20and%20numeric%20properties.%20No%20behavior%20is%20claimed%20for%20files%20that%20no%20route%20or%20script%20reads.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Retrieve%20one%20dictionary%20entry%20through%20a%20group%20member%27s%20name%20and%20modify%20one%20nested%20value.
[roadmap-action-086]: https://github.com/infoid26/Website/issues/new?title=086.%20Study%20the%20supplied%20user%20and%20access-log%20database%20schema&body=Roadmap%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fissues%2F34%20%28task%20086%29%0A%0ASource%3A%20https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-086%0A%0A%2A%2AType%3A%2A%2A%20Study%20exercise.%20%2A%2AStage%3A%2A%2A%20Study-only%20source%20files.%0A%0A%2A%2ATeacher%20reference%3A%2A%2A%20%60utilizatori.sql%60%3B%20%60index.js%60%3B%20%60views%2Ffragmente%2Fheader.ejs%60.%0A%0A%2A%2APrerequisites%3A%2A%2A%20%5B064%5D%28https%3A%2F%2Fgithub.com%2Finfoid26%2FWebsite%2Fwiki%2FTehnici-Web-INFO-ID-2026%23issue-064%29.%0A%0A%2A%2ASteps%2A%2A%0A%0A1.%20Open%20and%20read%20the%20referenced%20example%20and%20identify%20the%20elements%2C%20selectors%2C%20functions%20or%20data%20used%20by%20this%20task.%0A2.%20In%20a%20disposable%20study%20database%20inspect%20the%20roles%20enum%2C%20users%20table%2C%20serial%20IDs%2C%20required%20values%2C%20unique%20username%2C%20defaults%20and%20access-log%20foreign%20key%20with%20nullable%20user_id.%20Do%20not%20add%20login%2C%20registration%2C%20email%20confirmation%20or%20tracking%20routes%3A%20the%20archive%20has%20no%20such%20implementations.%0A3.%20Check%20the%20acceptance%20criteria%20below%20and%20record%20the%20result%20in%20the%20PR%20or%20study%20notes.%0A%0A%2A%2AAcceptance%20criteria%2A%2A%0A%0A-%20%5B%20%5D%20The%20learner%20explains%20the%20schema%20and%20relationship%3B%20menu%20placeholders%2C%20uploaded-image%20folders%20and%20MongoDB%20null%20fields%20are%20not%20presented%20as%20implemented%20features.%0A-%20%5B%20%5D%20Explain%20the%20changed%20source%20and%20complete%20the%20practice%20modification%20below%20without%20simply%20copying%20a%20finished%20solution.%0A%0A%2A%2APractice%20modification%20in%20the%20teacher%27s%20project%3A%2A%2A%20Attempt%20an%20access%20row%20with%20a%20nonexistent%20user%20ID%20and%20explain%20the%20foreign-key%20failure.
<!-- roadmap-action-links:end -->
