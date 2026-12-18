# DeepSeek Harness Web UI Documentation

Session 4 individual project proposal

## Product and platform

- **Product:** DeepSeek Harness (`dsh`), an open-source agent harness developed by DeepSeek AI.
- **Platform:** The locally hosted Web UI, used in a desktop browser. A user starts it with Node.js and `npx @deepseek-ai/dsh web`; the default local address is `http://127.0.0.1:3080`.
- **Product stage:** Developer preview. Commands and interface labels will be checked again before the final submission because the product may change.

## Target reader

Students and junior developers who are trying DeepSeek Harness for the first time. They can install Node.js, run one terminal command, and obtain a DeepSeek API key, but they have not configured an agent harness or completed a Web UI session.

## User tasks

1. **Start the Web UI and configure a DeepSeek model** — the first core task.
   - Start the Web UI with the documented npm command.
   - Open **Settings → Models**, enter a DeepSeek API key, and save it.
   - Confirm that the model route is available without restarting the server.
2. **Choose a workspace and run a repository-summary task.**
   - Select **Choose workspace** and add the project directory used to start `dsh`.
   - Start a session and send: `Summarize this repository and identify its main packages.`
   - Review any approval request and confirm that the agent returns a repository summary.

These tasks form one continuous first-use workflow: prepare the product, then complete a safe, observable task.

## Scope

### Included

- Prerequisites: Node.js, a DeepSeek API key, a desktop browser, and a non-sensitive test repository.
- Starting and opening the local Web UI.
- Configuring the DeepSeek model route.
- Selecting a workspace and running the first repository-summary task.
- Basic approval, safety, and troubleshooting guidance related to these two tasks.

### Excluded

- Building DeepSeek Harness from source.
- Plugin development, Python or TypeScript SDK use, and advanced CLI profiles.
- Desktop installation, public deployment, and multi-agent workflows.
- General prompt-engineering or agent-architecture theory.

### Safety boundaries

- Use a disposable or non-sensitive repository for task testing.
- Never place a real API key in documentation, commits, or screenshots.
- Read approval requests before allowing file edits or command execution.

## Document plan

| File or directory                     | Planned content                                                                               | Milestone                          |
| ------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------- |
| `README.md`                           | Product, reader, task scope, proposal, document plan, and tool rationale                      | Session 4                          |
| `practice/github-repository-guide.md` | Safe copy of the earlier GitHub practice tutorial                                             | Session 4                          |
| `quick-start.md`                      | Task 1: start the Web UI and configure a DeepSeek model                                       | Session 5                          |
| `user-guide.md`                       | Task 2: choose a workspace, run the summary task, and interpret the result                    | Session 6                          |
| `assets/`                             | Cropped, purpose-driven screenshots with consistent filenames and relative links              | Sessions 5–8                       |
| `faq.md`                              | Problems such as an unavailable composer, missing model configuration, and approval questions | Session 7                          |
| `review-report.md`                    | Peer feedback, formatting checks, link checks, and observed task-test results                 | Session 7                          |
| `AGENTS.md`                           | Constraints for AI-assisted revision: preserve scope, commands, and verified UI labels        | Session 8                          |
| Final package                         | AI-assisted revision, repeated task testing, and all source files                             | Session 8; submit before Session 9 |

## Verification plan

- **Formatting:** Preview every Markdown file and check headings, lists, tables, and code blocks.
- **Navigation:** Open every document link and image; verify filenames, relative paths, and capitalization.
- **Procedure:** Test both tasks in a clean, non-sensitive workspace and record the date and product version.
- **Evidence:** Capture only screenshots that answer a specific reader question, and hide credentials or private paths.
- **Revision:** Record accepted changes, unresolved facts, and the checks performed after each revision.

## Tool choice

I will use a Markdown editor to write and preview the documentation, and GitHub to store versions, review changes, and share the project. Screenshots and short captions will show the relevant Web UI controls, while relative links will connect the documents and images. I may use AI to suggest clearer wording, but I will verify every command, UI label, link, and task result against the product before accepting a change.

## Earlier practice

The earlier tutorial is preserved at [practice/github-repository-guide.md](practice/github-repository-guide.md).

## Official references

- [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness)
- [Official Web UI guide](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart)

Product facts and interface labels in this proposal were checked against these sources on 18 December 2026.
