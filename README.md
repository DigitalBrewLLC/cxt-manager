# cxt-manager (Archived)

**This project is on pause.** Not abandoned—just waiting for the right time to return.

---

## What Happened

I started cxt-manager in late 2025 with a clear frustration: every time I started a new conversation with an AI coding assistant, I was the "context monkey", re-explaining my project, repeating architectural decisions, restating constraints across multiple AI tools. The AI had no memory between sessions, and I was tired of being the bridge.

The vision was simple: **"Git for AI Context."** Version control for your AI's project memory. A `.cxt/` folder with structured markdown files that any AI could read. Something portable, tool-agnostic, and developer-owned.

The vision shifted a few times in its short life and then I realized the very tools I was using to build this had already solved my pain points.

---

## Why I'm Pausing

**Cursor solidified Plan Mode and Ask Mode.** These features now handle exactly what I was trying to solve—systematic context management and planning directly in the IDE. The friction I was fighting against is being addressed at the platform level.

**Claude introduced "Open in Cursor."** This button exports conversation context directly to the IDE in markdown format—precisely what cxt-manager was trying to accomplish manually. AI tools are starting to integrate with each other to solve the context problem.

**Agents and MCPs matured.** My understanding of AI-assisted development has deepened significantly. I've explored agent architectures, Model Context Protocol servers, and the broader infrastructure of human-AI collaboration. What I was building with cxt-manager was a user specific solution to a problem that's increasingly being solved at the infrastructure/platform level.

The tools caught up and leapfrogged over what I was building. A solution was built for my initial problem.

---

## What I Learned

**Context is everything.** The core insight remains true: AI assistants are only as good as the context they receive. The "context monkey" problem is real.

**Context Infrastructure** There's a difference between building tools *around* limitations and building tools that *extend* capabilities. cxt-manager was the a workaround for context that AI tools should handle natively.

**The ecosystem moves fast** Building developer tools in the AI space means accepting that platforms might absorb your use case. In fact, I often wondered if this tool would be better suited as a plugin or extension. Nonetheless, it's validation that the problem mattered.

**MCPs and agentic development are the future.** My exploration of Model Context Protocol servers and agentic workflows revealed a richer model of human-AI collaboration that goes beyond simple context files.

---

## What's Next

I'm not abandoning the concept. I'm stepping back to do more research and explore the current trends and issues that exist:

- **Context infrastructure** Protocols, not just files. Retrieval and synthesis, not just storage.
- **Human-AI collaboration patterns.** What role do humans play when AIs coordinate seamlessly? Do humans need to understand what AI is doing? Is this ignorance or abstraction?
- **What platforms won't solve.** Identifying gaps worth filling and what issues still remain once context drift is solved? 

---

## The Code

The original implementation remains here for reference:

- **[README.archived.md](README.archived.md)** — Full documentation of what was built
- **[FUTURE_VISION.md](FUTURE_VISION.md)** — Where the project was heading (MCP + Agent integration)
- **[core/](core/)** — Framework-agnostic library for context management
- **[cli/](cli/)** — The `cit` command-line tool

**Note:** The npm packages (`@cxtmanager/cli` and `@cxtmanager/core`) have been unpublished. The code was in alpha status and not production-ready. If you're interested in the approach, the source code remains available here.

---

Thanks to everyone who showed interest in this project. If you're solving similar problems, I'd love to hear about it.

---

## License

MIT License

Copyright (c) 2026 Digital Brew LLC

**Built by:** [Digital Brew LLC](https://www.digitalbrew.tech)
