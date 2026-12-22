# micr-research

`micr-research` checks outside sources for your coding agent, including web pages, GitHub, Reddit, X, Hugging Face, and video or audio. You use it by talking to your agent in plain English.

## First run

Ask any research question after installing the skill. At the end of the first answer, the agent lists any missing tool areas and offers to set them up. You can accept all of them, pick a few, or skip setup. The agent installs what it can and only asks when a sign-in or key is needed. If you skip setup, say "set up micr-research" later.

## Choosing a depth

| | Quick lookup | Deep | Ultra |
| --- | --- | --- | --- |
| **What it does** | Checks one or a few sources directly. | Runs sustained multi-source work and verifies claims against primary sources. | Independent researchers work in parallel, a separate evaluator compares their reports, and waves repeat until further waves stop improving the answer. Much slower and uses many more model tokens than Deep. |
| **When to use it** | Facts, dates, versions, quotes, or simple comparisons. | Multi-part questions, many primary sources, or conflicting claims. | Complex decisions where you want independent verification and can wait longer. |
| **How to ask** | The default for most questions, such as "When was the latest ripgrep release?" | Starts when you ask, or by itself when needed, and the agent says so first. Say "no deep research" to prevent it. Example: "Deep research how mobile carriers handle international eSIM roaming." | Starts only when you ask, such as "Ultra research whether moving a 20 TB warehouse from Redshift to ClickHouse lowers total cost." |

## Choosing providers

Tell your agent which providers to use or avoid, and it remembers your choices:

- "Only use Brave for search from now on."
- "Never start hosted research jobs."
- "Go back to the default providers."

You can also limit one task only, such as "Use only Brave for search on this question."

## When something fails

If a provider fails, the agent tries the next allowed one. When none is left, it stops, tells you what is missing, and asks before using a provider you excluded.

## Costs and privacy

Public web search and page reading can work without any account. X posts need no installation or account through x.md, and Reddit works without an account through an archive.

Hosted research jobs from Parallel, Context.dev, and Gemini Deep Research are optional and separate from Deep and Ultra, which both work without them. They run on the provider's servers and may cost money. Gemini Deep Research must store your request on Google's servers, and Google estimates roughly $1 to $3 for a standard job. The agent never buys credits or enables billing without permission.

The skill never writes API keys into its own config file. Saved choices live in `~/.config/micr-research/config.json`.

## Changing setup later

Say "set up micr-research" any time to add missing tools, or ask to set up a single area like Reddit or GitHub. You can also ask "how do I use micr-research?" any time.
