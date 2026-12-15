# AGENTS.md (v2)

Guidance for AI agents writing or editing OTC CatchUp summaries in `summary/sessions/NNN/content.adoc`.

This guide is based on a read of every existing summary (sessions 005 to 311) and on reviewer feedback left on summary pull requests. When this guide and an old summary disagree, follow this guide.

## 1. The Short Version

If you only read one section, read this one.

1. A summary is a **record of what was talked about**, not an explanation of the topics and not a transcript.
2. **One bullet per topic.** Put follow-ups, replies and links as sub-bullets under that topic.
3. **Collapse back-and-forth.** Never write "A said X. B said Y. Then A replied Z." Write the topic and the outcome.
4. **Do not explain concepts** the reader can look up. Name the thing, link it, and move on.
5. **No intro bullet.** No "General introductions", no "X joined for the first time and shared that...".
6. **Nothing personal.** No family members, relatives' jobs, health, money, visas, salaries, failed interviews, offers to introduce people, or anything said "just within the call".
7. **Short bullets.** Aim for 10 to 25 words. Split anything over about 40 words.
8. **Neutral words.** "discussed", not "heated debate". "expressed", not "argued".
9. **Real link labels.** Use the actual title of the page or video, with `^` at the end and no trailing `/` in the URL.

Length is not a problem by itself. A dense, technical four-hour session can be long. Length becomes a problem when it comes from transcript-style turns, added explanations, tangents, or personal detail.

## 2. Scope And Safety

-   Write only `content.adoc` unless the user asks for something else.
-   Do not read, create or edit `attendees.adoc` unless the user explicitly asks for attendee work. Do not use attendee files as style examples.
-   Do not touch other sessions' files when writing a new summary.
-   Do not invent facts, names, links, dates, durations or conclusions. If something is unclear in the source, leave it out or ask.

## 3. File Shape

```adoc
Date: DD-MM-YYYY

Duration: N hrs N mins

==== Topics Discussed

* ...

==== Projects Showcased

* ...

==== Additional Resources

* ...
```

### Header

-   `Date:` is the date of the Saturday the session started on, zero-padded: `Date: 05-09-2026`. A session that runs past midnight still uses the Saturday.
-   `Duration:` uses `hr`/`hrs` and `min`/`mins`. Use the singular only for 1. Do not zero-pad.
    -   `Duration: 1 hr 9 mins`
    -   `Duration: 2 hrs 30 mins`
    -   `Duration: 3 hrs` (when there are no extra minutes)
    -   Not `3 hours, 25 minutes`, `03 hrs 09 mins`, `7hrs` or `1 hrs`.
-   Do not guess a duration. If the source does not give one, ask the user.
-   Write `Date:` and `Duration:` once each.

### Blank lines and whitespace

-   One blank line after `Date`, after `Duration`, and after every heading.
-   One blank line before each heading after the first.
-   No blank lines between bullets.
-   No trailing spaces. End the file with a single newline.
-   No text between the header and the first heading.

### Headings

Use only these, in this order, and only when they have content:

1. `==== Topics Discussed`: always present.
2. `==== Projects Showcased`: demos and walkthroughs of things people built.
3. `==== Additional Resources`: links shared without much discussion.

Old summaries also use `Project Showcased`, `Projects Discussed`, `Show and Tell`, `Additional Links`, `Resources shared` and others. Leave them alone when editing old files, but do not introduce them in new ones. Spell headings exactly: the old typos `Topics Discusssed` and `Topics<TAB>Discussed` are not acceptable.

## 4. Bullets

```adoc
* Topic or main point.
    ** Supporting point, reply, outcome or link.
        *** Only for a short list inside a sub-point, such as a list of links or tools.
```

-   Always put a space after the marker: `** He`, not `**He`.
-   Use one indentation style per file. Four spaces is the default. Tabs are fine if the file already uses them. Never mix the two in one file.
-   Most topics need zero to three `**` sub-bullets. Use `***` only for lists. Avoid `****`.
-   Bullets are full sentences ending with a full stop. A bare resource link can skip the full stop.

### Choosing top-level bullets

A top-level bullet is a **topic**, not a chat message. Two good shapes:

**Speaker-led**, when one person brought the topic up:

```adoc
* Darshan described an idea for a Docker MCP server that would connect to the Docker daemon rather than just wrap Docker CLI commands.
```

**Topic-led**, when several people took part:

```adoc
* The group discussed the fresher job market and AI.
    ** Bhavesh Kukreja pointed out that freshers now compete with laid off experienced engineers.
    ** He also shared how he uses AI at his internship to write code and review it with sub-agents.
```

When one person makes several points on the same topic, make one parent bullet and put the points under it. Do not start three top-level bullets with the same name.

Do not merge unrelated topics just because the same person mentioned them.

### Sub-bullets

Use sub-bullets for:

-   the answer or outcome of a question
-   a notable contrasting view, in one line
-   a suggestion someone made
-   links that belong to the topic
-   a short list of tools, channels or resources

Inside sub-bullets, use a pronoun for the person named in the parent: `** He suggested...`, not `** Ayush suggested...` again.

## 5. Length And Detail

### Targets

| What                               | Target                                         |
| ---------------------------------- | ---------------------------------------------- |
| Words per bullet                   | 10 to 25, split anything over about 40         |
| Sub-bullets per topic              | 0 to 3 is normal, more only for lists of links |
| Whole summary, 1 to 2 hour session | about 150 to 350 words                         |
| Whole summary, 3 to 6 hour session | about 300 to 700 words                         |

These are guides, not limits. A session full of distinct technical topics can go above them. Before you go over, check that every bullet passes the test below.

### The keep test

Keep a sentence only if someone who missed the call would want it to:

-   know the topic came up,
-   find the tool, project, article or person involved,
-   know the answer, conclusion or suggestion that came out of it.

Drop it if it only shows **how** the conversation went: who spoke first, who agreed, who asked a follow-up, or exact numbers that were only trivia.

### Do not write transcripts

This is the most common reviewer complaint. Turn-by-turn bullets like the ones below should be collapsed:

```adoc
* Person 1 said this.
* Person 2 said that.
* Then Person 1 said this in reply.
```

Write the topic once and keep only the result.

Before:

```adoc
* Kushagra Mehta explained a multi-agent setup that sends a prompt to analyzer, verifier or solver, and finalizer roles.
    ** The analyzer produces an answer plus a confidence score. If confidence is above 0.5, the next agent uses a cheaper or mid-tier model. It only makes small fixes.
    ** If confidence is lower, the setup sends the request to a stronger, more expensive model.
    ** Jaden Furtado said this is mainly a workflow. He said similar behavior could be specified with much less custom code. Kushagra agreed it is closer to a fine-tuned architecture than a novel idea.
    ** Kushagra said that a model that scores its own answer is unreliable. The model can hallucinate or overrate the result.
    ** Alpesh Bhagwatkar asked how routing would work when candidate models are close in quality, such as DeepSeek and GLM. Kushagra said the current tiers are far apart. He said near-equivalent models still need more work.
```

After:

```adoc
* Kushagra Mehta explained his multi-agent setup that routes a prompt to a cheaper or stronger model based on a confidence score. A paper on it was accepted at a conference.
    ** The group discussed whether it is mostly a workflow, how reliable self-scoring is, and how routing would work between models of similar quality.
```

### Do not explain concepts

Record **that** something was discussed. Do not teach it. Readers can follow the link.

Before:

```adoc
    ** link:https://spring.io/projects/spring-cloud[Spring Cloud^] is an extension of the Spring Boot framework for managing distributed systems and microservices. It ships ready to use patterns for service discovery, load balancing and centralised configuration management. It is not a hosting platform or a cloud provider wrapper.
```

After:

```adoc
* Abhi Singh talked about his backend work with link:https://spring.io/projects/spring-boot[Spring Boot^], link:https://spring.io/projects/spring-cloud[Spring Cloud^] and Spring Security.
```

Exception: if the point of the discussion was a surprising fact or a fix, keep it in one line, because that is the useful outcome:

```adoc
* Kartik Soneji helped debug a Chrome Extension visibility issue. It turned out to be a CSS `z-index` issue.
* We learned that the `touch` command is actually meant to change file timestamps, and creating a file is a side effect.
```

### Compress Q&A

Before:

```adoc
* Janvi Matani asked whether cybersecurity is still a viable field.
    ** Alpesh said security work will stay necessary. The entry bar is higher because basic web app pentesting is now heavily automated.
    ** He treated cybersecurity as a broad study of systems, not a narrow specialty. That study includes websites, databases, APIs, and how AI agents tokenize, prompt, and act.
    ** For college study, he suggested that the syllabus overlap with current needs:
        *** agentic engineering
        *** harness development
        *** context engineering
        *** loop or graph-based control of API calls
```

After:

```adoc
* Janvi Matani asked whether cybersecurity is still a viable field.
    ** Alpesh said security work will stay necessary, but the entry bar is higher because basic web app pentesting is now heavily automated.
    ** He suggested also learning agentic engineering, harness development and context engineering.
```

## 6. What To Include

Include technical and **tech-adjacent** topics:

-   technologies, tools, languages, papers, talks, articles and videos
-   questions people asked and the answers they got
-   debugging sessions and their fix
-   projects, demos, research and side projects
-   career and learning topics that affect tech work: internships, interviews in general terms, open source, learning paths, productivity and prioritisation
-   community items: OTC Talks, events, and changes to the CatchUp itself

Skip:

-   greetings, introductions and "X joined after a long time"
-   personal life updates, travel, food, fitness, health, sleep details, festivals and birthdays
-   personal finance, loans, salaries, visas and immigration
-   general news, politics and gossip with no tech angle
-   jokes and banter
-   meta notes about how the summary was produced

If a non-tech thread led to a tech point, keep only the tech point.

## 7. Privacy

The summaries are public. Something that is fine to say in the call may not be fine on the website.

Never include:

-   family members, or where relatives work or study
-   one person offering to introduce someone to another person
-   health, disability, mental health, money or legal situations
-   salaries, compensation, offer amounts or stipends
-   specific failed interviews, rejections, layoffs or visa outcomes for a named person
-   internal company names, incidents or details that were not public
-   anything the speaker said was private or "just between us"

When in doubt, leave it out. Drop the detail and keep the technical point if there is one.

Before:

```adoc
    ** Alpesh suggested that she talk to railway staff instead of relying only on AI-generated data. He offered to connect her with Ankush Kapoor. Ankush Kapoor's father works at CSTM.
```

After:

```adoc
    ** Alpesh suggested talking to railway staff instead of relying only on AI-generated data.
```

## 8. Voice And Wording

The voice is a community member taking clear notes: plain, factual, a little warm, never corporate and never dramatic.

-   Use simple words and short sentences. Prefer past tense.
-   Use "we" or "the group" for shared discussion. Use names for individual points.
-   Avoid "I", "us" in the sense of the author, and "the meeting".

Prefer these verbs:

`talked about`, `shared`, `asked`, `explained`, `discussed`, `showcased`, `demonstrated`, `suggested`, `recommended`, `pointed out`, `mentioned`, `expressed`, `described`, `gave an update on`, `helped debug`

Replace loaded or dramatic wording:

| Avoid                              | Use                      |
| ---------------------------------- | ------------------------ |
| heated debate, massive debate      | discussion, debate       |
| argued, insisted                   | expressed, said          |
| jumped in to share deeper insights | shared some insights     |
| the behind-the-scenes story        | his story of building it |
| the talk naturally evolved into    | the discussion moved to  |
| clarified in chat                  | clarified                |
| X's second demo was                | X showed                 |

Never use:

-   generic AI openings: `The session covered a wide range of topics`, `The conversation began with an exploration of`
-   filler: `A discussion ensued`, `There was a mention of`, `raising questions about`
-   corporate words: `leveraged`, `robust`, `deep dive`, `cutting-edge`, `synergy`, `ecosystem` (unless it is a product's own word)
-   em dashes. Use a comma, a full stop or a spaced hyphen (`a - b`)
-   emojis, all caps for emphasis, `lol`
-   moralising, praise, or your own opinions ("an excellent talk", "a crucial lesson")
-   trailing filler clauses like "which he had not dug into despite seeing them daily"

## 9. Names

-   Use the name as the person uses it. Full name on first mention when known, then first name or pronoun.
-   Spell names the same way throughout the file. Fix misspellings everywhere.
-   If two people share a first name, tell them apart with a surname or initial: `Ayush More` and `Ayush S`. Do not write `Ayush (not Ayush More)`.
-   Profile links on names are optional. Recent summaries use plain names. If you add a profile link, add it on the first mention only.
-   Do not use the old Zulip style `@*Name*`.
-   If you do not know who said something, use `We talked about...` or `The group discussed...`. Do not invent a name.
-   Do not name someone only because they pasted a link. If the point is just the link, list the link.

## 10. Links

### Syntax

```adoc
link:https://example.com/page[Readable Title^]
```

-   Always `link:URL[Label^]`. Not a bare `https://...[Label]`, not Markdown, not a raw URL.
-   The `^` goes at the end of the label: `[OpenBao^]`, not `[^OpenBao]`.
-   Remove the trailing `/` from URLs: `https://www.langchain.com`, not `https://www.langchain.com/`. Keep it only if removing it breaks the link.
-   Remove tracking parameters such as `si=`, `is=`, `utm_*`, `ref=` and `fbclid=`. Keep parameters that change the page, such as `v=`, `list=` and `t=`.
-   Unwrap redirect links such as `google.com/url?...` and link the real target.
-   Link to the main page of a project, not a deep link to a file or line, unless the discussion was about that file.

### Labels

-   Use the real title of the page, article or video. Never `Link`, `this`, `video`, `Article`, `Shared YouTube Video 1`, `Read more` or a bare ID like `arXiv:2512.24601`.
-   For YouTube videos, use `Title (by Channel)`: `[The Most Ambiguous Concept in Computer Science (by Core Dumped)^]`. If the title already names the speaker or channel, as conference talks often do, keep the title as it is.
-   Make sure the label matches what the link actually points to.
-   Do not put who shared it, `(OTC chat)` or similar tags inside the label.
-   Use a spaced hyphen as a separator in labels: `[Hacker News - IPv8^]`, `[AutoTriage - GitHub^]`.
-   For tools and products, the product name is the label: `link:https://godbolt.org[Compiler Explorer^]`.

### Placement

-   If a tool, project or resource is named in a bullet and its link is known, link it inline there, on its first mention in the file.
-   Links that support a topic go as sub-bullets under that topic.
-   Only links shared with little or no discussion go under `==== Additional Resources`, as a plain list with no names and no commentary.
-   Never put the same link in two places. Never add a duplicate, archive copy or mirror of a link that is already there.
-   Skip links that add nothing: personal dotfiles, university home pages, off-topic news, or this repository's own pull requests.

```adoc
==== Additional Resources

* link:https://missing.csail.mit.edu[The Missing Semester of Your CS Education^]
* link:https://www.youtube.com/watch?v=BVVNtG5dgks[Matt Godbolt: Advanced Skylake Deep Dive^]
```

## 11. Technical Terms

-   Use the official spelling and casing: `NVIDIA`, `LiveKit`, `PostgreSQL`, `JavaScript`, `GitHub`, `macOS`.
-   Expand a domain-specific abbreviation once, then use the short form: `Vulnerability Assessment and Penetration Testing (VAPT)`, then `VAPT`. Do not expand very common ones like `API`, `CPU` or `AI`, and do not invent an expansion.
-   Put commands, code, file names, flags and config keys in backticks: `` `pm2 restart <name>` ``, `` `printf` ``, `` `Ctrl+F` ``, `` `manifest.json` ``.
-   Escape AsciiDoc where needed: `C{pp}` for C++, and `+...+` around text that AsciiDoc would otherwise format.
-   Fix obvious typos from the transcript, such as product names misheard by a speech-to-text tool. If you cannot tell what was meant, leave the term out.

## 12. Projects Showcased

Use this section when someone demoed or walked through something they built. A project that was only mentioned stays under Topics Discussed.

```adoc
==== Projects Showcased

* Jia showcased _Algorific_, a tool for visualizing data structures and algorithms.
    ** It is built using React and link:https://d3js.org[D3.js^].
    ** link:https://github.com/Jia2005/Algorific[Algorific - GitHub^]
```

-   One sentence for what it is and who built it. Put the project name in italics (`_Name_`) or link it.
-   At most one line for the stack, one line for notable feedback, and the repository or demo links.
-   Credit everyone who built it.
-   Do not write a step-by-step walkthrough of the demo.

## 13. Special Sessions

**OTC Talks.** When an OTC Talk happened before the CatchUp, start Topics Discussed with:

```adoc
* OTC Talks #13 took place, followed by the weekly catch-up session.
    ** link:https://talks.ourtech.community/13[Talk Title^]
```

**No one attended.** Ask the user how to handle it. Do not write filler content.

**No screenshot.** If the user says no meet screenshot was taken, the session's `config` file needs `catchup_config_noimage=1`. Only touch `config` if the user asks you to.

## 14. Workflow

1. Read the whole transcript or chat before writing.
2. Get the date and duration. Ask if either is missing.
3. List the distinct topics. Merge repeats and things that came up more than once.
4. Remove everything that fails sections 6 and 7.
5. Write one bullet per topic, with up to three sub-bullets for outcomes and links.
6. Move demos to Projects Showcased and unattached links to Additional Resources.
7. Fill in links and fix every label, `^`, trailing slash and tracking parameter.
8. Run the checks in section 15.
9. Re-read it once as someone who missed the call. Cut anything that does not help them.

## 15. Final Checks

Before you finish, confirm every item:

-   [ ] No intro bullet, no greetings, no text before the first heading.
-   [ ] No turn-by-turn "A said, B said, A replied" bullets.
-   [ ] No concept explanations that the reader could look up.
-   [ ] No family, money, health, visa, salary, introductions or other personal detail.
-   [ ] No bullet over about 40 words. No more than three sub-bullets on a topic unless it is a link list.
-   [ ] Every follow-up is nested under its parent topic.
-   [ ] Neutral wording, no em dashes, no emojis.
-   [ ] Names spelled consistently. Same-name people told apart.
-   [ ] Every link is `link:URL[Real Title^]`, with no trailing `/` and no tracking parameters.
-   [ ] No duplicated links. Inline links are used where the tool is named.
-   [ ] `Date` and `Duration` in the right format. Only approved headings.
-   [ ] Space after every bullet marker, one indentation style, no extra blank lines.

Quick checks to run from the repository root (replace `NNN`):

```sh
f=summary/sessions/NNN/content.adoc
wc -w "$f"                                       # overall length
rg -n '—' "$f"                                   # em dashes
rg -n '/\[' "$f"                                 # trailing slash before a label
rg -n '\[\^' "$f"                                # ^ at the start of a label
rg -n '[?&](si|is|utm_[a-z]+|ref|fbclid)=' "$f"  # tracking parameters
rg -n '^\s*\*+[^* ]' "$f"                        # missing space after a bullet marker
rg -n '(^|[^:])https?://[^ ]*\[' "$f"            # links missing the link: prefix
rg -n '^ *\t|^\t+ ' "$f"                         # mixed tabs and spaces
awk '{ if (NF > 40) print FILENAME":"NR": "NF" words" }' "$f"   # long bullets
```

## 16. A Complete Example

This is the target style. It is short, nested, linked, and records what happened without explaining or transcribing it.

```adoc
Date: 26-09-2026

Duration: 1 hr 10 mins

==== Topics Discussed

* Ayush More and Yashika Badaya talked about open source contributions as a way to get hired, with link:https://appwrite.io[Appwrite^] as an example of a company that hired a contributor.
    ** Ayush suggested building proof of work through meaningful merged PRs first, and then reaching out to the company.
    ** He shared that he contributes to link:https://pipecd.dev[PipeCD^], mostly on documentation and the contributing experience.
* The group discussed the fresher job market and AI.
    ** Bhavesh Kukreja pointed out that freshers now compete with laid off experienced engineers, and companies prefer hires they do not need to train.
    ** He also shared how he uses AI at his internship: Claude writes most of the code, and he runs sub-agents to find security and performance issues.
* We talked about learning computer systems from the lower levels up, including filesystems, PCIe and interrupts.
    ** Harsh recommended hands-on exercises such as building Git or Redis with link:https://codecrafters.io[CodeCrafters^], and writing an HTTP server in C.
    ** Darshan suggested building a tool that explains low-level concepts, inspired by link:https://cpu.land[Putting the "You" in CPU^].

==== Additional Resources

* link:https://missing.csail.mit.edu[The Missing Semester of Your CS Education^]
```
