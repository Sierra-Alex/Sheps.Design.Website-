# Sheps Design — Website Draft

*Working draft. Rough copy meant to be cut down, not precious, refine after the structure feels right.*

*Copy below matches the live site (sheps.studio) as of 2026-09-24. Keep this doc in sync with every on-page text change.*

---

## Messaging Pillars

Everything on the site should trace back to one of these five. If a section doesn't serve one, cut it.

1. **One-time setup, built to last**: I come in and take care of what your system needs. Once it's in place, your team can maintain it themselves.
2. **Cost savings in the long run**: a well-built design system means fewer wasted credits every time AI touches your brand.
3. **Leverage the AI productivity boom, without losing quality**: let your team move at AI speed while your brand stays high-quality and consistent.
4. **Meet you where you are**: clean up and AI-ready the system you already have, or build a brand from scratch. Either way, I jump in and work with your team.
5. **Design governance that scales with you**: lets your team move fast while quality and consistency stay at the center of everything they ship.

---

## Education Themes (the "Learn" content)

Eight things someone needs to understand, roughly in the order a skeptical visitor would need them:

1. **What a design system is, and what makes one "agent-ready"**: not a Figma file, not a component library. A clear definition before anything else.
2. **Why it's so important right now, with AI tooling everywhere**: the urgency case, this mattered less before AI could produce at this volume.
3. **How it works alongside other AI tools**: how an agent-ready system plugs into the tools your team is already using, rather than replacing them.
4. **A rough idea of scope**: keep this light, but give a sense of how a cascading system gets built (foundation first, then layers on top).
5. **Easy to maintain once the foundation is set**: it evolves with the team; this isn't a one-and-done deliverable that goes stale.
6. **What you can build on top of it**: concrete examples of tools for marketing and product teams, not just design.
7. **Proof it works elsewhere**: Miro's Aura (70-80% support-ticket drop after going agent-ready), GitHub Primer's drift-scoring. Borrowed credibility while your own case studies are still young.
8. **The maturity gap**: only ~23% of design systems are structured well enough to benefit from AI tooling. This turns "well-structured design system" into the exception, not the norm, and frames the whole business as filling that gap.

---

## Site Structure & Draft Copy

### 1. Home

**Hero left column (scrolls; ASCII graphic pinned right):**

**Headline:** removed.

**Body:** (first paragraph B1 bold)
> I’m Alex Shepherd, an interactive designer and creative director. For the past 15 years I’ve worked across in-house teams and external projects, partnering with companies like Mixpanel, PagerDuty, Mattel and Unilever, and helping startups build and scale their brands and products.

> I create memorable brand moments and build customer loyalty through consistent, meaningful engagement, and that starts with a strong foundation. In the age of AI, that foundation matters more than ever, which is why I founded Sheps.Studio to build agentic design systems and AI tooling that help teams scale consistently. AI speeds up production, but design thinking and craft remain at the heart of my practice.

> Let’s make something, reach me at alex@sheps.studio. (Email click copies the address.)

(Links: Mixpanel → /mixpanel case study; PagerDuty, Mattel, Unilever → their sites in a new tab; Sheps.Studio → sheps.studio in a new tab.)


**Button:** View Work (jumps to the work section)

**Focus tags** (no label; a wrapping row of tags under the View Work button, with the Scroll cue to the right):
- Brand Experience
- Product Design
- Agentic Systems
- AI Tooling
- Creative Direction
- Building



**Three proof points:** removed from the hero.

**CTA:** removed from the hero (the nav "Let's Chat" button remains).

**Nav:** Work · Systems · Tools · About · Let's Chat. "Tools" goes to the tools hub (/tools). "About" opens a pop-up (all pages), two columns: copy left, photo right.
> **I’m Alex Shepherd, an interactive designer and creative director. For the past 15 years I’ve worked across in-house teams and external projects, partnering with companies like Mixpanel, PagerDuty, Mattel and Unilever, and helping startups build and scale their brands and products.**
> My focus is creating memorable brand moments and building customer loyalty through consistent, meaningful engagement. That only works when the foundation is strong. A well-crafted system is what lets a brand scale without losing what makes it unique.
> In the age of AI, that foundation matters more than ever. That’s why I founded Sheps.Studio, a consultancy that builds agentic design systems and AI tooling so teams can scale consistently.
> AI speeds up production, but it doesn’t replace design thinking. Design and craft are still at the heart of my practice. I believe the best work comes from pairing strong design fundamentals with tools that let teams move faster.
> (Links: Mixpanel → /mixpanel; PagerDuty, Mattel, Unilever, Sheps.Studio → new tab.)
> Focus (tags, same list as the home hero Focus row): Brand Experience · Product Design · Agentic Systems · AI Tooling · Creative Direction · Building
>
> Experience:
> - Sheps.Studio — Founder / Creative Director
> - Mixpanel — Principal Designer / 2018 - 2026
> - Highfive — Senior Visual Designer / 2016 - 2018
> - PagerDuty — Interactive Designer / 2015 - 2016
> - Freelance — Designer / 2014 - 2015
> - Hot Pickle — Graphic Designer / 2012 - 2014
> - Protége — Design Teacher / Mentor / 2010 - 2011
> - The Hospital Club — Artist in Residence / 2010 - 2011
> Button: Let's Chat (copies email)

---

### 2. Work (showcase strip)

A light teaser, not a deep dive: 2-3 project cards right after the hero so visitors see real output before they hit the education content. Links down to the fuller case studies later on the page (or a dedicated Work page, if the site grows that direction).

*(Removed from the live page 2026-11-18: the work section now opens straight into the project cards. The headline and copy below are kept for reference.)*

**Section headline (removed):**
> Examples of work.

**Draft copy (removed):**
> A handful of the brands and systems I've designed from the ground up or made AI-ready, from the visual identity and token architecture to the components and guardrails that keep AI-generated work on-brand.

**Card structure (repeat per project):**
- Project name / client (or anonymized descriptor if needed)
- One-line result ("Rebuilt the token architecture so AI-generated marketing stays on-brand")
- Visual: before/after or a system snapshot
- Each home card shows a small Company / Year block under its summary (added 2026-11-18), matching its case study header. Role tags are not shown on the cards; each card still carries its role list in the page data, matching its case study header, and the Role lines below record it.

**Live card — Mixpanel design and agentic system.**
> Brand design, plus Heliograph, the agentic design system behind it. Taken from full audit through tokens and components to an AI tooling layer designers, engineers and agents all build from.
- Company: Mixpanel · Year: 2026
- Role: Creative direction · Design · Agentic design system · Agent contract · Build · AI tooling (same tags as the Mixpanel case study header)
- Link: About (opens the dot-head explainer pop-up, one line at a time; the last line shows a View project button):
  > Mixpanel’s teams were ready for AI, but output was slow and inconsistent: no shared source of truth, and old branding hanging on across touchpoints.
  > I led it end to end. A full audit first, then a refreshed digital brand built web-first, so every team could ship on-brand pages faster.
  > Underneath it sits Heliograph, an agentic design system: tokens mapped to purpose, components in Figma and code, and a contract that tells AI agents the rules.
  > Then the tooling, like a landing page builder with its own image library, so designers, engineers and agents all build from the same system. Open the case study for the full story.

**Live card — Coach product design and agentic system.**
> A mood and journal tracker powered by AI insights. I designed the product and the system behind it, so every check-in and entry turns into patterns people can actually act on.
- Company: Coach App · Year: 2026
- Role: UX research · Product design · Agentic design system · Agent contract · Product build · AI tooling (same tags as the Coach case study header)
- Link: About (opens the dot-head explainer pop-up, one line at a time; the last line shows a View project button):
  > Most mood and journal apps tell half the story: what people log rarely connects to how they say they feel, so the patterns that matter stay hidden.
  > I designed Coach end to end, starting with research into why people stop checking in, to make a daily check-in quick enough to become a ritual.
  > Then the design system behind it, built so AI agents can build from it, and the way the AI insights are presented so they feel useful, not noisy.
  > The result turns quick daily check-ins into patterns people can understand and act on.

*(Note: needs at least 2 real examples. BBP and a Heliograph-adjacent one are the obvious candidates, pending the naming-rights question below.)*


**Card — Highfive (row 2, left):** links to the Highfive case study.
> Highfive design. A ground-up refresh of a dated brand, paired with a design system AI agents can build from.
> Company: Highfive · Year: 2026 (revisited)
> Role: Creative Direction · Design · Build (same tags as the Highfive case study header)
> Link: About (opens the dot-head explainer pop-up, one line at a time; the last line shows a View project button):
> Highfive made video meeting software and room hardware. Its brand had grown dated and no longer matched the premium product behind it.
> I reimagined it for the AI age: creams, blacks and soft gradients that lean into the product’s cloud-based, crystal-clear feel.
> Alongside the refresh I rebuilt the design system from the ground up, structured so AI agents can build from it.
> That gives go-to-market teams skills to spin up custom web experiences quickly. Open the case study for the audit, the design and the system.


**Card — Mixpanel Rebrand (row 2, right):** links to the Mixpanel Rebrand case study (draft).
> Mixpanel Rebrand. Case study summary for the Mixpanel rebrand goes here.
> Company: Mixpanel · Year: 2024
> Role: Brand design · Interactive design (same tags as the Mixpanel Rebrand case study header)
> Link: About (opens the dot-head explainer pop-up, one line at a time; the last line shows a View project button):
> As Principal Designer, I helped reimagine Mixpanel’s brand alongside a remarkably talented in-house team.
> We started from scratch: a new logo, fresh typography and a new colour system built with the product team, so brand and product work as one.
> Then Earth+, a new illustration world where data takes shape, and a new website built for the launch.
> Beyond the screen, the system scaled out to events and merch, so the brand shows up the same everywhere.

**Card — Bits and Pieces (row 3, left; the last card):** links to the Bits and Pieces case study. The image is the Pearl head from the top of the case study on the dot pattern; it follows the cursor, and on hover the dot wake runs only through the background behind the head.
> Bits and pieces. Swag, events, team building, freelance work, illustration and 3D models: the small projects made between the big ones, from 2016 to 2026.
> Company: Assorted · Year: 2016–2026
> Role: Design · Creative direction · Build · Illustration · Animation (same tags as the Bits and Pieces case study header)
> Link: About (opens the dot-head explainer pop-up, one line at a time; the last line shows a View project button):
> A page of the small projects that sat around the big ones: swag, event identities, team building, freelance jobs, illustration and 3D models.
> Some shipped, some were just for fun. Most are interactive, so poke at them: the Pearl head follows your cursor, the books open, the logo pieces fall into place.

**Mixpanel Rebrand case study (/mixpanel-rebrand), header headline:**
> Building the Mixpanel brand, from logo to launch.

**Header intro:**
> As Principal Designer, I helped reimagine Mixpanel's brand alongside a remarkably talented in-house team. Paul Jun led brand strategy, and I worked with Head of Brand Mike Casebolt and the wider team to breathe new life into it: a new logo, a new illustration style and a new website built for the launch.

**Identity section subhead:**
> One system for brand and product

**Identity section copy:**
> We started from scratch, building a new design system and brand package with fresh typography and a new color system. The color system was developed alongside the product team, so the brand and product now work as one cohesive system.

**Illustration section subhead:**
> Earth+, a world where data takes shape

**Illustration section copy:**
> Earth+ is an illustration world where products open portals to what's possible, combined with a graphic language that gives invisible event data a visible shape. Each world draws on the updated color palette, giving it its own complementary color system while keeping it unmistakably Mixpanel.

**Web section subhead:**
> A home built for discovery

**Web section copy:**
> With the brand system and illustration style in place, I led the design of the digital experience. The site leans into discovery and world-building, giving the new brand a meaningful, memorable home.

**Execution section subhead:**
> Beyond the screen

**Execution section copy:**
> Beyond the digital experience, we built the system to scale and flex wherever the brand needed to go, from events and out-of-home to swag. To celebrate the launch, we also designed a custom Mixpanel keyboard and shipped it to key people across the industry.

**Credits — The team behind the rebrand**
> Head of Brand Design — Mike Casebolt
> Principal Creative Director — Paul Jun
> Principal Brand Designer — Alex Shepherd
> Principal Product Designer — Mark Johnson
> Staff Motion Designer — Erik Blad
> Staff Interactive Designer — Tara Odorizzi
> Staff Campaign Designer — Ryan Howard
> Sr. Brand Designer — Annie Szafranski
> Sr. Brand Designer — Ka Lee
> Contractor: Brand & Identity — Jon Howell
> Contractor: Brand System Scaling — Michael Taylor
> Contractor: Final Logo Type — Jeremy Mickel

---

### 3. Learn (education hub)

This is the section worth the most real estate. Structure it as a short scroll, not a wall of text: each theme above gets ~100-150 words + one visual.

**Section headline:**
> Why I love agentic systems.

**Draft intro paragraph:**
> Most design systems were built for humans to read. That was fine until AI started writing the code. An agentic design system is one where the tokens, components, and rules are structured so an AI can compose from them correctly, and get rejected when it doesn't. That distinction is the difference between AI that speeds up your team and AI that quietly drifts your brand off course.

**Structured as FAQ:**

**What is a design system, and what makes it "agent-ready"?**
> A design system is the shared set of rules, components, and language your team designs and builds from. An agent-ready one takes that a step further: it's structured so an AI can read it correctly, compose from it, and get flagged when it drifts off-spec. That's the difference between AI that speeds up your team and AI that quietly drifts your brand off course.

**Why does this matter right now?**
> This has always mattered, it just used to be optional. Now that AI can produce at real volume, a system without a strong foundation doesn't just create inconsistency, it multiplies it, fast. Getting this right is what lets your team actually benefit from AI instead of cleaning up after it.

**How does it work alongside the AI tools we already use?**
> An agent-ready system isn't another tool competing for your team's attention. It's the layer that makes the tools you already use (Claude, Figma, your own internal agents) actually understand your brand instead of guessing at it.

**What's the scope of a build like this?**
> Every system is built in layers, from the ground up: foundational tokens first, then components, then the rules that hold it all together. Nothing here needs to happen all at once, and nothing gets built you don't need yet.

**Is this a one-time deliverable, or does it evolve with us?**
> Once the foundation is in place, it's genuinely easy to maintain. This isn't a deliverable that goes stale the day it ships. It grows alongside your team and your brand.

**What can we build on top of it?**
> A solid foundation isn't just a design-team win. It's what lets marketing and product teams build their own tools on top of the same brand-accurate base, without every request routing back through design.

**Does this actually work?**
> Miro spent a year making their design system agent-ready and saw support questions drop 70-80%. GitHub's Primer team built drift-scoring that opens PRs automatically when components fall out of spec. This isn't theoretical, it's a maturing practice, and most teams haven't caught up yet.

**Isn't this already how most design systems work?**
> Only about 23% of design systems today are structured well enough to actually benefit from AI tooling. That's not a knock on those teams, this kind of foundation takes real work. It's why this is a service, not a checkbox.

---

### 4. About sheps.studio

**Headline:**
> Let's make stuff together.

(Footer bio ends with: "Start something at alex@sheps.studio." — click copies the email.)

**Copy:**
> Start something at alex@sheps.studio.

**CTA button:** removed

**Inner-page variant:** removed — inner pages no longer show this section.

---

### 5. Scopes of Work

*Removed from the site (section deleted from the shared footer).*

---

### 6. Case Studies (deep dive)

The fuller version of the Work section above: where the showcase strip is a teaser, this is where someone who's actually interested reads the real story. Even 1-2 case studies makes the education content credible instead of theoretical. Draft placeholder structure per case study:
- The problem (what was inconsistent / not AI-readable)
- The architecture (token layers, naming convention)
- The result (what changed, visually and mechanically)

---

### 7. Contact

Keep simple: form + calendar link. No draft copy needed yet, this is the one section that doesn't need persuasion, just low friction.

---

## Standalone Page: Education — "How Design Systems Work" (live at /agentic-systems)

Not part of the main homepage flow, its own page, linked from the Learn hub for the visitor who wants the real detail, not just the FAQ version. Structured around six sections, built from the cascade concept. Live order: The cascade → Why two token layers? → The agent contract → What's inside it → How it evolves → What you can build.

**Page headline (draft):**
> Design systems, explained.

**Subhead:**
> A design system stored as code, with tokens, components and rules in one repo that people and agents both read. From it you can build skills that produce on-brand decks, landing pages, documents and more.

**Section 1 — The cascade**
Headline: *One system, built to hold together*
> A design system isn't a list of colors and button styles, it's an architecture. Every piece connects to the one above it: tokens feed components, components arrange into sections, sections assemble into full pages. Change something at the foundation, and everything built on top of it can follow, without needing to be rebuilt by hand. That's what makes a system maintainable long after launch, and what lets it scale alongside your team.

1. **Primitives**: the raw values. A hex code, a number, a font size. Nothing means anything yet.
2. **Semantic tokens**: a value with a job. A primitive becomes "surface-dark" or "text-on-light," a decision, not just a fact.
3. **Components**: built only from semantic tokens, never raw values. A button, a card, reusable anywhere.
4. **Sections**: components arranged for a purpose. A hero, a footer. Makes sense in one place, not everywhere.
5. **Templates**: sections assembled into a full page.

*Quick definitions (callout):* A component is one part, reusable anywhere. A section is parts arranged for a purpose, it only makes sense in one position. A template is sections stacked into a whole page. Rule of thumb: if it could move to another page unchanged, it's a component. If it only makes sense in one spot, it's a section.

**Section 2 — Why two token layers?**
Headline: *One says what it is. The other says what it's for.*
> A primitive is a value: #150040, 16px, a font weight. It doesn't know where it's used or why. A semantic token takes that value and gives it a job: "surface-dark," "text-on-light," "spacing-lg." That's context a primitive can never carry on its own.

> This distinction matters even more once AI enters the picture. An AI reading raw values has to guess at intent: is this hex code the brand's primary color, an error state, or a one-off? A semantic token removes the guesswork: it tells an agent exactly what a value is *for*, not just what it *is*. That's a large part of what "agent-ready" actually means in practice, not a separate technology, just a naming layer that turns facts into instructions an AI agent can follow correctly.

**Primitives — the raw values**
> The bottom of the cascade. A hex code, a pixel value, a font size: a fact, not a decision. Primitives don't carry meaning on their own; they're just what's available to build with.

**Semantic tokens — the decisions**
> A semantic token points to a primitive and gives it a job: "surface-dark," "text-on-light." This is where meaning enters the system, and where a brand decision lives separately from the raw value behind it.

**Section 3 — The agent contract**
Headline: *The knowledge layer that lets AI actually use your system*
> Most of what makes a design system usable never gets written down, it lives with your design team. Which pattern to reach for, when to bend a rule, what "on-brand" actually feels like is a judgment call. An AI can't access any of that unless it's captured somewhere it can read. This layer is the rules of the road: it tells an agent how to read your system and what to do with it, the same context that normally lives in your design team's heads, made available to machines.

> Three simple pieces:
- **The rules**: hard constraints on how tokens and components get used, so AI-generated work stays on-system by default, not by luck.
- **The guidelines**: the visual and UX judgment calls the rules can't cover. Where AI, and people, need context instead of just constraints.
- **The skill**: a short file that teaches AI when and how to use the system at all. Without it, even a perfectly built system is invisible to an AI trying to work with your brand.

*Callout:* Without this layer, a design system is just a resource sitting there, unread. With it, an agent can actually work inside your brand instead of guessing at it.

**Section 4 — What's inside it**
Headline: *What you're actually getting*
> Every system I build looks a little different, the right setup depends on your brand, your team, and what you're already working with. This is a general idea of what tends to be in place, not a fixed checklist.

> This is exactly why it isn't a click-of-a-button process. There's no one-size-fits-all template to drop in, what's actually needed shifts with the business, the team, and what already exists. The pieces below are a general shape, not a fixed order.

*Shown on the page as a diagram (not a table). Pieces:*

| Piece | What it is | Why it matters |
|---|---|---|
| Token file | Every color, size, spacing, and type value, in one place | Change it once, it flows everywhere |
| Component library | The reusable pieces: buttons, cards, and so on, built from tokens | What your team and your AI tools actually build with |
| Design guidelines | The judgment calls: voice, layout, usage rules | Covers what pure rules can't |
| Agent contract | The rules and skill file that teach AI how to use the system safely | Keeps AI-generated work on-brand automatically |
| Living library | A browsable, always-current view of every token and component | If it's not here, it doesn't exist in the system yet |

**Section 5 — How it evolves**
Headline: *Not a one off quick fix, a new way to maintain your brand*
> A well-built system changes how your brand gets maintained going forward: update the foundation, and everything built on it updates too. Nobody has to hunt down every place it needs to change by hand.

> That easy upkeep isn't just there for when something breaks. It grows with you as your brand naturally evolves.

**Section 6 — What you can build**
Headline: *The real win: production without losing quality*
> This is the payoff everything else is building toward: your team using AI tooling to open up production, without losing what keeps the brand unique. Marketing can generate on-brand assets without waiting on design. Product can prototype without drifting off-pattern. Output scales without a bottleneck, and without a mess to clean up after.

> That's what skills make possible: small, focused instructions that teach an AI how to use your specific system for a specific job (a landing-page builder, a deck builder, a marketing-asset generator), each one inheriting the same tokens, components, and brand rules instead of reinventing them.

> This is also where the cost savings show up, concretely. An AI agent working from a connected system doesn't have to guess at your brand or have it explained in every request. It reads the structure once and gets it right. That means fewer tokens spent per request, higher first-pass accuracy, and less custom code getting generated and re-reviewed. Over dozens or hundreds of requests, that compounds: the foundation is what makes every use after it cheaper.

*Callout:* The better the foundation, the less every future request has to work to get it right.

*Diagram:* Design system → saved to your code repo (GitHub, or wherever your code lives) → referenced by separate skills: Deck builder, Landing page builder, One-pager builder.

---

## Open questions to settle before finalizing

- Solo consultancy framing, or room to grow into a small team?
- Pricing visible on the Scopes page, or "contact for quote" only?
- How much real client work (BBP, Heliograph-adjacent) can you name vs. need to anonymize?


---

## Case Study: Mixpanel (live at /mixpanel)

**Headline**
> Building an agentic design system for Mixpanel.

**Intro**
> I worked with Mixpanel to get its teams up and running with AI tooling. Leading the engagement end to end, I set the creative direction for the digital brand and built the system from the ground up: a full audit, design, an agentic design system, and the AI tooling the team now builds with.

**The problem — Where it started**
> Mixpanel's teams were ready to adopt AI, but output was slow and inconsistent. Without a shared source of truth, each team worked from its own repositories and tooling, often starting from scratch with every artifact, and legacy branding persisted across touchpoints.

> The project had two objectives: refine and elevate the brand across every surface while staying true to its foundations, and establish a system beneath it that is simple to maintain and dependable for both people and AI agents.

**Audit — Mapping what was really in use**
> I began by consolidating the full body of go-to-market output and reviewing it with stakeholders in a series of working sessions, assessing what was performing, what had fallen out of date, and which qualities to strengthen. These sessions established a shared direction and defined clear goals for the engagement.

**Design — One visual language for product and web**
> Working closely with core stakeholders at Mixpanel, I built a complete brand from the ground up, starting with a design system flexible enough to meet the needs of every team. I took a web-first approach, so teams could produce on-brand pages faster and with confidence. From that foundation, the same system now extends to a wider range of go-to-market assets, all while preserving the color and playfulness that define Mixpanel.

**Token system — Raw values, mapped to purpose**
> As the design direction took shape, I began structuring it into a coherent system. I captured the raw values from the design work as primitive tokens: the colors, type sizes and spacing that define the brand, each named for what it is. As the component library came together, I mapped those primitives to semantic tokens that give each value a clear purpose. The result is a cascading system: because the foundation links directly to the product, a single change at the root flows through to every surface, keeping maintenance simple. Every decision is intentional, and structured so AI agents can apply it correctly.

**Components & templates — Built on the system, not around it**
> This is where the system comes together. I built the component library in two forms: in Figma, for the team to design and iterate with, and in code, ready for AI agents to build from. Every component is bound to tokens, so agents can read the system clearly and apply it correctly. Templates then assemble these components into the patterns the team reuses most.

**Agent contract — The rules of the road, written for agents**
> Alongside the components, I built the material an AI agent needs to understand the system: a clear contract that sets out the rules of the road for both the brand and the design system, so agents know what to use, when, and why.

**Tooling & skills — A system AI tools can read**
> I built a suite of AI tooling and resources so the team could put the system to work from day one. The agentic design system acts as the source of truth, letting the team capture the productivity gains of AI while producing work that is on brand and ready to ship. To get them started, I built a set of skills, including a landing page builder with an integrated image library, so marketing and design can ship pages independently, consistently and on brand. I also created an ABM tool that tailors those pages to key prospect accounts, drawing on discovery call transcripts and pairing custom branding with Mixpanel's foundational brand to create a personalized experience for each prospect.

> About link under the landing page builder demo (pop-up, "About the landing page builder"):
> A Claude skill that builds on-brand Mixpanel landing pages from a short brief, straight from the Heliograph design system.
> It assembles pages from the system's sections and tokens, and pulls images from an integrated brand library, so pages come out ready to ship.

> About link under the ABM page builder demo (pop-up, "About the ABM page builder"):
> A Claude skill that tailors landing pages to key prospect accounts.
> It reads the discovery call transcripts, then pairs the prospect's branding with Mixpanel's foundational brand for a personalized page per account.


**The result**
> Mixpanel now has a strong foundation to build AI tooling on, and the team is putting the full power of AI production to work. Teams create high-quality, on-brand content independently, at a pace that simply wasn't possible before.

---

## Case Study: Coach App (live at /coach)

**Headline**
> Designing Coach, a mood and journal tracker powered by AI insights.

> I designed Coach end to end: the product, the design system behind it, and the way its AI insights are presented. The result is a mood and journal tracker that turns quick daily check-ins into patterns people can understand and act on.

- Company: Coach App · Year: 2026 · Services: Product design · UX research · Design system · AI insights

**The problem — Where it started**
> Most tracker and journal apps tell half the story. The data people log, like medication and daily habits, rarely connects to what they write about how they feel, so the patterns that matter stay hidden.

> My brief was to close that gap with a lightweight, focused product that surfaces only what's useful. Simple enough to become a daily ritual, and powerful enough to reveal insights and patterns that would otherwise go unnoticed.

**Research — Why people stop checking in**
> I started with a landscape audit: the best-in-class apps in the space, feature by feature, to map where the category already delivers and where it falls short. That audit set the scope for the product and gave me a clear foundation to plan from. From there, I built the first-stage user flow around only what the core experience needs.

**Design — Brand and product, designed together**
> I designed Coach around simplicity and ease of use. As an AI-native product, it uses AI to keep the conversation going, nudging people to go deeper when an area of their journaling needs attention. Alongside the journal, Coach tracks the factors that shape mood: medication consistency, or moderating substances like cigarettes for anyone working to quit. Mood and energy act as markers for what's working and what isn't. Every entry feeds the AI coach, which reads across all the data to surface patterns and insights that would otherwise be missed. The AI steps in where it adds value, while journaling and tracking stay at the centre of the experience.

**Token system — Raw values, mapped to purpose**
> Token building is where the design starts becoming code. Primitives hold the raw values: color, type, spacing and radius. Semantic tokens reference those primitives and name their purpose.

**Component building — Built on the tokens**
> From there, I built components, then patterns, then full pages: mood selectors, cards, inputs, buttons and navigation, each bound to tokens. Because every layer cascades from the one beneath it, the system stays easy to maintain: change a value once and it flows through the whole app. Components live in Figma for design and in code for engineering, so both stay in step.

**Stack and AI build — Built with AI, on the system**
> With the system in place, I moved into the build. AI tooling worked directly from the tokens, components and an agent contract, so generated screens matched the designs instead of drifting from them. The same setup lets the team keep shipping features that still feel like Coach, and extends to go-to-market resources built with AI that look and feel like the product. Everything stays on brand and consistent, so the team can focus on the work itself rather than the details of execution.

**AI tooling — The system, put to work**
> With a solid, reliable agentic design system in place, I could build and iterate on the product quickly while keeping every screen consistent. The team now has a foundation that lets them take full advantage of the speed of AI, with output that is production-ready and on brand from the start.

**The result — What changed**
> Coach now runs on a fully agent-ready design system that makes on-brand product development straightforward. New features and iterations come together quickly, unlocking the speed of AI development while preserving the human creative decisions that make the brand and product distinct.


---

## Case Study: Highfive (draft at /highfive)

**Header**
> Building a premium brand for Highfive, made to be read by AI agents.

> A ground-up refresh of a dated brand, paired with a design system AI agents can build from, so go-to-market teams can ship custom web experiences quickly.

**The problem — Where it started**
> Highfive’s brand had grown dated and stale, and no longer reflected the premium product behind it. The goal was to reimagine it for the AI age.

> Alongside the refresh, I rebuilt the design system from the ground up so AI agents could use it, giving go-to-market teams skills to quickly develop custom web experiences.

**Audit — Mapping what was really in use**
> I began with an audit of the existing work, defining what needed to evolve and what could be kept and carried into the new workflows.

**Design — One visual language for product and web**
> I built a new look and feel centred on the digital experience, leaning into the product’s cloud-based nature and the crystal-clear visuals it delivers. Creams, blacks and soft gradients elevated the brand while keeping it approachable and aspirational.

## Case study — Insights (draft, not linked from home)

Page: `Case Study - Insights.dc.html`

- Title: Insights case study.
- Company: Insights
- Year: 2026
- Body: placeholder — currently mirrors the Mixpanel case study structure; copy to come.

## Case Study: Bits and Pieces (/bits-and-pieces, published 2026-11-20, last card on the home page)

**Header**
> Bits and pieces: the small projects made between the big ones.
> Swag, events, team building, freelance work, illustration and 3D models, collected from 2016 to 2026.
> Company: Assorted · Year: 2016–2026
> Role: Design · Creative direction · Build · Illustration · Animation

**Pearl** (top of the page, full width) — a Pearl head on the dot pattern that follows the cursor, with a "Mirror my face" button bottom left.

**Second row** (directly under the Pearl frame's plus-pattern divider) — two square photos: Mixpanel tote bag cut out on a flat blue backdrop, no arm (left), Mixpanel grid socks against a yellow wall (right).

**Third row** (directly under the second, 16px gap) — a looping video of the blue Analytics cap turning a full circle, its backdrop recoloured to the panel yellow #DDBC23 (left), Mixpanel conference booth repeated (right).

**About link** (small dotted text link under the third row, opens the tools' About explainer with the dot head; one line)
> Swag and a conference booth I designed for Mixpanel, for key customers, prospects and the team: fun things people actually keep, not corporate filler.

**Books row** (below a plus-pattern divider) — one full-width tile. Newsletter bookshelf (interactive), centred: three book spines on a shelf among outlined filler books. Hover lifts a book, click flies its cover forward inside the tile.
> Product Analytics Series · 01 — The Fundamentals
> Product Analytics Series · 02 — The Benchmarks
> Product Analytics Series · 03 — The Maturity Model
(Spines: small 01/02/03 at the top, title in ABC Arizona Text Light, Mixpanel wordmark at the foot. Covers: illustrated artwork with the Mixpanel wordmark and title (Arizona) in embossed silver in the black top band, no subhead; the shine moves as the cover tilts.)

**About link** (small dotted text link under the books row, opens the tools' About explainer; draft copy)
> A book series for Mixpanel. I illustrated each cover from the product’s own metrics and graphs, using 3D and glassy bubbles for depth.





**Icons row** (below a plus-pattern divider) — left: a looping, muted video of eight glossy 3D coffee icons in blue and cream turning gently (takeaway cup, cezve, mug with tea bag, hand grinder, moka pot, French press, pour-over carafe, AeroPress) on a peach backdrop, framed square with breathing room on the sides, no controls. (The earlier animated line-icon grid is saved for later as "icons".) Right: a looping video of Meeper (a pale blue octopus character in a sailor hat with antlers and headphones) turning on a pink turntable, no controls.

**About links** (one small dotted text link under each frame of the icons row, opening the tools' About explainer; draft copy)
Coffee icons:
> Fun 3D coffee icons I modelled for a freelance project: eight pieces sharing one palette, one light and a soft, toy-like shape.
Meeper:
> Meeper, a mascot I made for our internal team. Every odd detail, from the antlers to the wings, came from a mad-libs game the team played.

**SlowTech** (below the icons row, after a plus-pattern divider) — two square frames side by side, 16px apart (stacking on phones). Right: a photo of a person carrying a natural canvas tote bag on their shoulder, printed across its lower half (about halfway up) with the SlowTech shapes, no lettering, piled up from the bottom and blended into the canvas texture; the wall is brightened so its left side matches the SlowTech frame's #FAFAFA, with a soft shadow kept on the right. Left: a #FAFAFA frame with the SlowTech logo centred as a square with white space around it: colourful circles, rounded squares and triangles packed around the word SLOWTECH, with an eye in the O. When the frame scrolls into view the pieces drop in from above into an invisible square container the size of the logo and settle into place with real physics (lowest first, bumping each other and the container walls on the way down); as soon as the O has landed, the eye starts following the cursor. It replays each time the frame comes back into view.

**About link** (small dotted text link under the SlowTech row, opens the tools' About explainer; draft copy)
- Label: About SlowTech
- Branding for SlowTech, a freelance exhibition of physical tech that cuts screen time, with a fun, human take on tech and product design.

**Insights intro** (below a plus-pattern divider) — one full-width dark (#161616) frame playing the Insights intro animation: a soft iridescent panel that ripples where the cursor moves, shrinks into a thin band and resolves into the Insights wordmark, which glitches slightly as it fades in and for about a second after it lands (small sideways jumps, a red and cyan RGB split pulling apart either side, the odd sliced flicker, and a little TV static over the black); last of all, once the glitch has finished, a small subhead fades up under it, left-aligned to the wordmark, in white at 60% opacity, set in Apercu Mono Pro capitals: A MIXPANEL EVENT. It plays when the frame scrolls into view and replays each time it comes back; click it to replay.

**Name tags** (directly under the Insights intro, 16px below it) — one full-width frame on the black dot pattern (the same as the open books), up to 560px tall: two Insights name tags side by side, each with the Insights wordmark over an iridescent gradient, the name Max Cole and "Senior Designer, Mixpanel"; one is a speaker tag with a black and white portrait and the word Speaker, the other has a plain black band. Each tag has a 1px white border and 8px rounded corners. The iridescent top of each tag is drawn live with the same slowly drifting pattern as the Insights intro frame, and ripples where the cursor moves over it.

**About link** (small dotted text link under the Insights name tags row, opens the tools' About explainer; draft copy)
- Label: About Insights
- Insights, a touring Mixpanel event series for top clients. The brief was elevated but fun: a sliced wordmark with an iridescent finish.

## Page metadata (SEO)

Not visible on the page: the `<title>`, meta description and social (Open Graph / Twitter) text each page sends to search engines, link previews and AI search. The home page also has a visually hidden H1: "Sheps.Design: Alex Shepherd, interactive designer and creative director".

- Home: Sheps.Design · Alex Shepherd, interactive designer and creative director. Alex Shepherd is an interactive designer and creative director. Sheps.Design builds agentic design systems and AI tooling, alongside brand, product and interactive work for teams like Mixpanel.
- Mixpanel: Mixpanel · Case study · Sheps.Design. Brand design for Mixpanel, plus Heliograph, the agentic design system behind it: from full audit through tokens and components to an AI tooling layer designers, engineers and agents all build from.
- Coach: Coach App · Case study · Sheps.Design. Coach, a mood and journal tracker powered by AI insights. Product design and the agentic design system behind it, so every check-in and entry turns into patterns people can act on.
- Highfive: Highfive · Case study · Sheps.Design. A ground-up refresh of Highfive’s dated brand, paired with a design system AI agents can build from, so go-to-market teams can ship custom web experiences quickly.
- Mixpanel Rebrand: Mixpanel Rebrand · Case study · Sheps.Design. Reimagining Mixpanel’s brand for its next chapter: a new logo, typography and colour system, the Earth+ illustration world, and a new website built for the launch.
- Bits and Pieces: Bits and Pieces · Case study · Sheps.Design. Swag, events, team building, freelance work, illustration and 3D models: the small projects Alex Shepherd made between the big ones, from 2016 to 2026.
- Agentic systems: Agent-ready design systems · Sheps.Design. How an agent-ready design system works: primitives, semantic tokens, components, the agent contract, and the AI skills and tooling you can build on top.
