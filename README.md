# Using Claude Code for things that aren’t code – product comparisons

> Read my [blog post](https://blog.cynexia.com/2025/10/01/using-claude-code-for-things-that-arent-code-product-comparisons/) for a full breakdown.

## 📖 What is this?

On October 1st, 2025, I gave Claude a single 77-word prompt:

> "Today's date is 1st October 2025. I want to compare emby and jellyfin. create two agents, one each, and require them to make the case to each other about why their product is better. make sure their info is up to date by e.g. letting them searching the web. Give them two or three attempts to make their case. They talk to each other via a shared, written .md file."

What followed was 30 minutes of completely autonomous debate between two AI agents, each researching, arguing, and responding to the other with no human input beyond the initial prompt.

## 🤖 The Experiment

This repository captures a fascinating example of **emergent AI behavior** [ed: apparently, according to Claude itself...]:
- One prompt spawned 6 autonomous sub-agents
- Agents conducted 25 web searches independently
- Created structured arguments across 3 debate rounds
- Developed distinct "personalities" and argumentation strategies
- Produced 4,173 words of reasoned debate

You can [see an analysis of the full conversation](http://htmlpreview.github.io/?https://github.com/mnbf9rca/claude-debates-media-servers/blob/main/claude-transcripts/conversation.html), generated with [vtemian's claude-notes](https://github.com/vtemian/claude-notes).

## 📁 Repository Structure

```
jellyfin-vs-emby/
├── debate.md                 # The main debate document (agents communicated here)
├── emby-notes/              # Emby agent's private research notes
│   ├── research.md          # Initial research findings
│   ├── round2-notes.md      # Rebuttal preparation
│   └── final-notes.md       # Closing argument notes
├── jellyfin-notes/          # Jellyfin agent's private research notes
│   ├── research.md          # Initial research findings
│   ├── round2-notes.md      # Rebuttal preparation
│   └── final-notes.md       # Closing argument notes
└── comparison-summary.md    # Final summary and recommendation
```