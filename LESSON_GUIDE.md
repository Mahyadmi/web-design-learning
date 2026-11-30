# How a new lesson is added

Each day, one lesson goes from "coming soon" to published. Earlier lessons are never deleted or rewritten; the only change to an older lesson is its "next" link.

1. Open `curriculum.json` and find the **first lesson with `"published": false`**.
2. Create `lessons/<slug>.html` with the same structure as `lessons/day-02-block-themes-theme-json.html`:
   - `<body data-slug="<slug>">` (must match the slug, or progress tracking breaks)
   - kicker `Week N · Day N`, title, badges
   - **In one minute** (`.tldr`): plain English, 2–4 sentences
   - **The picture** (`.diagram`): one hand-written inline SVG drawn as a vertical stack, viewBox 360 wide (readable on a phone without zooming), boxes `#f1e9fc` fill / `#7a3fd1` stroke, dark text `#1b2333`, grey arrows `#8a94a6`, last box green (`#e3f4ea` / `#1f8a4c`). Text 14–17px; no side-by-side boxes.
   - The main explanation, covering every important sub-topic of the title, with tables and short code examples in `<pre><code>` (escape `<` and `&`)
   - **Real client requests (and the fix)**: at least 3, each with the request, the cause and the fix
   - **Common mistakes** (`.card.mistakes`)
   - **Key terms** (`dl.terms`)
   - **Say this in an interview** (`.say`): 2–4 sentences in Mahyad's voice, true to his experience
   - **Likely interview questions** (`dl.iq`): 2–3 questions with short model answers
   - **Quick quiz**: 4 `.q` blocks, right answer marked `data-right`, with a `.why`
   - **Hands-on at home** (`.lab`): 15–45 minutes using free tools (LocalWP, WordPress Playground, VS Code, a free GitHub account, Figma free plan)
   - **Sources**: Official sources only: WordPress Developer Resources (developer.wordpress.org), MDN, W3C/WAI (WCAG), web.dev, PHP.net, WooCommerce docs, Google Search Central.
   - the done button, then prev/next links
3. Set that lesson to `"published": true` in `curriculum.json`.
4. Update the previous lesson's "next" link to point to the new lesson.
5. Commit with a message like `Day 3: <title>`. Commits are authored by Mahyad only: **no Co-Authored-By or Claude-Session lines**.

Style: UK English, short sentences, practical examples, no claims that Mahyad has done things he hasn't.

About Mahyad (for the interview boxes): nearly 10 years in IT at a manufacturer in Iran, including building company websites; earlier a part-time WordPress developer; MSc Software Engineering (distinction, Staffordshire University) with a dissertation building a cloud-native microservice anti-pattern detector (Python, FastAPI, Docker Compose, PostgreSQL, Redis, SonarQube); built a C# / .NET MAUI banking app for an MSc module; Python, JavaScript, HTML/CSS, SQL, WordPress, AWS, Docker, Git. Never mention VPN work in connection with his previous employer Arvin Bokhar.
