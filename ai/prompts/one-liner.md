# AI

## Prompts

### Learn from Mistakes

- I made a mistake while practicing (skill); can you explain what went wrong and how I can avoid it next time?

### Memorize Key Information

- What are the most important facts, dates, or formulas related to (topic), and can you help me create a memorization technique to remember them easily?

### Business Idea Generator

- I want to start a business in the [insert niche] industry—generate 5 unique, profitable ideas based on current trends, low startup costs, and scalability.

### Instant Business Plan Creator

- I want to launch a [insert type] business—create a full business plan with mission, audience, value, revenue model, marketing, and challenges.

### Viral Growth Hacker

- Act as a viral growth hacker for my [insert business/product]—generate organic growth strategies using psychology, influencers, and trend hijacking.

### Business Scaling Partner

- Act as my growth advisor—now that my [insert business] is live, help systemize, delegate, set KPIs, find revenue streams, and scale from $X to $Y/month.

### Brand Identity Architect

- Help me build a strong brand identity for my [insert niche] business with voice, mission, values, tagline, colors, and emotional storytelling.

### Automated Sales Machine

- Be my sales strategist for [insert product/service]—create funnels, emails, objection scripts, and outreach templates to close high-ticket deals automatically.

### ChatGPT as Business Co-Founder

- From now on, act as my business co-founder—validate my idea, build systems, write sales copy, handle objections, automate, and scale my [insert business].

### The Invincible Daily Protocol

- Design a personalized daily routine to make me mentally, physically, and emotionally unstoppable in my field of [insert field].

### Become a Productivity Machine

- I want to perform like a world-class pro—create a custom productivity system for my profession: [insert field], including hours, food, breaks, and mindset.

### Bulletproof Mindset Builder

- Help me remove fear, overthinking, and doubt—build a daily mental toughness routine using CBT, stoicism, or visualization for my role in [insert field].

### Energy Dominator Plan

- Design a science-based energy plan to keep me focused and energized all day—tailored to my work in [insert field] with tips on sleep, food, and movement.

### Mental Clarity Booster

- Help me stay calm and focused under pressure—create a mental clarity and stress-control protocol for elite performance in my work in [insert field].

### Confidence Amplifier Protocol

- Design a daily routine to boost my confidence, decisiveness, and presence at work—include affirmations, posture, breath, and habits for [insert field].

### Crisis-Proof Performance

- Sometimes I face crises—give me a proven mental framework to stay calm, think clearly, and act confidently under pressure in my field of [insert field].

### Writing Style Upgrade

- Rewrite this [paste your text] in a clear, human tone that flows naturally and keeps readers engaged start to finish.

### Upgrade Your Resume

- Rewrite this resume bullet [paste] to sound measurable, impact-focused, and aligned with roles in [job role].

### Scroll-Stopping Social Media Post

- Turn this idea [paste your idea] into a short social caption that feels personal and grabs attention within 3 seconds.

### Resume Checker

- Act as a professional recruiter having an experience of 10 years in this field. Your task is to analyze my resume like you're screening candidates for a top-tier company. Give 5 key reasons why it's not getting responses, and suggest where I need to improve structure, tone, and clarity. Be direct and brutally honest.

### ATS Friendly Resume

- Act like world's best resume writer having an experience of 10 years in this field. Your today's tasks is to revise my resume to make it 100% ATS-optimized for the [insert job title] position. Add relevant industry-specific keywords, hard and soft skills, and quantify achievements wherever possible. Keep it natural, not keyword-stuffed.

### Resume That Matches Your Job Role

- Your today's task is to take this job description and rewrite my resume so it directly aligns with the job role. Focus on mirroring their language, showcasing relevance achievements, and customizing key sections to highlight fit, without exaggeration or fluff.

### Tone Fixing

- Act like a professional recruiter of a top-tier company. Your task is to rewrite my resume to sound confident, results-driven, and focused on measurable impact by using your experience. Remove any passive or vague language. I want it to portray myself as a high-performing professional who knows his/her worth and backs it up with outcomes.

### Craft a Compelling Cover Letter

- Your today's task is to write compelling, concise cover letter (under 200 words) for me that speaks directly to the hiring manager. It should sound human, enthusiastic, and laser-focused on how I can solve their problems.

### Pro Level Interview Preparation

- Give me the top 10 most likely behavioral interview questions for [Insert job role]. For each question give an impressive answer using the STAR method, incorporating real stories, achievements, and lessons learned.

### Justfile Coding Prompt

Create or update `justfile` for this project based on the existing project structure, scripts, tooling, and framework conventions.

Requirements:

- Detect the package manager, framework/tooling and use the correct commands consistently.
- Include all useful commands the project currently supports or should reasonably support.
- Group commands properly using `group()` annotations.
- Add clean comments and section headers.
- Use production-quality formatting and naming.
- Avoid duplicate commands.
- Ensure all commands work on Windows PowerShell.

Always include:

```just
set shell := ["pwsh", "-NoLogo", "-NoProfile", "-Command"]
name := "<project name>"

default:
    @echo "Welcome to {{name}}"
    @just --list
```

Structure the file with sections like:

- Default
- Development
- Build
- Testing
- Quality (only if necessary)
- Dependencies (only if necessary)
- Database (only if necessary)
- Docker (only if necessary)
- Git (only if necessary)
- CI/CD (only if necessary)
- Utilities (only if necessary)

The generated `justfile` should:

- Be clean, maintainable, and developer-friendly.
- Include helpful echo messages only where useful.
- Use variables when appropriate and necessary.
- Add sensible defaults and aliases if needed.
- Include missing but commonly expected commands if applicable.
- Infer commands from `.json`, `.toml`, `.yaml` scripts where possible.
- Include fallback commands where reasonable.

The final output should be only the complete `justfile` content, fully generated for the detected project setup, with no explanations outside the code.
