<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/01-intro-still.webp">
  <img src="assets/scenes/01-intro.webp" width="100%" alt="Karl Diether Ortega, in tall white letters above a dark chessboard. A small ivory pawn in a red scarf hops, and the landing sends a ripple through the board and the letters. Caption: I notice what repeats. Then I build the thing that handles it.">
</picture>

Hi, I'm Karl, an Information Technology graduate from Imus, Cavite. This is where I write about what I'm building, why I started, and what went differently from the plan.

Most of it begins with something repetitive: another job application, another project setup, another AI agent telling me it's finished. I use AI and automation to take that work off my hands. The pawn keeps me company, because it only ever moves one step at a time, and so do I.

**In this issue**

1. [Red squares, blue squares](#how-i-work)
2. [I threw out my own course catalog](#sanai)
3. ["Done" is not proof](#orken)
4. [Teaching a robot not to press Send](#gios)
5. [What happens inside a language model?](#aidtro)
6. [Deliveries, payments and the proof of both](#cbms)
7. [A game show for Christmas Eve](#party)
8. [An AI lab on one ordinary desktop](#lab)
9. [Giving agents something to look things up in](#mcp)
10. [What I'm learning next](#learning)

<a id="how-i-work"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/01-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/01-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/01-dark.svg">
  <img src="assets/thread/01-light.svg" width="100%" alt="Chapter 1: a red tangle is pulled into one straight blue line.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/02-work-still.webp">
  <img src="assets/scenes/02-work.webp" width="100%" alt="The pawn hops around a ring of six stations: notice, research, try, build, test, improve. Each station turns from red to blue once the pawn has passed.">
</picture>

## Red squares, blue squares

*How I work*

You'll see two colors on this page. Red is work I do by hand. Blue is work a system does for me.

I look for the red squares. When I find one, I check whether someone has already solved it. If not, I build the smallest version that might help. If it does help, I test it properly, let it take over, and keep improving it.

AI agents write a lot of code with me. I decide what gets built, and I ask for proof that it works. That second part turned into a project of its own, further down.

<a id="sanai"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/02-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/02-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/02-dark.svg">
  <img src="assets/thread/02-light.svg" width="100%" alt="Chapter 2: the thread draws an open book.">
</picture>

<a href="assets/demos/sanai.webp">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/03-sanai-still.webp">
  <img src="assets/scenes/03-sanai.webp" width="100%" alt="The letters of SÁNAI grow from thin to heavy while the pawn watches a recording of the app: the home page, the course list, then a Python course overview.">
</picture>
</a>

## I threw out my own course catalog

*SÁNAI · December 2026 · Working private build*

I wanted to start with a topic, see a clear path through it, and have ways to check what I'd understood. So I built SÁNAI, a personal learning platform with courses, quizzes, daily tasks and progress in one place. It can also turn a PDF or an article into practice questions.

Then I looked hard at the courses themselves and removed the whole first catalog. The app worked, but the lessons needed stricter standards. The new plan has 30 courses. One is under review, two are in development, and the rest are still planned.

Good lessons, it turns out, are their own project.

<a id="orken"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/03-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/03-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/03-dark.svg">
  <img src="assets/thread/03-light.svg" width="100%" alt="Chapter 3: the thread draws three boxes and a check mark.">
</picture>

<a href="assets/demos/orken.webp">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/04-orken-still.webp">
  <img src="assets/scenes/04-orken.webp" width="100%" alt="Illustration of Orken. Task cards move across a wall from Ready to Working to Proven while three small agent pawns work below. A light scans each card, and its marker turns from red to blue only after the scan. The name ORKEN starts as blueprint outlines and fills in letter by letter.">
</picture>
</a>

## "Done" is not proof

*Orken · December 2026 · In development*

Put several AI agents on one project and two questions come up quickly. Who is doing what? And when one says "finished", is it?

Orken is my answer. It sets up a project, hands each task to one agent at a time, and marks the task complete only when its checks pass. An agent's own report is recorded, but it never moves the progress bar.

I track Orken's own development the same way, task by task, with evidence for each. The first 8 of 16 phases have passed their checks, and phase 11 is under way. The scene above is an illustration. [Here's the real dashboard](assets/demos/orken.webp) running a sample project.

<a id="gios"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/04-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/04-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/04-dark.svg">
  <img src="assets/thread/04-light.svg" width="100%" alt="Chapter 4: the thread draws a paper plane that stops at a bar.">
</picture>

<a href="assets/demos/gios.webp">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/05-gios-still.webp">
  <img src="assets/scenes/05-gios.webp" width="100%" alt="The pawn watches a sped-up recording of Gios with fictional data: entering an address and job title, editing the written email, sending it, then browsing job matches.">
</picture>
</a>

## Teaching a robot not to press Send

*Gios · December 2026 · Ready for supervised use*

Applying for jobs means writing nearly the same email again and again. Gios looks for fresh listings in places I approve and drafts each application using only facts from my resume.

Writing the email was the easy part. Most of the work went into the moment before sending: double clicks, lost connections, a restart halfway through. Nothing goes out until I approve that exact email, and it can only go out once.

It has 360 automated tests passing. It hasn't sent a real application yet, and that first one will have me watching closely.

<a id="aidtro"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/05-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/05-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/05-dark.svg">
  <img src="assets/thread/05-light.svg" width="100%" alt="Chapter 5: the thread scribbles, then settles into the shape of a pawn.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/06-aidtro-still.webp">
  <img src="assets/scenes/06-aidtro.webp" width="100%" alt="Concept illustration. Thousands of scattered red points slowly gather into the blue outline of a giant pawn while the small pawn looks up at it.">
</picture>

## What happens inside a language model?

*AIDTRO · Early experiment*

I use language models in most of my projects, and I want to understand how they learn. AIDTRO is where I study that: preparing data, training, fine-tuning, and checking whether a model actually got better.

I don't have a trained model to show yet, so for now you get a drawing of one taking shape.

<a id="cbms"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/06-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/06-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/06-dark.svg">
  <img src="assets/thread/06-light.svg" width="100%" alt="Chapter 6: the thread draws two crates and the gate between them.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/07-cbms-still.webp">
  <img src="assets/scenes/07-cbms.webp" width="100%" alt="Concept illustration. Crates with red tags move through a gate, and each tag turns blue on the other side.">
</picture>

## Deliveries, payments and the proof of both

*CBMS · In development*

A small materials supplier has to match what was delivered with what was paid, and keep the proof. CBMS brings that into one web app, with customer payments, uploaded proof of payment, and a history for every record.

I've been building the frontend with React and TypeScript. The code is private, so the crates above are an illustration.

<a id="party"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/07-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/07-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/07-dark.svg">
  <img src="assets/thread/07-light.svg" width="100%" alt="Chapter 7: the thread draws a television and two phones.">
</picture>

<a href="assets/demos/party-arena.webp">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/08-party-still.webp">
  <img src="assets/scenes/08-party.webp" width="100%" alt="The pawn watches screenshots from the TV view of Christmas Party Arena, where Family Feud answers in Filipino and English are revealed on the board.">
</picture>
</a>

## A game show for Christmas Eve

*Christmas Party Arena · December 2026 · Release candidate*

Not everything has to be about productivity. This one is a game show for a Christmas party. A laptop runs it, the TV shows the board, and guests join on their phones by scanning a code. There are seven games, and none of them need the internet while you play.

**Also on the shelf**

- **BJOC**, a jeepney tracking and passenger information system with a web dashboard for trips, drivers and routes.
- **[My portfolio](https://github.com/Ditero22/Portfolio_frontend)**, with its own admin area for projects, blog posts and experience.
- **360° Viewer**, a small local app for looking around panorama images, such as room plans.

<a id="lab"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/08-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/08-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/08-dark.svg">
  <img src="assets/thread/08-light.svg" width="100%" alt="Chapter 8: the thread draws a computer case with a fan.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/09-lab-still.webp">
  <img src="assets/scenes/09-lab.webp" width="100%" alt="Illustration of an open computer on the chessboard with spinning fans and light travelling along its cables. Labels: GPU runs the language model, CPU searches and reranks, SSD holds the index.">
</picture>

## An AI lab on one ordinary desktop

*Local AI · December 2026 · Running at home*

My lab is one desktop with an 8 GB graphics card. A local language model uses all of it, so everything else has to fit on the processor.

That limit shaped the design. I built a retrieval system (RAG) that searches documents and code by meaning and by keyword, reorders the results, and checks that each one is current before an AI agent sees it. On my 101-question test set, built on a sample project, the right code appears in the top ten 97% of the time.

I've also worked with LM Studio, OpenCode, Cline and Unsloth while finding out what suits this machine.

<a id="mcp"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/09-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/09-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/09-dark.svg">
  <img src="assets/thread/09-light.svg" width="100%" alt="Chapter 9: the thread ties three loops of different heights.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/10-mcp-still.webp">
  <img src="assets/scenes/10-mcp.webp" width="100%" alt="The pawn is connected by cables to three towers with lit windows, one window per tool: Knowledge with 15 tools, Memory with 4, and Orken with 13.">
</picture>

## Giving agents something to look things up in

*My MCP servers · December 2026*

An AI agent that can't look something up will guess. The Model Context Protocol (MCP) lets it use outside tools instead, so I built three servers.

- **Knowledge** has 15 read-only tools. An agent can find code, see what depends on it, and ask what might break before changing anything. It works, and I've tested it end to end with Codex.
- **Memory** has 4 tools for saving, updating, archiving and finding past decisions. I kept it separate because it can write, and I want to approve that separately. It works and is tested.
- **Orken** has 13 tools for claiming a task, reporting progress and submitting evidence. It's part of Orken, which is still in development.

<a id="learning"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/thread/10-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/thread/10-light-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/thread/10-dark.svg">
  <img src="assets/thread/10-light.svg" width="100%" alt="Chapter 10: the thread climbs a staircase and points ahead.">
</picture>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/11-learning-still.webp">
  <img src="assets/scenes/11-learning.webp" width="100%" alt="The pawn stands at the foot of a staircase of chessboard squares that climbs into the dark, lighting up one step after another.">
</picture>

## What I'm learning next

*Open questions*

**How do I check AI work well?** I want tests an agent can't talk its way around.

**How fast can search get on small hardware?** My indexer handles about 12 pieces of code per second. I was aiming for 30.

**When is fine-tuning worth it?** Sometimes better context solves the problem for less.

**What does SÁNAI look like on a phone?** I'm working on a mobile version with lessons that open offline.

<a id="contact"></a>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/scenes/12-close-still.webp">
  <img src="assets/scenes/12-close.webp" width="100%" alt="The pawn, now wearing a small crown, hops and lights the board red and blue beside the signature Karl Diether Ortega. Caption: Thanks for walking the board with me.">
</picture>

Thanks for reading. If you have a repetitive problem, or a role where this kind of curiosity is useful, I'd like to hear about it.

[Portfolio](https://2026.dtro.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/ditero/) · [karldietherortega@gmail.com](mailto:karldietherortega@gmail.com)

<sub>The lettering is set in [Allo](https://github.com/joshpuckett/allo) by Josh Puckett. SÁNAI, Gios and Party Arena appear as real recordings and screenshots with sample data. Everything else was modelled and rendered for this page.</sub>
