# INFO ID 2026 — Complete learning issue roadmap



Verified on 2026-10-13 against the supplied exemplu_cofetarie_19_oct archive and [Website main](https://github.com/infoid26/Website).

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

The user confirmed the subject/concept/numeric/domain/semester mapping. The boolean is a proposed equivalent of the existing database field; it adds no new flow. Real subjects, concepts, semesters, chapter/page counts, estimated minutes, notices, contact information, images and videos must be provided or verified by the team. Mark practice data clearly. No unverified curriculum or official announcements are supplied here.

## How to use the roadmap

1. Read the source linked in each issue before changing our site. Dependencies refer to roadmap IDs.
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

- [001. Organize static assets under the teacher's resource folders](#issue-001)
- [002. Make the main logo link to the homepage](#issue-002)
- [003. Build the welcome section using semantic headings](#issue-003)
- [004. Build the class activities section with articles and text semantics](#issue-004)
- [005. Add a subject overview with nested sections and lists](#issue-005)
- [006. Represent the class schedule as an HTML table](#issue-006)
- [007. Add dated class announcements with time elements](#issue-007)
- [008. Move the existing FAQ into the homepage, matching the teacher's structure](#issue-008)
- [009. Add presentation figures and a static gallery](#issue-009)
- [010. Use picture and source for responsive presentation images](#issue-010)
- [011. Add the local video example with alternate formats](#issue-011)
- [012. Add bilingual timed video captions](#issue-012)
- [013. Switch embedded study videos through a named iframe](#issue-013)
- [014. Extend footer links with address and downloadable content](#issue-014)
- [015. Complete the favicon family and web manifest](#issue-015)

### CSS

- [016. Separate shared, page-specific and responsive CSS](#issue-016)
- [017. Introduce theme variables, root units and the box model](#issue-017)
- [018. Load external fonts and icon styles](#issue-018)
- [019. Layer a fixed background image and a gradient](#issue-019)
- [020. Build the desktop homepage grid with named areas](#issue-020)
- [021. Adapt the homepage grid at the medium breakpoint](#issue-021)
- [022. Adapt the layout at the small breakpoint](#issue-022)
- [023. Style sections with border images, rounded corners and shadows](#issue-023)
- [024. Style announcement dates with attribute and sibling selectors](#issue-024)
- [025. Reproduce the floated presentation and gradient masks](#issue-025)
- [026. Build the decorative separator with multiple repeating images](#issue-026)
- [027. Adapt the existing desktop menu to the teacher's sizing variables](#issue-027)
- [028. Animate submenu opening with keyframes](#issue-028)
- [029. Switch menu labels to icons at medium widths](#issue-029)
- [030. Add the CSS-only hamburger menu for small screens](#issue-030)
- [031. Add the fixed back-to-top control and CSS triangle](#issue-031)
- [032. Style the named iframe tabs using flex and gradients](#issue-032)
- [033. Style the static gallery with grid and CSS counters](#issue-033)
- [034. Style the homepage FAQ with the teacher's counters and open-state indicator](#issue-034)
- [035. Style the schedule and generate row codes with counters](#issue-035)
- [036. Build the decorated video composition with positioning and transforms](#issue-036)
- [037. Style video captions with cue selectors](#issue-037)

### Browser JavaScript

- [038. Switch light and dark themes through a button event](#issue-038)
- [039. Persist and restore the theme with localStorage](#issue-039)
- [040. Implement the teacher's cookie helper functions](#issue-040)
- [041. Add the school-project banner and remember acceptance](#issue-041)

### Node and EJS

- [042. Create the Node package and understand dependency installation](#issue-042)
- [043. Run an Express server and serve existing static resources](#issue-043)
- [044. Use server paths, global configuration and startup folders](#issue-044)
- [045. Render the homepage with EJS instead of serving its HTML file](#issue-045)
- [046. Extract the shared head fragment](#issue-046)
- [047. Extract shared navigation, header and footer fragments](#issue-047)
- [048. Pass locals to a simple secondary page](#issue-048)
- [049. Add homepage aliases and the generic EJS page route](#issue-049)

### SCSS and Bootstrap

- [050. Compile a SCSS file to CSS through Node](#issue-050)
- [051. Back up existing CSS before recompiling](#issue-051)
- [052. Compile SCSS at startup and watch for file changes](#issue-052)
- [053. Express the existing menu styles with SCSS nesting](#issue-053)
- [054. Study SCSS placeholders and extend in the small example](#issue-054)
- [055. Customize Bootstrap through Sass and serve its distribution](#issue-055)

### Errors

- [056. Load the teacher's error definitions from JSON](#issue-056)
- [057. Render reusable error pages with fallback and optional overrides](#issue-057)
- [058. Handle invalid template requests and missing pages](#issue-058)

### Gallery JSON and images

- [059. Load gallery metadata into server memory](#issue-059)
- [060. Generate gallery thumbnails with Sharp](#issue-060)
- [061. Render gallery pictures from JSON and filter them by month](#issue-061)

### PostgreSQL and catalog

- [062. Create the PostgreSQL database and application role](#issue-062)
- [063. Define subject domains and semesters as PostgreSQL enums](#issue-063)
- [064. Create the subject table with all teacher data types and constraints](#issue-064)
- [065. Populate representative subject data and inspect SQL results](#issue-065)
- [066. Connect Node to PostgreSQL with pg.Client](#issue-066)
- [067. Read enum values to populate catalog options](#issue-067)
- [068. Render the subject catalog from database rows](#issue-068)
- [069. Filter catalog routes by semester query parameters](#issue-069)
- [070. Render a subject detail route using a path parameter](#issue-070)
- [071. Style catalog cards and selection controls](#issue-071)
- [072. Style the subject detail page and alternating rows](#issue-072)

### Catalog JavaScript

- [073. Build the catalog filter controls without filtering logic yet](#issue-073)
- [074. Display the range value when it changes](#issue-074)
- [075. Filter subject names by normalized prefix](#issue-075)
- [076. Read radio intervals and filter numeric page counts](#issue-076)
- [077. Combine the minimum-minute and domain filters with the other conditions](#issue-077)
- [078. Reset all filter controls and restore catalog visibility](#issue-078)
- [079. Sort cards by study minutes and then by subject name](#issue-079)
- [080. Show a temporary total through the Alt+C shortcut](#issue-080)
- [081. Persist selected subject IDs and restore their checkboxes](#issue-081)

### Study-only source files

- [082. Compare event registration and inspect DOM mutations in both catalog scripts](#issue-082)
- [083. Study the unconnected calendar stylesheet with a small isolated fixture](#issue-083)
- [084. Compare alternate layouts and the delayed heading animation](#issue-084)
- [085. Study the unused ingredient JSON as grouped and indexed concept data](#issue-085)
- [086. Study the supplied user and access-log database schema](#issue-086)

## Copyable issue drafts

Each numbered section below is one issue. Copy its title and body into GitHub. The horizontal rule marks the end of that issue.

<a id="issue-001"></a>

### 001. Organize static assets under the teacher's resource folders

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>).

**Prerequisites:** Current main-branch website.

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move our existing CSS, JavaScript and images into resurse/css, resurse/js and resurse/imagini. Update their references in index.html and faq.html. Keep existing variable and function names.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both existing pages retain their appearance and behavior; all moved assets load. Do not copy node_modules, backup, encoded file-URL folders or generated outputs.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one relative asset path, inspect the failed request, then restore it.

---

<a id="issue-002"></a>

### 002. Make the main logo link to the homepage

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Wrap the existing main logo in a homepage anchor in the site header. This is the user's explicit addition; the teacher's header does not implement a clickable logo.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The logo links to the homepage; once secondary pages exist, clicking it there returns to the homepage. After EJS migration, the shared header owns this link.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain the difference between href, src and alt; change the destination and restore it.

---

<a id="issue-003"></a>

### 003. Build the welcome section using semantic headings

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Replace the homepage construction placeholder with one welcome section, using hgroup, h2, a subtitle and introductory paragraphs. Retain the existing page h1.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The heading hierarchy follows the teacher's welcome example and the content describes our class without fabricated institutional claims.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the subtitle and explain the role of h1, h2, hgroup and p.

---

<a id="issue-004"></a>

### 004. Build the class activities section with articles and text semantics

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's promotions articles into class study activities or opportunities supplied by the team. Use article, h3, ordered lists, b/strong, i with lang, abbr with title, and s/ins only where their meaning is justified.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each article has a heading; a genuine correction can demonstrate s/ins. No invented dates, discounts, scholarships or official facts are published.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain the semantic differences between b/strong and s/ins; modify one list and abbreviation.

---

<a id="issue-005"></a>

### 005. Add a subject overview with nested sections and lists

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the homepage product overview into a short overview of subjects and concepts. Use nested sections, h3 and unordered lists. This is an overview, distinct from the later full database catalog, as in the teacher's homepage and products page.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The overview groups team-confirmed content and does not duplicate the complete catalog or the FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a concept to one subject list and explain nested headings.

---

<a id="issue-006"></a>

### 006. Represent the class schedule as an HTML table

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's thead/tbody, th/td, br and rowspan structure to show a team-confirmed class schedule. Keep the existing PDF link. Choose merged cells that reflect the real schedule.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The table is readable before styling, row spans align correctly, and schedule entries are supplied or verified by the team.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a rowspan and repair the resulting row alignment.

---

<a id="issue-007"></a>

### 007. Add dated class announcements with time elements

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the announcements section into class notices. Use time with machine-readable datetime, strong and adjacent span elements as in the example.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Dates and notice text come from the team; the markup supports the teacher's later date attribute selectors.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a datetime independently of visible text and explain why both must agree.

---

<a id="issue-008"></a>

### 008. Move the existing FAQ into the homepage, matching the teacher's structure

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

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

### 009. Add presentation figures and a static gallery

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use figure, img and figcaption for presentation images and one static gallery. The teacher has three explicitly placed figures plus a fourth unassigned figure in the current version; study that distinction. Use supplied class-related images.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each meaningful image has suitable alt text and a caption. The presentation and gallery reuse images only when intentional; no second gallery page is created.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a caption and explain why the fourth figure does not have a named grid area.

---

<a id="issue-010"></a>

### 010. Use picture and source for responsive presentation images

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [009](#issue-009).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create suitable versions of one supplied presentation image. Add picture with ordered source elements and the teacher's 700px and 1200px media conditions, followed by an img fallback.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Narrow, medium and wide viewports select the expected source; fallback alt text remains meaningful.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Swap source order, observe which rule wins, then restore it.

---

<a id="issue-011"></a>

### 011. Add the local video example with alternate formats

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use a team-supplied presentation or study clip to reproduce video, multiple source formats, playsinline, autoplay, loop and muted. Keep the markup separate from the later video decoration styles.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Available formats load; the muted loop behaves as intended in a browser that permits autoplay. The media type matches the actual file format.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain why muted matters for autoplay and change loop behavior.

---

<a id="issue-012"></a>

### 012. Add bilingual timed video captions

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [resurse/video/tracks/captions-ciocolata.vtt](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/video/tracks/captions-ciocolata.vtt>); [resurse/video/tracks/captions-ciocolata-en.vtt](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/video/tracks/captions-ciocolata-en.vtt>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [011](#issue-011).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Write Romanian and English WebVTT captions for the chosen clip and connect them through track, kind, srclang, label and default. Study the embedded caption data URLs in the teacher's EJS page as an alternate representation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both tracks have valid timings and can be enabled during a temporary controls-enabled browser check. Avoid copying the teacher's image/png MIME label for WebVTT data.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move one cue boundary and explain the relationship between track and a VTT file.

---

<a id="issue-013"></a>

### 013. Switch embedded study videos through a named iframe

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [003](#issue-003).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the recipe links into team-selected study video links. Use one iframe with a name and multiple anchors whose target matches it; preserve the teacher's mechanism without JavaScript.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each link changes the same embedded player; no extra video page or player is added.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change an anchor target and explain why it no longer updates the iframe.

---

<a id="issue-014"></a>

### 014. Extend footer links with address and downloadable content

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>); [views/fragmente/footer.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/footer.ejs>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Retain our existing community links and copyright. Add a legitimate contact address/mailto or tel link where the team supplies one, and a same-origin download example using our existing schedule or an approved asset. Study the teacher's character entities.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The footer uses address appropriately; download has a meaningful filename; no fictitious email or phone is published. Correct tel syntax rather than copying the teacher's bare phone href.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the download filename; explain mailto, tel, download, &lt; and &copy;.

---

<a id="issue-015"></a>

### 015. Complete the favicon family and web manifest

**Type:** Website task. **Stage:** HTML.

**Teacher reference:** [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>); [resurse/imagini/favicon/site.webmanifest](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/imagini/favicon/site.webmanifest>); [exemplu-1.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/exemplu-1.html>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Extend the already completed favicon issue #12 with the teacher's PNG/SVG/ICO links, apple-touch-icon and manifest where generated formats are available. Set our site's name and matching icon paths.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Existing favicon work is reused; every declared format exists and manifest paths resolve. A manifest does not imply an offline application.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one manifest icon path and locate the resulting failed request.

---

<a id="issue-016"></a>

### 016. Separate shared, page-specific and responsive CSS

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>); [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Separate navigation, schedule, homepage FAQ, gallery and video styles following the teacher's stylesheet responsibilities. Preserve existing names where they are reused. Use CSS imports and linked responsive files as in the teacher's project; record load order before moving rules.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage, including its FAQ section, renders correctly. No stylesheet is renamed solely to match the teacher; the folder roles and CSS cascade are understood.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Disable one import and identify the affected component; explain why later rules can override earlier ones.

---

<a id="issue-017"></a>

### 017. Introduce theme variables, root units and the box model

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [016](#issue-016).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Replace repeated theme values with CSS custom properties, without gratuitously renaming existing properties. Use root font-size, rem/em, padding, margins, borders, min-width and box-sizing as illustrated by the teacher.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing one variable updates its intended components. The base text color is valid; do not copy the self-referencing --cl-text value from the source.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain inheritance and rem versus em; calculate the rendered size of one element.

---

<a id="issue-018"></a>

### 018. Load external fonts and icon styles

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>); [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's preconnect/font stylesheet and Font Awesome stylesheet mechanisms for a team-selected font and the existing navigation. Match the CSS font-family to a family actually loaded.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The font and a navigation icon appear; existing image links remain functional. No new icon library or unrelated interface is introduced.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Temporarily remove the font link and explain the fallback font.

---

<a id="issue-019"></a>

### 019. Layer a fixed background image and a gradient

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's multiple background-image layers, repeat, size, fixed attachment and translucent main background to approved class visuals.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The gradient and image are both visible and content remains readable; their layer order is explained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Reverse the background layers and change one gradient stop.

---

<a id="issue-020"></a>

### 020. Build the desktop homepage grid with named areas

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>); [index.html](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.html>).

**Prerequisites:** [008](#issue-008), [004](#issue-004), [005](#issue-005), [006](#issue-006), [007](#issue-007), [009](#issue-009), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use three columns, grid-template-areas, grid-area and gaps for our homepage sections. Place the actual FAQ section in the index-intrebari named area, as in the teacher's homepage; do not substitute a link to a separate page. Account for the fourth figure's automatic placement.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Every included section has a deliberate position; no duplicated FAQ content is added. The author can map each child to the grid.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move announcements by editing only the grid area map.

---

<a id="issue-021"></a>

### 021. Adapt the homepage grid at the medium breakpoint

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general1000.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general1000.css>); [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>).

**Prerequisites:** [020](#issue-020).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the teacher's 1000px responsive stylesheet mechanism: two columns, rearranged areas, reduced root font size and outer padding; include the circular presentation-image treatment.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] At medium width the sections rearrange without changes to their HTML; the circular image styles apply only where intended.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move the schedule row and explain why media-specific CSS wins.

---

<a id="issue-022"></a>

### 022. Adapt the layout at the small breakpoint

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general700.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general700.css>); [resurse/css/galerie-statica-500.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/galerie-statica-500.css>).

**Prerequisites:** [021](#issue-021).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's 700px block flow and 500px gallery rules, reduced root font size, and hiding of the decorated local video/iframe area at the illustrated breakpoints. Do not invent a separate mobile site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Check widths above and below 1000px, 700px and 500px, including the teacher's minimum width. The homepage FAQ participates in the same responsive page flow as the teacher's FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one breakpoint and predict which styles now apply.

---

<a id="issue-023"></a>

### 023. Style sections with border images, rounded corners and shadows

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [020](#issue-020).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply the teacher's border-image example to a suitable class section and border/radius/shadow treatment to nested overview sections. Use an approved decorative asset.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The image border, ordinary border and nested card styles can each be identified; the decoration does not create new content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace a border-image with a normal border and explain the difference.

---

<a id="issue-024"></a>

### 024. Style announcement dates with attribute and sibling selectors

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [007](#issue-007), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply datetime attribute substring selectors and adjacent-sibling selectors to selected announcement months. Use descendant and direct-child selectors where illustrated.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Only matching dates and their intended adjacent spans receive the styles. No JavaScript date filter is added.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a datetime month and explain why the neighboring span changes color.

---

<a id="issue-025"></a>

### 025. Reproduce the floated presentation and gradient masks

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [010](#issue-010), [019](#issue-019).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use float, width, nested masks, mask-repeat and mask-size for the presentation image and adjacent introduction text, following the teacher's two mask directions.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The image fades at the intended edges and surrounding text flows correctly; explain the nested wrappers.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Remove one mask, then change the float direction and restore it.

---

<a id="issue-026"></a>

### 026. Build the decorative separator with multiple repeating images

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [025](#issue-025).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt hr.prajituri with two approved images, independent background sizes, repeat-x/space and clear:both.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The separator is decorative, repeats as intended and clears the preceding floated content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one background repeat mode and explain clear:both.

---

<a id="issue-027"></a>

### 027. Adapt the existing desktop menu to the teacher's sizing variables

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/nav.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav.css>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [016](#issue-016), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reshape our existing navigation to follow the teacher's arrangement: navigation before the header, a homepage submenu with section anchors including FAQ, a secondary-page menu, and a catalog menu. Use the teacher's width/height variables, line-height, list reset and flex arrangement. Community URLs remain footer content; no separate FAQ menu destination remains.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Menu groups follow the teacher's page/section organization, the homepage FAQ link targets its section, and shared variables control sizing.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the button height and explain why line-height also matters.

---

<a id="issue-028"></a>

### 028. Animate submenu opening with keyframes

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/nav.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav.css>).

**Prerequisites:** [027](#issue-027).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add scaleY, transform-origin, opacity, animation duration and transitions from the teacher's submenu example to our existing submenus.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Opening a submenu animates from its top edge and layers correctly above page content.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change transform-origin and duration, then distinguish animation from transition.

---

<a id="issue-029"></a>

### 029. Switch menu labels to icons at medium widths

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/nav1000.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav1000.css>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [018](#issue-018), [027](#issue-027).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use separate text/icon representations and the teacher's 1000px stylesheet rules; reuse existing labels and destinations.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] At medium widths the intended icons replace text while their destination and accessible meaning remain clear.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain display:none and change the medium menu width variable.

---

<a id="issue-030"></a>

### 030. Add the CSS-only hamburger menu for small screens

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/nav700.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav700.css>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [028](#issue-028), [029](#issue-029).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use label/for, a hidden checkbox, the adjacent sibling :checked selector, absolute positioning and the teacher's scale opening animation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The hamburger opens and closes the existing menu at small widths without JavaScript. Submenus still lead to real targets.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain how label toggles the checkbox and why DOM order matters for the + selector.

---

<a id="issue-031"></a>

### 031. Add the fixed back-to-top control and CSS triangle

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>); [views/fragmente/footer.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/footer.ejs>).

**Prerequisites:** [014](#issue-014), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's top anchor, fixed placement, absolute child triangle, border geometry, pseudo-element decoration, opacity and hover effect.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The control returns to the top and stays visible while scrolling. Decorative content is implemented in CSS rather than an extra page.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the triangle borders and explain fixed versus absolute positioning.

---

<a id="issue-032"></a>

### 032. Style the named iframe tabs using flex and gradients

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>).

**Prerequisites:** [013](#issue-013), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use flex-direction, block links, rounded top corners, gradient backgrounds and hover transitions for the existing named-iframe links.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The tabs still switch the same iframe and exhibit the teacher's visual mechanisms; small-screen behavior follows the responsive issue.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change flex-direction and explain the visual order without changing HTML.

---

<a id="issue-033"></a>

### 033. Style the static gallery with grid and CSS counters

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/galerie-statica.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/galerie-statica.css>); [resurse/css/galerie-statica-500.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/galerie-statica-500.css>).

**Prerequisites:** [009](#issue-009), [022](#issue-022).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use three columns, separate gaps, counter-reset, counter-increment and upper-alpha generated caption prefixes. Study the unusual initial counter value 3 and increment 2 in the source.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Captions follow the chosen documented numbering; the gallery becomes block flow at 500px. Duplicate source media rules are understood without duplicate tasks.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Predict the first two caption prefixes; change the counter style.

---

<a id="issue-034"></a>

### 034. Style the homepage FAQ with the teacher's counters and open-state indicator

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/faq.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/faq.css>).

**Prerequisites:** [008](#issue-008), [016](#issue-016), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Style the migrated homepage details/summary section with generated numbering, the teacher's rotated image marker, details[open], custom summary marker and answer border. Scope the rules to the homepage FAQ section.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] FAQ questions exist only on the homepage. Opening a question changes its indicator and generated numbering is not duplicated by hardcoded numbers. No FAQ search, category filtering or dedicated-page layout remains.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change counter placement and explain why hidden questions may affect numbering.

---

<a id="issue-035"></a>

### 035. Style the schedule and generate row codes with counters

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/orar.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/orar.css>).

**Prerequisites:** [006](#issue-006), [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Apply border-collapse, cell borders, padding, counter reset/increment, first-child and nth-child selectors and generated row-code prefixes. Choose actual schedule grouping rather than inventing a weekday/weekend split.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The code column is generated in CSS; merged cells remain aligned. The author explains the teacher's reset at row six and changed prefix.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the reset position and predict the resulting row codes.

---

<a id="issue-036"></a>

### 036. Build the decorated video composition with positioning and transforms

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/video.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/video.css>).

**Prerequisites:** [011](#issue-011), [022](#issue-022).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reproduce the relative container, transformed decorative image, absolute centering wrapper, flex centering, clipping, rounded video and pseudo-element shadow. Use an approved class visual in place of the plate.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The same video is decorated without an extra player; its responsive hiding behavior remains consistent.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change rotateX and explain the stacking and positioning of each wrapper.

---

<a id="issue-037"></a>

### 037. Style video captions with cue selectors

**Type:** Website task. **Stage:** CSS.

**Teacher reference:** [resurse/css/video.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/video.css>).

**Prerequisites:** [012](#issue-012), [036](#issue-036).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use ::cue to style caption background, color and font size, including the teacher's 1000px media variation.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] When captions are enabled, both language tracks use the intended cue style.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change only caption text color and explain why an ordinary p selector cannot style the cues.

---

<a id="issue-038"></a>

### 038. Switch light and dark themes through a button event

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** [resurse/js/schimba_tema.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/schimba_tema.js>); [resurse/css/general.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/general.css>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [017](#issue-017).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add one theme button and a DOMContentLoaded handler. Use getElementById and classList.toggle on body.dark, starting with event handling and conditions before persistence.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The button toggles both color and background variables. One listener owns the button; it coexists with the teacher's other page scripts.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain browser versus server JavaScript; change one dark-theme variable.

---

<a id="issue-039"></a>

### 039. Persist and restore the theme with localStorage

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** [resurse/js/tema.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/tema.js>); [resurse/js/schimba_tema.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/schimba_tema.js>); [resurse/lectiile_urmatoare/js/tema.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/tema.js>).

**Prerequisites:** [038](#issue-038).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Save the dark preference using setItem/removeItem and restore it when the body exists. Compare the teacher's active split scripts with the alternate combined script, using only one implementation in our site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Theme choice survives reload and navigation. Stored strings and CSS body classes are distinguished; no duplicate click handlers are installed.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Delete the stored preference in browser tools and predict the next load.

---

<a id="issue-040"></a>

### 040. Implement the teacher's cookie helper functions

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** [resurse/js/cookies.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/cookies.js>).

**Prerequisites:** [038](#issue-038).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study and implement setCookie, getCookie and deleteCookie, using Date, UTC expiry, template literals, split, trim, startsWith and return. Keep the teacher's function names when using them.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A cookie can be created, read and expired on the same HTTP origin. Explain cookies versus localStorage and test the effective cookie path.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Create a short-lived practice cookie, retrieve it, expire it and explain each result.

---

<a id="issue-041"></a>

### 041. Add the school-project banner and remember acceptance

**Type:** Website task. **Stage:** Browser JavaScript.

**Teacher reference:** [resurse/js/cookies.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/cookies.js>); [views/fragmente/footer.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/footer.ejs>).

**Prerequisites:** [040](#issue-040), [014](#issue-014).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the teacher's project banner and acceptance button to the footer. Read acceptat_banner on load and hide the banner when accepted; preserve the example's 60000ms expiry.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The banner hides after acceptance, stays hidden on reload while the cookie remains valid, and reappears after expiry. Verify behavior across homepage and secondary-page paths.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the expiry to a short interval and explain the resulting behavior.

---

<a id="issue-042"></a>

### 042. Create the Node package and understand dependency installation

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [package.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/package.json>); [package-lock.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/package-lock.json>).

**Prerequisites:** [001](#issue-001).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create our package.json for the server stage and initially install Express and EJS. Inspect the teacher's remaining dependencies, installing them in their own later tasks. Keep node_modules excluded by the existing .gitignore.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] package.json and the lockfile are versioned; node_modules is not. The author can explain require, dependency versions and why the teacher's test script is a placeholder.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain what npm install restores from a clean checkout and why node_modules is not a source file.

---

<a id="issue-043"></a>

### 043. Run an Express server and serve existing static resources

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [042](#issue-042).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create the server entry point using require, express, path, express.static and listen. Serve the current homepage for this intermediate step and resources at /resurse. Use localhost:8080 as in the example. Add the teacher's explicit /favicon.ico route using res.sendFile.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage can be opened over HTTP and their assets load through the server. Explain that shared development uses Git branches/PRs rather than simultaneous edits to one checkout.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the port and one resource route; explain which URLs change.

---

<a id="issue-044"></a>

### 044. Use server paths, global configuration and startup folders

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [043](#issue-043).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study __dirname, __filename, process.cwd, path.join and the teacher's obGlobal object. Reproduce only directories needed by active behavior; inspect temp/temp1/poze_uploadate as preparatory folders, not upload features.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Required directories are created only when missing and paths remain valid when the working directory changes. MongoDB placeholders stay identified as unused.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Run a path demonstration from another working directory and explain __dirname versus cwd.

---

<a id="issue-045"></a>

### 045. Render the homepage with EJS instead of serving its HTML file

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [043](#issue-043).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Set view engine to ejs, move our homepage markup into views/pagini, and introduce res.render. Explain server-rendered HTML and why EJS files are not directly opened in the browser.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The HTTP homepage preserves existing content and assets; the EJS source is processed on the server.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change text in the EJS template and explain where it becomes HTML.

---

<a id="issue-046"></a>

### 046. Extract the shared head fragment

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>).

**Prerequisites:** [045](#issue-045), [015](#issue-015), [016](#issue-016).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move shared charset, viewport, favicon, CSS, font and script references into views/fragmente/head.ejs. Keep page-specific title, description and script/style needs at the appropriate page level.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The homepage includes the head fragment and keeps one correct set of required references. Asset paths are root-relative under Express.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one shared stylesheet reference and explain the include path.

---

<a id="issue-047"></a>

### 047. Extract shared navigation, header and footer fragments

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>); [views/fragmente/footer.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/footer.ejs>).

**Prerequisites:** [046](#issue-046), [002](#issue-002), [041](#issue-041).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Move the navigation followed by the header into one header fragment and the footer into one footer fragment, following the teacher's order and include mechanism. Retain current element IDs, variables and functions.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] One fragment owns the logo, menu, theme button and footer banner. A shared change no longer requires separate copies in pages.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain why <%- include(...) %> inserts markup; change one footer phrase.

---

<a id="issue-048"></a>

### 048. Pass locals to a simple secondary page

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [views/pagini/despre.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/despre.ejs>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [047](#issue-047).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's minimal despre page to learn res.render locals and include reuse. Supply a small confirmed class description or welcome value. Study <% code %>, escaped <%= value %> and raw <%- markup %>.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The supplied value appears in the page; changing the server value changes the render. Do not invent history/motivation/gallery sections just because incomplete menu anchors mention them.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Pass a string containing <b> and compare escaped and raw output without publishing untrusted HTML.

---

<a id="issue-049"></a>

### 049. Add homepage aliases and the generic EJS page route

**Type:** Website task. **Stage:** Node and EJS.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [008](#issue-008), [048](#issue-048).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Reproduce /, /index and /home aliases and the Express 5 named wildcard route after specific routes. Use the teacher's res.render callback and res.send behavior for generic page lookup.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All homepage aliases render the same page; the secondary page resolves, and FAQ remains an anchor within the homepage. The root is handled explicitly because /*pagina does not include it.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Move the wildcard before a specific route in a practice copy and explain the effect.

---

<a id="issue-050"></a>

### 050. Compile a SCSS file to CSS through Node

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [resurse/scss/exemplu.scss](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/scss/exemplu.scss>).

**Prerequisites:** [044](#issue-044).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install Sass and implement compileazaScss with optional output path, basename/extname handling, isAbsolute/path.join, sass.compile and writeFileSync. Begin with the teacher's small example.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A deliberate SCSS input generates its CSS output in resurse/css; relative and absolute paths are understood. The source map option is explained separately from writing a map file.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the output path argument and predict the output filename.

---

<a id="issue-051"></a>

### 051. Back up existing CSS before recompiling

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [backup/resurse/css/exemplu.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/backup/resurse/css/exemplu.css>).

**Prerequisites:** [050](#issue-050).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Extend the compilation function with existsSync, recursive mkdirSync and copyFileSync before replacing an existing CSS file.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The previous output is saved under backup/resurse/css. Explain that the teacher overwrites one backup file rather than keeping timestamped history.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Compile twice and compare current CSS with the single backup.

---

<a id="issue-052"></a>

### 052. Compile SCSS at startup and watch for file changes

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [051](#issue-051).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use readdirSync and extname to compile source SCSS files at startup, then fs.watch change/rename events and an existence check to recompile changed files.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A source edit produces updated CSS; deletion does not attempt to compile a missing file. Explain why a browser may still need a reload.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Rename a practice SCSS file and observe the watcher events.

---

<a id="issue-053"></a>

### 053. Express the existing menu styles with SCSS nesting

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [resurse/scss/nav1.scss](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/scss/nav1.scss>); [resurse/css/nav1.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav1.css>); [resurse/css/nav.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/nav.css>); [resurse/lectiile_urmatoare/scss/nav.scss](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/scss/nav.scss>).

**Prerequisites:** [028](#issue-028), [052](#issue-052).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Translate our existing menu rules into nested SCSS with & hover selectors, preserving selectors. Inspect the teacher's nav1.scss versus linked nav.css mismatch and deliberately choose the output the page loads.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Compiled CSS preserves the menu behavior; the page references the generated file that actually changes. Do not maintain two competing editable menu implementations.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Expand one nested selector by hand and check the compiled result.

---

<a id="issue-054"></a>

### 054. Study SCSS placeholders and extend in the small example

**Type:** Study exercise. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [resurse/scss/exemplu.scss](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/scss/exemplu.scss>); [resurse/css/exemplu.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/exemplu.css>); [resurse/scss/output.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/scss/output.css>).

**Prerequisites:** [050](#issue-050).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use the teacher's %grup-util and @extend example in an isolated practice copy. Explain reusable declarations and the generated #box rules; no arbitrary extra box is added to the class homepage.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The exercise compiles and the author can match source declarations to generated selectors. Generated duplicates and map references are recorded as outputs, not separate features.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one declaration to the placeholder and predict which rules receive it.

---

<a id="issue-055"></a>

### 055. Customize Bootstrap through Sass and serve its distribution

**Type:** Website task. **Stage:** SCSS and Bootstrap.

**Teacher reference:** [resurse/scss/customizare_bootstrap.scss](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/scss/customizare_bootstrap.scss>); [views/fragmente/head.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/head.ejs>); [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [052](#issue-052), [046](#issue-046).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install the teacher's Bootstrap dependency, expose its dist directory at /dist, compile @use with primary/secondary color overrides and load the customized CSS. Use the same single button example and script inclusion.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing the SCSS primary color affects the btn-primary example. Explain that loading Bootstrap JavaScript does not implement modals, carousels or dropdowns by itself.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change one Bootstrap color, recompile and find its effect.

---

<a id="issue-056"></a>

### 056. Load the teacher's error definitions from JSON

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** [resurse/json/erori.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/json/erori.json>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [044](#issue-044).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create error definitions with cale_baza, eroare_default and info_erori. Implement initErori using readFileSync, UTF-8 conversion, JSON.parse and image path composition.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The definitions distinguish HTTP errors 400/403/404 from application IDs 1/2/3 and a default fallback; referenced images exist.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a temporary error definition and explain why an identifier is not always an HTTP status.

---

<a id="issue-057"></a>

### 057. Render reusable error pages with fallback and optional overrides

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/pagini/eroare.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/eroare.ejs>); [resurse/css/eroare.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/eroare.css>).

**Prerequisites:** [056](#issue-056), [047](#issue-047).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Implement afisareEroare using find, optional title/text/image arguments, default fallback, the status flag and res.render. Build the teacher's two-column image/text styling and shared fragments.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Known and unknown identifiers render; supplied overrides replace defaults. Fix the malformed stylesheet link in the teacher's error template when adapting it.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Request an undefined identifier in a practice handler and predict the fallback.

---

<a id="issue-058"></a>

### 058. Handle invalid template requests and missing pages

**Type:** Website task. **Stage:** Errors.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [049](#issue-049), [057](#issue-057).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Connect the error renderer to the named wildcard: reject direct .ejs URLs with 400, resource-folder URLs with 403 and missing views with 404. Study callback errors separately from synchronous try/catch.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The teacher's defined requests display the intended error pages and statuses. Explain that the resource check is specific to these routes, not a general access-control system.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Trigger all three cases and distinguish a render callback error from a thrown exception.

---

<a id="issue-059"></a>

### 059. Load gallery metadata into server memory

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** [resurse/json/galerie.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/json/galerie.json>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [044](#issue-044), [009](#issue-009).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install Sharp for the next task and implement the JSON-loading part of initImagini. Use cale_galerie and an array of filename/description/month-list objects.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Metadata comes from one JSON file instead of repeated template values. Entries without luni remain distinguishable from entries with an array.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Remove a month list in a practice JSON file and explain optional data.

---

<a id="issue-060"></a>

### 060. Generate gallery thumbnails with Sharp

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [059](#issue-059).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Create the mediu directory when needed, split source filenames, resize to width 300 and write WebP thumbnails. Add browser-facing original and thumbnail paths to metadata.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] A thumbnail exists at the expected dimensions and format. Handle completion before relying on it; repeated server starts must not treat stale outputs as completed work.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the resize width and explain server file paths versus browser URLs.

---

<a id="issue-061"></a>

### 061. Render gallery pictures from JSON and filter them by month

**Type:** Website task. **Stage:** Gallery JSON and images.

**Teacher reference:** [views/pagini/index.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/index.ejs>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [060](#issue-060), [033](#issue-033).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Pass imagini through the homepage route; replace only the static gallery's repeated figures with an EJS loop and picture sources. Use Date.getMonth, includes and optional chaining for month availability.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The current-month entries render with a 1000px thumbnail source. Correct the teacher's ten-month lookup to support all twelve months; entries without luni follow the documented example behavior.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Test October, November and December in a practice copy; add one month to an image.

---

<a id="issue-062"></a>

### 062. Create the PostgreSQL database and application role

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [readme-bd.txt](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/readme-bd.txt>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [042](#issue-042).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install or access PostgreSQL, create a dedicated UTF-8 study database and application role using pgAdmin as demonstrated by the teacher. Understand server, database, role and connection parameters; grant the needed table/sequence privileges.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The team can connect with its own database/user values; the teacher's sample credentials are not reused. Explain that PostgreSQL is a separate process from Node, even on one machine.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the database name in a practice connection and identify the resulting failure.

---

<a id="issue-063"></a>

### 063. Define subject domains and semesters as PostgreSQL enums

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [prajituri.sql](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/prajituri.sql>).

**Prerequisites:** [062](#issue-062).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt categ_prajitura into subject domains and tipuri_produse into semesters, according to the agreed mapping. Use team-supplied curriculum values rather than claiming a complete official list.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The enum types exist and reject an unsupported value. Category/domain and type/semester are distinct concepts.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one practice enum value and explain where dropdown and server filtering consume it.

---

<a id="issue-064"></a>

### 064. Create the subject table with all teacher data types and constraints

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [prajituri.sql](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/prajituri.sql>).

**Prerequisites:** [063](#issue-063).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the product schema into a subject schema: ID/name/description, NUMERIC study minutes, integer pages and chapters, semester/domain enums, concept-array, boolean introductory-material flag, image and addition timestamp. Preserve primary key, UNIQUE, NOT NULL, CHECK and DEFAULT roles.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All teacher column-type and constraint concepts are represented; numeric counts are nonnegative. Names for new fields are documented without renaming existing website functions.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Attempt one duplicate name, negative count and omitted defaulted value; explain each result.

---

<a id="issue-065"></a>

### 065. Populate representative subject data and inspect SQL results

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [prajituri.sql](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/prajituri.sql>).

**Prerequisites:** [064](#issue-064).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Insert team-provided or clearly labeled practice data. Include concepts as PostgreSQL arrays, true/false, decimal minutes, defaults and image filenames. Use samples with equal primary numeric values, different names and values on filter boundaries.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Data covers the later sorting/filtering cases without being presented as verified curriculum or study advice. UTF-8 Romanian text and filenames survive import.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one practice row and explain array, boolean, NULL and default values.

---

<a id="issue-066"></a>

### 066. Connect Node to PostgreSQL with pg.Client

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>).

**Prerequisites:** [065](#issue-065), [043](#issue-043).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Install pg, configure pg.Client with our database parameters and connect. Run a small query to inspect the callback, errors and rows before building routes.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The Node process reads the study database; a connection failure is identified separately from a rendering failure. Explain the pg.Client role used by the teacher.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change a connection parameter in a practice copy and read the resulting error.

---

<a id="issue-067"></a>

### 067. Read enum values to populate catalog options

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/pagini/produse.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produse.ejs>).

**Prerequisites:** [066](#issue-066), [063](#issue-063).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Study enum_range, unnest and the query result field. Read the subject-domain enum and pass its rows to the catalog page as dropdown options.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The dropdown options come from PostgreSQL rather than a second manually maintained list. The callback result shape is understood.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add a domain in the practice database and inspect the corresponding option.

---

<a id="issue-068"></a>

### 068. Render the subject catalog from database rows

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/pagini/produse.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produse.ejs>).

**Prerequisites:** [067](#issue-067), [047](#issue-047).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the /produse mechanism into our subject catalog route and page. Query the subjects, iterate through rows in EJS, and show name, study minutes, pages, chapters, domain, image and stable ID-based links. Handle errors from both the enum query and the catalog query using the existing error renderer.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing a database row changes the rendered catalog; the homepage overview remains a separate short overview as in the teacher's site. Literal values use escaped output where appropriate.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Trace one field from SQL to rez.rows to an EJS span.

---

<a id="issue-069"></a>

### 069. Filter catalog routes by semester query parameters

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [068](#issue-068).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt req.query.tip into a semester query parameter and add corresponding catalog submenu destinations. Keep full-catalog and semester-specific routes using the same page. Learn a parameterized WHERE query for the supplied value.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The full catalog and semester-filtered catalog return the expected rows; the browser's later filters operate on those returned rows. Do not concatenate request text into SQL.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Compare a URL query parameter with a browser-only dropdown filter.

---

<a id="issue-070"></a>

### 070. Render a subject detail route using a path parameter

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/pagini/produs.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produs.ejs>).

**Prerequisites:** [068](#issue-068), [057](#issue-057).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt /produs/:id into the subject detail route. Read req.params, query one row using a parameter value, inspect rowCount and render all detail fields, including concept array, boolean and timestamp. Validate the requested ID before querying and reuse the database error case for failed queries.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both name and image links open the correct subject. An absent ID returns the existing 404 error page; query errors use the existing database error definition.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the requested ID and explain req.params versus req.query.

---

<a id="issue-071"></a>

### 071. Style catalog cards and selection controls

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [resurse/css/produse.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/produse.css>).

**Prerequisites:** [068](#issue-068).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's two-column product grid, rounded/clipped cards, heading color, image border, flex information row and positioned selection label to the subject cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Each teacher styling mechanism appears on the corresponding existing catalog element; page-specific CSS does not unintentionally restyle the homepage.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the info row's flex sizing and the selection label's absolute offset.

---

<a id="issue-072"></a>

### 072. Style the subject detail page and alternating rows

**Type:** Website task. **Stage:** PostgreSQL and catalog.

**Teacher reference:** [resurse/css/produs.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/produs.css>).

**Prerequisites:** [070](#issue-070).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the centered limited-width detail article, name/value font weights, nth-of-type odd/even backgrounds, image sizing and the 700px width rule.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] All subject fields are readable and the alternating row mechanism matches the teacher's detail example.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Add one paragraph in a practice copy and predict how the alternating colors shift.

---

<a id="issue-073"></a>

### 073. Build the catalog filter controls without filtering logic yet

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [views/pagini/produse.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produse.ejs>).

**Prerequisites:** [068](#issue-068).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add labeled name input, grouped radio inputs for page-count intervals plus All, a minimum-study-minutes range with displayed value, domain select, filter/reset buttons and ascending/descending sort buttons. Use the teacher's structure.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Controls render with documented IDs and correct radio grouping; they do not pretend to work before later tasks. Bounds use confirmed data or marked practice fixtures.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Explain input.value, checked, shared name, min/max and the All options.

---

<a id="issue-074"></a>

### 074. Display the range value when it changes

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [views/pagini/produse.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produse.ejs>).

**Prerequisites:** [073](#issue-073).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Add the catalog page script and a change handler that updates the adjacent range-value span. Learn function callbacks, this and template literals on this small feature.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Changing the range shows its value; the script loads only where its required controls exist.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace the displayed label formatting and explain this.value.

---

<a id="issue-075"></a>

### 075. Filter subject names by normalized prefix

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>).

**Prerequisites:** [074](#issue-074).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Read the name input using value, trim and toLowerCase; loop through the card collection and compare normalized names with startsWith. Show/hide the cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Empty input shows all current catalog rows; mixed case and leading/trailing spaces behave as in the teacher's prefix filter. This catalog filter does not add a search feature to the homepage FAQ.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Replace startsWith with includes in a practice copy and explain the difference.

---

<a id="issue-076"></a>

### 076. Read radio intervals and filter numeric page counts

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>).

**Prerequisites:** [075](#issue-075).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use getElementsByName, checked, split, destructuring or equivalent array access, parseInt and a loop with break to read the selected interval. Apply lower-inclusive, upper-exclusive page ranges and the All option.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Boundary values are handled explicitly and match the teacher's interval mechanism. Each condition's result can be explained before combining filters.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Test values exactly at both boundaries and change one range.

---

<a id="issue-077"></a>

### 077. Combine the minimum-minute and domain filters with the other conditions

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [resurse/lectiile_urmatoare/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/produse.js>).

**Prerequisites:** [076](#issue-076).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Parse study minutes with parseFloat, compare against the range minimum, read the selected domain, and combine name/page/minute/domain predicates using logical AND. Study the active >= comparison versus the alternate strict > comparison.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Only subjects matching every chosen condition appear. The chosen boundary behavior is documented and follows the active teacher version; decimals are retained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Use a value equal to the threshold and explain why >= differs from >.

---

<a id="issue-078"></a>

### 078. Reset all filter controls and restore catalog visibility

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [resurse/lectiile_urmatoare/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/produse.js>).

**Prerequisites:** [077](#issue-077).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Implement the reset button. Compare the active script's partial reset with the alternate script's complete reset of text, range, range label, domain and radios; restore all current catalog cards.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Reset restores the complete documented initial state without discarding saved subject selections. The difference between both teacher versions is explained.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Leave a domain selected in a practice reset and demonstrate the inconsistent next filter.

---

<a id="issue-079"></a>

### 079. Sort cards by study minutes and then by subject name

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [resurse/lectiile_urmatoare/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/produse.js>).

**Prerequisites:** [077](#issue-077).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Convert the card collection using Array.from, sort with a comparator, use the primary numeric difference and localeCompare for ties, multiply by direction, and reorder existing nodes with appendChild.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Ascending and descending order are correct including equal-minute names and decimal values. Hidden cards retain their filtering state; no duplicated nodes are created.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Reverse the direction and explain why the alternate version's parseInt can lose decimal precision.

---

<a id="issue-080"></a>

### 080. Show a temporary total through the Alt+C shortcut

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [resurse/lectiile_urmatoare/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/produse.js>).

**Prerequisites:** [079](#issue-079).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Read keyboard event key/altKey, sum study minutes of visible cards, create one result paragraph, insert it and remove it after 2000ms. Compare inline display checks with the alternate getComputedStyle approach.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The total represents visible subjects; repeated shortcut presses do not add duplicate result nodes. Browser/OS interception of shortcuts is distinguished from script behavior.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Filter the cards, calculate the expected total, and change the timeout.

---

<a id="issue-081"></a>

### 081. Persist selected subject IDs and restore their checkboxes

**Type:** Website task. **Stage:** Catalog JavaScript.

**Teacher reference:** [resurse/js/produse-cos.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse-cos.js>); [views/pagini/produse.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/pagini/produse.ejs>).

**Prerequisites:** [068](#issue-068), [071](#issue-071), [078](#issue-078).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Adapt the teacher's virtual basket into selected subjects. Store a comma-separated ID list in localStorage; restore boxes using querySelector, and use onchange, push/indexOf/splice and join to add/remove IDs.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Selections survive reload and semester-filtered navigation; IDs not on the current page do not crash restoration. This is a saved selection, with no invented cart page or checkout.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Select two IDs, remove one and explain the exact stored string.

---

<a id="issue-082"></a>

### 082. Compare event registration and inspect DOM mutations in both catalog scripts

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** [resurse/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse.js>); [resurse/lectiile_urmatoare/js/produse.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/js/produse.js>); [resurse/js/produse-cos.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/js/produse-cos.js>).

**Prerequisites:** [080](#issue-080), [081](#issue-081).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. In an isolated practice copy compare window.onload assignment with addEventListener('load'), plus DOMContentLoaded used by the theme code. Study the active script's demonstration that replaces the page title using innerHTML, rather than publishing that replacement on our site.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner can explain handler replacement, coexistence and the difference between HTML markup and text. Demo globals a/b and title replacement are recognized as demonstrations.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Register two onload assignments, then two listeners, and describe the result.

---

<a id="issue-083"></a>

### 083. Study the unconnected calendar stylesheet with a small isolated fixture

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** [resurse/css/calendar.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/css/calendar.css>).

**Prerequisites:** [020](#issue-020), [024](#issue-024).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Use a practice fixture to understand the seven-column grid, nth-child(n+8), .zi/.eveniment class combinations and container width. The stylesheet is imported by general.css but no calendar markup or calendar behavior exists in the active pages.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The CSS rules are explained and exercised without adding a calendar feature to the class website.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change the first seven header cells and explain how the n+8 selector changes its targets.

---

<a id="issue-084"></a>

### 084. Compare alternate layouts and the delayed heading animation

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** [resurse/lectiile_urmatoare/css/general-v.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/css/general-v.css>); [resurse/lectiile_urmatoare/css/general1000-v.css](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/css/general1000-v.css>).

**Prerequisites:** [022](#issue-022), [028](#issue-028), [031](#issue-031), [032](#issue-032).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Compare the alternate grid maps, spacing variables, Roman row counter, circular back-to-top style and row-reversed iframe layout with active CSS. In a practice copy exercise the heading animation's delay, fill-mode, translateX and opacity.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] Both variants' unique mechanisms are understood without installing a second homepage or duplicate navigation. Only the practice fixture uses the alternate variant.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Change animation-delay and fill-mode; predict the heading before and after the animation.

---

<a id="issue-085"></a>

### 085. Study the unused ingredient JSON as grouped and indexed concept data

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** [resurse/lectiile_urmatoare/json/ingrediente.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/json/ingrediente.json>); [resurse/lectiile_urmatoare/json/anunturi.json](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/resurse/lectiile_urmatoare/json/anunturi.json>).

**Prerequisites:** [059](#issue-059), [064](#issue-064).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. Analyze the ingredient group's arrays and ingredient-name dictionary with quantity/unit/calories. In a practice copy map these structures to concept groups and per-concept properties without creating a new study calculator. Note that anunturi.json is empty.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner distinguishes arrays, nested objects, keyed lookup and numeric properties. No behavior is claimed for files that no route or script reads.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Retrieve one dictionary entry through a group member's name and modify one nested value.

---

<a id="issue-086"></a>

### 086. Study the supplied user and access-log database schema

**Type:** Study exercise. **Stage:** Study-only source files.

**Teacher reference:** [utilizatori.sql](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/utilizatori.sql>); [index.js](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/index.js>); [views/fragmente/header.ejs](<C:/Users/Axi/iCloudDrive/Family/FMI/Anul1Semestru1/TechniciWebFMI/exemplu_cofetarie_ultima_varianta/exemplu_cofetarie_19_oct/views/fragmente/header.ejs>).

**Prerequisites:** [064](#issue-064).

**Steps**

1. Read the referenced example and identify the elements, selectors, functions or data used by this task.
2. In a disposable study database inspect the roles enum, users table, serial IDs, required values, unique username, defaults and access-log foreign key with nullable user_id. Do not add login, registration, email confirmation or tracking routes: the archive has no such implementations.
3. Check the acceptance criteria below and record the result in the PR or study notes.

**Acceptance criteria**

- [ ] The learner explains the schema and relationship; menu placeholders, uploaded-image folders and MongoDB null fields are not presented as implemented features.
- [ ] Explain the changed source and complete the practice modification below without simply copying a finished solution.

**Practice modification in the teacher's project:** Attempt an access row with a nonexistent user ID and explain the foreign-key failure.

---

## Technical references for necessary corrections

Parameter values from URLs should be passed separately to SQL, using [node-postgres parameterized queries](https://node-postgres.com/features/queries); this keeps the same teacher feature while correcting direct string interpolation. Template syntax is documented by [EJS](https://ejs.co/). The teacher uses Express 5.1.0; named wildcard matching and root handling are documented in the [Express 5 migration guide](https://expressjs.com/en/guide/migrating-5/). These references support implementation correctness, not additional product features.

