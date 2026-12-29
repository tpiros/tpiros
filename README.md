# Tamas Piros

I build AI agents in TypeScript, break them on purpose and teach engineers how to tell what went wrong. I lead Developer Relations Engineering at Storyblok.

**[Read my free book](https://tpiros.dev/ai-engineering-for-web-developers/) · [Run the examples](https://github.com/tpiros/ai-engineer-book) · [Talks and workshops](https://tpiros.dev/speaking/)**

## Three experiments you can try

### [Would you ship an integration that failed 16 of 17 checks?](https://tpiros.dev/blog/open-responses-compliance-suite/)

I ran the Open Responses suite against four API configurations. One passed just a single check and still completed a streamed tool call. Try the TypeScript client and see which questions a compliance score leaves unanswered.

### [What survives when you stop an MCP server mid-task?](https://tpiros.dev/blog/stateless-mcp-tasks/)

Start a simulated deployment, take one replica offline and watch the task stall. The database remembers the task. The timer that was supposed to advance it died with the process.

### [Where should a coding agent stop and ask?](https://github.com/tpiros/cityjs-athens-2026)

In this workshop you build an agent loop, give it tools and add checks. The final exercise takes a GitHub issue through a sandboxed fix and a human approval step before a pull request opens.

## Projects

- [Kitsune](https://github.com/tpiros/kitsune) records agent actions in SQLite and runs code in Docker. Watch tool calls arrive in the browser console.
- [MCP Apps](https://github.com/tpiros/mcp-apps) shows how a chart inside Claude can fetch a regional breakdown without another model call.
- [Gemma Search](https://github.com/tpiros/embeddinggemma-browser-search) searches audio, video, images and notes locally in the browser.

[More experiments](https://tpiros.dev/blog/) · [Get in touch](https://tpiros.dev/contact/)
