# AI Literacy for College Students

A single file tutorial that teaches college students how to use AI well: how it works, what it gets wrong, how to prompt it, the ethics of using it, how to study with it, and how to disclose AI use.

**Live:** https://spc-ilab.xyz/ai-literacy/
**Built at:** the Innovation Lab at St. Petersburg College

## What is inside

- 6 modules, 23 sections, 20 quizzes
- Hands-on LLM simulators in Module 1: next-token prediction with temperature, compression losing detail, and a model-size calculator
- A Live Practice Lab with three modes: Free Practice, Prompt Critic, and a Socratic Tutor that answers questions with questions
- An AI Use Disclosure tool, inspired by the SAID tool developed at San Jose State University, with a printable disclosure certificate
- A 12 term glossary with hover definitions, and a discipline customizer in the Live Practice Lab that tailors prompt examples to a student's field, with copy buttons so students can paste an example straight into the lab
- Progress, notes, and quiz results saved in the browser, plus printable module certificates and a My Progress summary

## Framework alignment

Aligned with the U.S. Department of Labor AI Literacy Framework (Training and Employment Notice 07-25, February 13, 2026). Alignment noted November 2026. The framework is voluntary guidance; the tutorial is aligned with it, not certified or endorsed by the Department of Labor. A framework map on the tutorial's home page shows how each module lines up with the framework's five content areas; the seven delivery principles are summarized in the faculty note on the same page.

## How the lab works

The tutorial is one self contained `index.html` (React via CDN, no build step). Everything works by just opening the file, except the interactive AI features: the Live Practice Lab and the AI feedback generator call a small lab service.

- The page posts to a relative endpoint, `/ai-literacy-lab/api`.
- On spc-ilab.xyz that endpoint is served by a Python service on the Innovation Lab's own Linux box, which passes requests to a local model (Ollama, `qwen3:8b`). No API key, no per use cost, and student prompts never leave the lab's hardware.
- Replies take a while by cloud standards, roughly 10 seconds to 2 minutes, because the model runs on a CPU-only box. The page allows up to 4 minutes and retries once.
- Anonymous usage events (page views, module opens, section completions) are logged on the same box. Lab request times are logged too, without any prompt or reply content.

**Hosting the file somewhere else:** if you copy `index.html` to another host, including GitHub Pages, change the one `WORKER_URL` line near the top of the script to the full address `https://spc-ilab.xyz/ai-literacy-lab/api`, or the lab features will not connect from that host. Everything else works as-is.

## Student data

Progress is stored in the student's own browser under the localStorage key `ai-literacy-v1`. Nothing about a student's progress, notes, or feedback is kept on a server. The tutorial's Clear saved data button wipes it.

## Updating the tutorial

There is exactly one tutorial file. The canonical source is kept in the Innovation Lab workspace (`ai-literacy-local-lab/tutorial-restyle.html`, with `build_restyle.py` recording how it was produced from the original file). To publish an update:

1. Copy the current file to `index.html` in this repo and to the site's `/ai-literacy/` folder on the Linux box.
2. Verify the live page loads, a module opens, and the lab answers.
3. Keep the copies identical. Divergent versions caused real confusion in December 2026; one file, two homes.

## History

- **December 26, 2026:** Added the three LLM simulators to Module 1 (compression and model size in "What is a Large Language Model?", next-token prediction in "How Does It Generate Text?") ahead of the GitHub Pages publish.

- **2025:** Original tutorial published on GitHub Pages. The lab ran through a Cloudflare Worker to Claude Sonnet 4.5, paid from a small API credit.
- **November 2026:** A second version added the Department of Labor framework material and a site matched design.
- **December 4, 2026:** Anthropic retired Sonnet 4.5 (November 30), which took the lab down. The lab moved to the Innovation Lab Linux box on the local `qwen3:8b` model, and both versions were hosted there.
- **December 8, 2026:** Revised with Chad's AI literacy definition leading a new "Our Approach" section; the framework material slimmed to the five competencies, with the detail kept as a collapsed reference; the seven delivery principles moved into the faculty note; a three-step Explore AI Uses activity added to Module 5 (AI for Learning); the discipline customizer moved into Prompt Engineering, with copy buttons on the example prompts; Prompt Engineering tagline changed to "Learn to communicate with machines."
- **December 8, 2026 (follow-up):** "Our Approach" became a collapsible accordion; framework links added (TEN 07-25 PDF and infographic); the discipline panel moved inside the Live Practice Lab section only.
- **December 8, 2026 (round 3):** "Our Approach" accordion now starts closed; the framework links moved up into the Secretary of Labor quote paragraph in "Framework in short"; the discipline panel became a slide-in side drawer in the Live Practice Lab (practice-mode chooser now sits at the top of the section); Module 5's activity links straight to the Live Practice Lab (deep link, Module 3 opens on that section); each step of the Module 5 activity is interactive (tappable field chips, pick-a-task cards with a "Try this task in the Lab" button, write-in reflection boxes); the section tabs now wrap instead of scrolling sideways.
- **December 8, 2026 (round 4):** Module 5 section tabs renamed to short labels (Study Uses, When NOT to Use AI, Skills, Creative Partner, Personalization, Explore AI Uses) and the tabs row is centered; the Explore activity's Step 1 is now single-select, and picking a field makes the Consider prompt, the Step 2 tasks, and the Step 3 reflection questions specific to that field (generic versions show with nothing picked); the Live Practice Lab shows a "← Back to Explore AI Uses" link at the top when the student arrived there from the activity. Follow-up polish the same day: the Step 1 heading follows the picked field, and the activity keeps the student's field, task, and reflection answers when they return from the Lab (the third reflection question stays the same across fields on purpose — it is Chad's core question).
- **December 8, 2026 (round 5):** Step 3 of the Explore activity gained a "Save reflections to my notes" button: it appends the student's answers (with the field and task) to the section's Your Notes box, which auto-saves like all notes and is retrievable from My Progress and the printed progress summary. Before this, the answers lived only on the page and a reload lost them. The helper line next to the button was reworded the same day so it does not imply the reflections auto-save — saving takes a tap; only once the answers are in the Your Notes box are they saved automatically.
- **December 8, 2026 (round 6):** The Live Practice Lab gained a second "← Back to Explore AI Uses" link below the prompt window, in the "I tried it / Skip for now" row, so mobile users don't need to scroll up to find the one at the top. It is mobile-only (shown at 640px and below); on desktop the top link is already visible. Same behavior as the top link: returns to the Explore AI Uses activity with the student's picks intact.
- **December 5, 2026:** Consolidated to a single tutorial. The surviving design is the original tutorial's layout and flow, recolored in the website's palette and fonts, with the framework material included. The original design is archived at https://spc-ilab.xyz/ai-literacy-v1/.

## Credits and license

Developed by Chad Mairn with AI assistance from Claude (Anthropic). The AI lab now runs on a local model with assistance from Merlin, the Innovation Lab's Muse agent.

MIT license. See `LICENSE`.
