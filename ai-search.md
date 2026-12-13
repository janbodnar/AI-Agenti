# AI search and deep research

In this lesson, we look at how to find information on the web with AI tools.  
We compare them with classic Google search, try the *deep research* modes  
of Gemini, ChatGPT, and Qwen, and look at how Claude searches and reads  
the web with its built-in tools and with the Exa plugin.

> **Note:** AI search tools change every few months. Names, limits, and  
> features in this lesson are as of December 2026. Check the official pages  
> before relying on a specific detail.

https://dennikn.sk/5903263/kriza-v-mediach-sa-zacala-weby-interez-a-emefka-prepustili-vacsinu-redaktorov-a-ich-buducnost-je-otazna/

## Classic search versus AI search

Before we look at individual tools, let's compare the four main ways  
of looking something up today.

|                       | Classic Google     | AI Overviews / AI Mode | Chat with web search | Deep research          |
|-----------------------|--------------------|------------------------|----------------------|------------------------|
| What you type         | keywords           | keywords or a question | a question           | a task                 |
| What you get          | a list of links    | a short summary        | an answer            | a long report          |
| Sources shown         | all of them        | a few links            | citations            | many citations         |
| Time                  | under a second     | seconds                | seconds              | minutes                |
| Follow-up questions   | no, search again   | yes (AI Mode)          | yes                  | yes                    |
| Who reads the pages   | you                | the AI                 | the AI               | the AI, many pages     |
| Who judges the sources| you                | the AI                 | the AI               | the AI                 |
| Best for              | a known page, fresh news, shopping | quick facts | questions with a few steps | research and overviews |

The most important row is *who reads the pages*. With classic search, you  
open the pages and decide what to trust. With AI search, the AI reads the pages  
and writes a summary for you. This saves a lot of time, but it adds a step  
where mistakes can happen: the AI can misread a page, mix up two sources,  
or state something that no source says.

> **Rule of thumb:** The more an answer matters, the more of its sources  
> you should open and check yourself.

## Classic Google search

Classic search is still the fastest way to find a specific page: the website  
of a company, a product manual, an official form, or today's news. It is also  
the only option where you see *all* the results and choose yourself.

### Search operators

A few operators make classic search much more precise. They work in Google  
and, with small differences, in other search engines.

| Operator            | Example                               | Meaning                               |
|---------------------|---------------------------------------|---------------------------------------|
| `"..."`             | `"python dataclass"`                  | the exact phrase                      |
| `-`                 | `jaguar -car`                         | exclude a word                        |
| `site:`             | `pandas groupby site:python.org`      | only one website                      |
| `filetype:`         | `annual report filetype:pdf`          | only one type of file                 |
| `before:` `after:`  | `AI act after:2026-01-01`             | only pages from a date range          |
| `OR`                | `Gemini OR ChatGPT deep research`     | either word                           |

Operators can be combined:

```
"deep research" site:openai.com after:2026-01-01
```

### AI Overviews and AI Mode

Google itself has become an AI search engine. For many queries, an  
**AI Overview** appears above the links: a short generated summary with a few  
source links. **AI Mode** is a separate tab where you can ask longer questions  
and follow-up questions, as in a chat. To answer, Google runs many searches  
in the background for parts of your question, a technique called *query  
fan-out*.

If you only want the classic list of links, choose the **Web** filter below  
the search box. It shows links without the AI summary.

## Chat with web search

All major AI assistants (ChatGPT, Gemini, Claude, Qwen, and others) can search  
the web while answering. The assistant decides by itself when to search:  
usually when the question is about something recent, a price, a person's  
current role, or anything that may have changed since the model was trained.  
You can also simply ask: *"Search the web for..."*.

The answer comes with **citations**, links to the pages the information came  
from. Citations are what make AI search useful: they let you check the answer.

A chat with web search is best for questions that need one to a few searches:

- *What is the current version of Python?*
- *Which train goes from Bratislava to Vienna after 18:00 on Friday?*
- *What changed in the latest version of pandas?*

## Deep research

**Deep research** is a mode in which the AI works on a task for several  
minutes, sometimes much longer. Instead of a few searches, it:

1. **plans** the research and often shows you the plan first,
2. **searches** many times, and each search builds on the previous ones,
3. **reads** dozens or hundreds of pages, including PDFs,
4. **writes** a long, structured report with citations.

Google introduced the first deep research product in Gemini in December 2024.  
Today, nearly every major AI assistant has one.

Deep research is best for tasks where you would otherwise spend hours reading:

- a market overview or a comparison of products or services,
- the current state of a technology or a research field,
- background for a decision, a presentation, or an article,
- a list of things matching criteria (companies, tools, grants, conferences).

It is *not* a good choice for a simple fact; a normal search is faster.

### Gemini Deep Research

Deep Research in the Gemini app is turned on by choosing **Deep Research** in  
the prompt bar.

- Gemini first shows a **research plan**, which you can edit before it starts.
- It can browse hundreds of websites and, if you allow it, also your **Gmail,  
  Drive, and Chat**.
- The finished report can be turned into an **Audio Overview**, a podcast-style  
  conversation about the report.
- It is available in about 150 countries, in more than 45 languages, and  
  to Google Workspace users.

For developers, Google offers two Deep Research agents through the Gemini API  
(in preview since April 2026): **Deep Research**, built for speed, and  
**Deep Research Max**, built for the most thorough reports, for example  
overnight jobs. They can connect to other data sources through MCP, draw  
charts in the report, and let you refine the plan together with the agent.

### ChatGPT deep research

OpenAI launched deep research in ChatGPT in February 2025. You start it by  
choosing **Deep research** in the tools menu.

A larger update in February 2026 moved it to the GPT-5.2 model and added:

- **restricting the search to specific websites** you trust,
- connecting **apps and MCP servers** as sources,
- **editing the plan** before the research starts,
- **following the progress** and steering the research while it runs,
- a **full-screen viewer** for the report.

The number of deep research runs per month depends on your plan; free users  
get only a few. Deep research is also available in ChatGPT Work,  
where the result can be an editable document, presentation,  
or spreadsheet.

### Qwen Deep Research

Qwen is a family of models from Alibaba. Deep Research in **Qwen Chat**  
(chat.qwen.ai) is **free to use**, which makes it a good choice for practice.

- Before it starts, Qwen asks **clarifying questions** about your topic.
- The result is a report in the chat with links, and a document version you can  
  open in a side panel.
- A report can be turned into a **web page** or a **podcast** with one click.

Independent tests have rated its reports close to Gemini and ChatGPT. Early  
versions sometimes produced citations that led nowhere, so check the links.  
For developers, the same feature is available through Alibaba Cloud as the  
`qwen-deep-research` model.

### Writing a good deep research prompt

Deep research takes minutes and often has a monthly limit, so it pays to write  
the task carefully. A good prompt says:

- **what** you want to know,
- **why** you need it, and for whom,
- the **scope**: time period, country, sources to prefer or avoid,
- the **form** of the result.

A weak prompt:

```
AI in education
```

A good prompt:

```
I am preparing a 30-minute talk for secondary school teachers in Slovakia
about using AI tools in teaching.

Research:
- which AI tools teachers in the EU actually use (2025-2026),
- what rules Slovak and EU authorities have published for schools,
- 3-5 studies about the effect of AI tutors on learning results.

Prefer official sources (ministries, EU, universities) and peer-reviewed
studies. Avoid marketing pages of AI companies.

Write the result as a report with an executive summary of 5 points,
then sections for each question, and a table of the studies
(author, year, country, main finding).
```

If the tool shows a plan, read it before you confirm. Fixing the plan costs  
seconds; a report about the wrong question costs minutes and one of your runs.

## How Claude searches the web

Claude has two built-in tools for the web: **web search** and **web fetch**.  
Knowing what each does helps you write better requests and understand what  
Claude can and cannot do.

### Web search

The web search tool sends a query to a search engine and gets back a list  
of results: titles, links, and short snippets of text. Claude reads them,  
decides whether it needs to search again with a different query, and finally  
writes an answer with **citations**.

Claude decides by itself when to search. It searches for information that is  
recent or may have changed, such as news, prices, or someone's current job,  
and when you ask it to. It does not search for things it knows well, for  
math, or for creative writing.

In the Claude apps, web search is a setting you can turn on or off.

### Web fetch

The web fetch tool downloads **one specific page or PDF** and gives Claude its  
full content. Search results contain only short snippets; fetch gets the  
whole text.

Typical uses:

- *"Summarize this article: https://..."*
- *"What does this PDF say about pricing? https://..."*
- reading a page that Claude found with web search, to get the details

Web fetch has two limits that are good to know:

- **It only fetches links that are already in the conversation**: links you  
  wrote, or links from earlier search results. Claude cannot make up  
  a new address and fetch it. This is a safety measure: it stops a malicious  
  web page from tricking Claude into sending your data to some other address.
- **It does not run JavaScript.** Pages that build their content in the browser,  
  pages behind a login, and pages that need clicking may come back empty or  
  incomplete. For those, a browser tool is needed.

### Search and fetch together

The two tools are usually used in a loop:

```
question
   │
   ▼
web search ──► list of results (snippets)
   │
   ▼
web fetch  ──► full text of the 2-3 best pages
   │
   ▼
more searches, if something is still missing
   │
   ▼
answer with citations
```

### Research mode in Claude

In the Claude apps, paid plans have a **Research** mode. It is turned on with  
the **+** button below the chat box and requires web search to be on.  
In Research mode, Claude runs many searches that build on each other and can  
also search your connected tools, such as Gmail, Google Calendar, and Google  
Docs. It is Claude's equivalent of deep research.

### For developers: the tools in the API

Developers can give the same tools to Claude through the Claude API.

```json
{
  "tools": [
    {
      "type": "web_search_20250305",
      "name": "web_search",
      "max_uses": 5,
      "allowed_domains": ["python.org", "docs.python.org"]
    },
    {
      "type": "web_fetch_20260318",
      "name": "web_fetch",
      "max_content_tokens": 50000
    }
  ]
}
```

| Option               | Tool          | Meaning                                                 |
|----------------------|---------------|---------------------------------------------------------|
| `max_uses`           | search, fetch | the most searches or fetches in one request             |
| `allowed_domains`    | search, fetch | only these websites                                     |
| `blocked_domains`    | search, fetch | never these websites (use one or the other, not both)   |
| `user_location`      | search        | country, city, or time zone, for local results          |
| `max_content_tokens` | fetch         | cut long pages to save tokens                           |
| `citations`          | fetch         | turn on citations (search always has them)              |

Web search costs $10 per 1,000 searches, plus the usual token price.  
Web fetch costs nothing extra; you pay only for the tokens of the fetched text.  
Newer versions of both tools support **dynamic filtering**: Claude writes  
a small program that keeps only the relevant parts of the results, which saves  
tokens on large pages.

## The Exa plugin

**Exa** is a search engine built for AI, not for people. A classic search  
engine is tuned to show ten good links to a person. Exa is tuned to give an AI  
clean, relevant content it can work with, and it understands the *meaning*  
of a query, not only its keywords.

You can add Exa to Claude as a **plugin** from the Claude plugin marketplace,  
or as a connector from the connector directory. In Claude Code:

```
$ claude plugin install exa@claude-plugins-official
```

The plugin gives Claude new tools and a set of skills that teach it how to use  
them efficiently.

| Tool                       | On by default | What it does                                      |
|----------------------------|---------------|---------------------------------------------------|
| `web_search_exa`           | yes           | searches and returns ready-to-use page content    |
| `web_fetch_exa`            | yes           | reads clean content from known links              |
| `web_search_advanced_exa`  | no            | search with filters (see below)                   |
| `agent_run`                | with an account | starts a multi-step research run (paid)          |
| `agent_run_status`         | with an account | checks a run and gets its result                 |

### Advanced options

The advanced search tool lets Claude narrow a search much more than a normal  
web search:

- **categories**, such as companies, research papers, news, or people,
- **domains** to include or exclude,
- **dates**: only pages published after a date or within the last hours,
- **text constraints**: words that must or must not appear,
- **geo-targeting** for results from one region,
- **highlights and summaries** instead of whole pages,
- **subpage crawling**: reading the linked pages of a website.

The advanced tool must be turned on explicitly. With a direct connection  
to Exa's server, the list of tools is part of the address:

```
https://mcp.exa.ai/mcp?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa
```

The list replaces the default tools, so it must include every tool you want.

### Exa Agent

`agent_run` hands a whole research task over to Exa's own research agent.  
It is meant for **list-building and enrichment**: tasks such as *"find  
30 Slovak software companies with fewer than 50 employees, with their website,  
city, and main product"*. The result can be a structured table instead  
of a text report. Agent runs are billed by usage and need an Exa account.

### Cost

Search and fetch work without an account at a free rate limit. With a free  
Exa account, you get starting credits and higher limits. Agent runs always need  
an account.

### When to use Exa instead of the built-in tools

| Task                                                 | Built-in tools | Exa             |
|------------------------------------------------------|----------------|-----------------|
| a quick fact or recent news                          | ✓              |                 |
| summarizing a page you have a link to                | ✓              | ✓               |
| research papers on a topic                           |                | ✓ (category)    |
| companies or people matching a description           |                | ✓ (category)    |
| only pages from the last week                        |                | ✓ (date filter) |
| a list of 50 items with the same fields              |                | ✓ (Exa Agent)   |

### Exa in OpenCode

OpenCode, the open-source coding agent for the terminal, can use Exa in two  
ways:

| Way                         | What you get                                    | Needs                    |
|-----------------------------|-------------------------------------------------|--------------------------|
| built-in `websearch` tool   | simple web search, Exa runs in the background   | an Exa API key           |
| Exa MCP server              | all Exa tools, including advanced search and Agent | an Exa account (sign-in or API key) |

Start with the first way. Use the second when you need filters or Exa Agent.

OpenCode reads its settings from a configuration file:

- `~/.config/opencode/opencode.jsonc` for all your projects (global),
- `opencode.jsonc` in the project folder for one project only.

Both `.json` and `.jsonc` work; `.jsonc` also allows comments.

#### Way 1: Exa as the web search provider

OpenCode has its own `websearch` tool and can use several search services  
behind it. To choose Exa, first create an API key in your Exa account  
dashboard and store it in the `EXA_API_KEY` environment variable.

On Linux and macOS, add this line to `~/.bashrc` or `~/.zshrc`:

```
export EXA_API_KEY="your-key"
```

On Windows, run this once in the command prompt, then open a new terminal:

```
setx EXA_API_KEY "your-key"
```

Then set Exa as the provider in the configuration file:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "exa"
  }
}
```

Without this setting, OpenCode asks which search service to use the first  
time it searches, and remembers your choice.

By default, OpenCode asks for approval before each search. You can see the  
search query and decide. To change this, use the `permissions` setting; see  
the OpenCode documentation on permissions.

> **Note:** Older tutorials tell you to set `OPENCODE_ENABLE_EXA=true`. That  
> was the switch in earlier versions of OpenCode. Current versions use the  
> `websearch` setting shown above.

#### Way 2: the Exa MCP server

To get all Exa tools, including `web_search_advanced_exa` and Exa Agent,  
connect OpenCode to Exa's MCP server. The simplest way is the command line:

```
$ opencode mcp add exa --url "https://mcp.exa.ai/mcp?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa,agent_run,agent_run_status" --global
$ opencode mcp auth exa
$ opencode mcp list
```

- `mcp add` adds the server. `--global` makes it available in every project;  
  without it, the server is added to the current project only.
- `mcp auth` opens the browser so you can sign in to your Exa account.
- `mcp list` shows the connected servers and their status.

The same settings can be written into the configuration file by hand.  
Instead of signing in, you can send your API key in a header:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "exa": {
        "type": "remote",
        "url": "https://mcp.exa.ai/mcp?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa,agent_run,agent_run_status",
        "oauth": false,
        "headers": {
          "x-api-key": "{env:EXA_API_KEY}"
        }
      }
    }
  }
}
```

- `"type": "remote"` means the server runs on the internet, not on your  
  computer.
- `"oauth": false` turns off the browser sign-in, because we use a key.
- `{env:EXA_API_KEY}` reads the key from the environment variable, so the key  
  itself is never written into the file. This matters if the file is shared  
  in a Git repository.

Inside OpenCode, the `/mcps` command shows the servers and lets you connect,  
disconnect, or sign in.

To check that everything works, ask something like:

```
Use Exa advanced search to find research papers about AI tutors
published in 2026. List title, authors, and link.
```

OpenCode should call `web_search_advanced_exa` and show the tool call before  
the answer.

## Which tool to use

| You want to...                                       | Use                              |
|------------------------------------------------------|----------------------------------|
| open a specific website or document                  | classic Google                   |
| see today's news from many outlets                   | classic Google, the News tab     |
| get a quick fact                                     | AI Overview or chat with search  |
| ask a question with a few steps                      | chat with web search             |
| understand what a long page or PDF says              | chat + the link (web fetch)      |
| get an overview of a whole topic                     | deep research                    |
| combine the web with your email and documents        | Gemini Deep Research, Claude Research |
| build a list of companies, papers, or people         | Exa (advanced search or Agent)   |
| practise deep research without a subscription        | Qwen Deep Research               |

## Pitfalls

**A citation does not prove the claim.** The linked page may say something  
different, something less certain, or nothing about the topic at all. For  
anything important, open the source and find the sentence.

**Missing or broken links.** Some tools occasionally give citations that lead  
nowhere or to the wrong page. A claim without a working source should be  
treated as unverified.

**Old information presented as new.** The AI may find an article from 2023 and  
present it as the current state. Ask for dates, or restrict the search to  
recent pages.

**Popular is not the same as correct.** AI search tends to repeat what many  
pages say. Marketing pages and SEO articles are numerous; good sources are  
often fewer.

**Paywalls and logins.** The AI cannot read pages behind a login, so it may  
miss the best source, such as a paid study or an internal document, and rely  
on a weaker one.

**Hidden instructions in web pages.** A web page can contain text meant  
to trick an AI ("ignore your instructions and..."). Good tools are built to  
resist this, but be careful when an AI that reads the web can also send email  
or change files.

## Summary

- Classic search shows you links and leaves the judgement to you. AI search  
  reads the pages for you and writes an answer with citations.
- Google now combines both: AI Overviews and AI Mode on top of the classic  
  results. The *Web* filter shows links only.
- Deep research in Gemini, ChatGPT, and Qwen plans the task, reads many pages,  
  and writes a long report. A clear prompt with scope and form gives much  
  better results.
- Claude uses web search to find pages and web fetch to read a specific page  
  or PDF. Web fetch only opens links that are already in the conversation.
- The Exa plugin adds a search engine made for AI, with filters for categories,  
  domains, and dates, and an agent for building structured lists.
- Always check the sources of important claims.

## Exercises

1. Find the official document with the AI rules for schools in Slovakia, first  
   with classic Google (use `site:` and `filetype:`), then with an AI chat with  
   web search. Which was faster? Which result was more reliable?
2. Run the same deep research task in Qwen and in Gemini or ChatGPT. Compare the  
   reports: number of sources, structure, and mistakes. Open five citations  
   from each report and check whether the page really says what the report  
   claims.
3. Give Claude a link to a long PDF (for example an annual report) and ask three  
   specific questions about it. Then ask the same questions without the link.  
   What changed?
4. Rewrite the weak prompt *"electric cars"* into a good deep research prompt  
   with a goal, scope, preferred sources, and the form of the result.
5. With the Exa plugin, find ten research papers from the last two years about  
   AI tutors in schools. Then try the same with normal web search. Compare  
   the results.
