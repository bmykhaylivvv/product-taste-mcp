# Product Taste MCP

The website: https://producttaste.app/agents

> Product Taste MCP is a free server that teaches coding agents good design. It shows three directions, hands over finished parts, checks the page and says what to fix.

Free, with no account and no key. One line connects it to Claude Code:

```
claude mcp add --transport http producttaste https://producttaste.app/mcp
```

## The same request, without and with

> “Build a landing page for a small company that repairs old bicycles and sends them back like new. You post the bike in a box they send you. Make it look really good.”

| Without | With Product Taste MCP |
| --- | --- |
| <img src="https://producttaste.app/climb/bikes-without.webp" alt="A cream page whose headline ends in orange italics, with four facts in a row and four equal cards." width="420"> | <img src="https://producttaste.app/climb/bikes-with.webp" alt="A light green page with one large bicycle, half rusty and half new, and a dashed line that follows the box through four weeks." width="420"> |

One try each with the same smaller model and an earlier version of the server, on December 29, 2026, and nobody touched the pages. With a larger model the two were closer.

Three more pages, whole and side by side, with how we tested and what we’d still fix: https://producttaste.app/agents/side-by-side

## The facts

- Address: https://producttaste.app/mcp (streamable HTTP, no account, no key)
- Limits: 40 requests a minute, 600 a day

## Connect

### Claude Code

Run this in your project.

```
claude mcp add --transport http producttaste https://producttaste.app/mcp
```

### Claude

Open Settings, then Connectors. Add a custom connector and paste the address.

```
https://producttaste.app/mcp
```

### Cursor

Add this to .cursor/mcp.json. Cursor is called Grok Build since November 2026, and the file kept its name.

```
{
  "mcpServers": {
    "producttaste": { "url": "https://producttaste.app/mcp" }
  }
}
```

### Codex

Run this once.

```
codex mcp add producttaste --url https://producttaste.app/mcp
```

### Anything else

Any program that speaks MCP over HTTP takes the address. It needs no key.

```
https://producttaste.app/mcp
```

## All 17 tools

### Before it builds

- `plan_redesign`: Plan a redesign. Three different directions for your product, each with a picture and an idea from its own field. Pick one, and your agent gets the colors, fonts, sizes and finished screens to measure itself against. For example: “Redesign our landing page.”
- `find_screens`: Find screens to learn from. Screens of real products that do one thing very well, with what to notice. For example: “Show me calm screens with a lot of data.”
- `find_components`: See how others built it. Real pricing tables, menus, forms and more, with their type, colors and sizes measured. For example: “How do good products show three plans?”
- `suggest_fonts`: Suggest fonts. Free fonts that fit your product, how to set them, and where each one fails. For example: “Which font fits a bakery?”
- `suggest_icons`: Suggest icons. Free icon sets that fit your product, with the sizes they were drawn for and what their license asks. For example: “Which icons fit a calm banking app?”

### While it builds

- `find_parts`: Get finished parts. Complete pieces such as a date picker, a chart or a list of files. They work on phones and take on your colors and fonts. For example: “Add a date picker for hotel nights.”
- `design_guide`: Look up exact sizes. How large, how far apart and how fast, for phones and wide screens. Also a small photo studio that turns a few lines into a picture with true light and shadow. For example: “How tall should this button be?”
- `ux_guide`: Look up how it should behave. How forms, dates, search, tables, waits and risky buttons should work, each rule with the case or study behind it. For example: “We need a sign-up form with a birthday.”
- `text_hierarchy`: Order the text. Which text should lead, which should step back, and by how much. For example: “Everything here looks equally important.”

### When it’s built

- `check_design`: Check the design. Reads the code for 37 habits that make a page look generated or hard to use, and names the three fixes that help most. For example: “Check this page and fix what looks generic.”
- `finish_design`: Finish it. A script that measures the finished page in your own browser, and the order in which to clean up. For example: “It’s nearly there. Clean it up.”

### For the words

- `plan_words`: Plan the words. What to ask first, then how to write the headline, the button and the rest. For example: “Write the text for our home page.”
- `check_words`: Check the words. Scores your text and shows which three lines to rewrite. For example: “Does this sound like a person?”

### For decisions

- `ask_library`: Ask a product question. Real cases close to your question, each with its numbers and its catch. For example: “Should we ask for a card before the trial?”
- `read_piece`: Read one case. The whole story, with its sources. For example: “Tell me more about the second one.”
- `suggest_tests`: Suggest tests. Published experiments near your goal, and how many people your own test needs. For example: “What should we test on the sign-up form?”
- `research_ideas`: Plan the research. Three ways to find out if an idea is right, with the questions to ask people. For example: “Should we add a streak?”

Every tool only reads. None of them can change your project, open your files or visit an address you send. We don’t store what you send.

It also brings three prompts: `redesign`, `words` and `climb`, which improves a page in rounds until it stops getting better.

## Questions

### What is Product Taste MCP?

A free service that coding agents connect to. It gives them what they lack in design: a plan before they build, finished parts, exact sizes, and a check afterwards. It also answers product questions from real decisions and experiments, with the sources. MCP is the common way for agents to use outside tools.

### Which agents can use it?

Claude, Claude Code, Cursor (now called Grok Build) and Codex, and any other program that connects to MCP servers over HTTP. Nothing gets installed on your computer.

### Is it free?

Yes. You need no account, no key and no card. Up to 40 requests a minute and 600 a day are fine, and making one page better takes about ten.

### How does it stop a page from looking AI-made?

Agents fall back on the average of everything they’ve seen. Here, your agent sees three directions with pictures before it writes code, and builds on an idea that belongs to your product. It puts its own page beside finished ones and says what’s weaker. Then the check looks for 37 habits that give such pages away, and your agent fixes the worst ones first.

### Will it replace the design I already have?

No. If your project has its own fonts, colors and components, those stay, and everything new is fitted to them. Without a design of your own, you choose one of three directions to start from.

### How is it different from a component library?

A library gives you parts. This also helps your agent decide which part belongs on the page, what to leave out, and when the page is finished.

### Do I need an agent to use Product Taste?

No. Everything on this website is made to be read and looked at, and every element has a prompt you can copy by hand.
