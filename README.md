# Portfolio with AI

Three slash commands and three skills for the HCAI workshop **Build and Deploy your portfolio with AI**, taught by Rupa Chaturvedi at [Human Centered AI Institute](https://hcaiinstitute.com).

## Install in Claude Code

Open Claude Code in your project folder and run these two commands:

```
/plugin marketplace add hcaiinstitute/portfolio-with-ai
/plugin install portfolio-with-ai@portfolio-with-ai
```

(Replace `hcaiinstitute` with the actual GitHub username Rupa shares in the workshop if it is different.)

That installs the plugin and gives you three new slash commands.

## How to use

### `/positioning`

Develops your portfolio positioning. The skill reads your LinkedIn, resume, and existing portfolio, then produces a tagline, sub-tagline, and structured bullets covering your strengths, specialty, what to highlight, and what kind of role you want next.

Run this first. The output (`positioning-brief.md`) is the foundation for everything that follows.

### `/case-study`

Turns your rough notes on one project into a structured case study. The skill reads your `positioning-brief.md`, picks the right lens for the kind of designer you are, and writes a title, a one-line summary, four sections, the outcome, and a list of gaps to fill. It never invents numbers.

Run it once per project. Each case study is saved as its own file in a `case-studies` folder.

### `/creative-direction`

Develops the creative direction for your site: typography, color, layout, motion, voice, and structure. Three pathways are supported.

You can articulate the feeling in your own words and have the skill translate it into design vocabulary. You can share three to five inspiration links across up to three sites. You can upload or link to a design system you admire. You can also mix pathways.

The output (`creative-direction.md`) becomes the spec for the Claude Code build session.

## Author

Rupa Chaturvedi, Founder, [Human Centered AI Institute](https://hcaiinstitute.com).
