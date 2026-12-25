# DeepSeek Harness Web UI User Guide

This guide continues the DeepSeek Harness quick start. It covers one related task beyond starting the Web UI and configuring a model. No images are required; the checks use observable text and files in your own test workspace.

## Choose a workspace and run a repository-summary task

### Goal

Select a non-sensitive project workspace and ask DeepSeek Harness to summarize the repository and identify its main packages or directories. This task lets you confirm that the agent is working in the location you intended.

### Before you start

You need:

- A running DeepSeek Harness Web UI with a saved DeepSeek model configuration. Complete [quick-start.md](quick-start.md) first if necessary.
- A small, non-sensitive test repository with a README and one or more source directories.
- Permission to read and use that repository for this test.

Do not use a repository containing passwords, API keys, private customer data, or other confidential material. This task only needs a summary; it does not require file edits.

If you started `dsh` in the empty `dsh-quick-start` directory from the quick start, stop that process with `Ctrl+C`. Open a terminal in your test repository's root directory and start the Web UI again:

```sh
npx @deepseek-ai/dsh web
```

Confirm that the DeepSeek model route is still available before continuing.

### Steps

1. **Open the workspace selector.**

   In the Web UI, select **Choose workspace**. A fresh Web UI has no selected workspace, and the session composer remains unavailable until you select one.

2. **Add and select the test repository.**

   Add the project directory where you started `dsh`, then select it as the workspace. Use the test repository's root directory, not a parent directory containing unrelated projects.

3. **Start a session.**

   After the workspace is selected, start a session in the Web UI. Confirm that the session composer is available.

4. **Request the repository summary.**

   Send exactly this instruction:

   ```text
   Summarize this repository and identify its main packages.
   ```

5. **Review any approval request.**

   The Web UI may ask before operations that require approval under the active permission policy. Read each request before responding. Do not approve file edits for this summary task; if the agent proposes an unexpected edit, decline it and ask for a read-only summary instead.

6. **Compare the answer with the actual repository.**

   Read the agent's summary and compare its package or directory names with the files in the selected workspace. If the answer is too general, send this follow-up:

   ```text
   List the files and directories you used to produce that summary.
   ```

### Check the result

You have completed the task when all of the following are true:

- The test repository is selected as the active workspace.
- The session composer is available after workspace selection.
- The agent returns a summary and identifies the repository's main packages or directories.
- At least one package or directory named in the summary matches a folder you can open in the selected workspace, and its description is accurate.
- You have reviewed any approval request and have not approved an unnecessary file edit.

### Troubleshooting

| Problem | What to do |
|---|---|
| The session composer is unavailable. | Select **Choose workspace**, add the project directory where `dsh` was started, and select it. |
| The agent describes unexpected files. | Check both the directory used to start `dsh` and the selected workspace; restart from the intended test repository if necessary. |
| The summary is too general to verify. | Ask the agent to list the files and directories it used, then compare that list with the workspace. |
| The agent requests an unrelated edit or command. | Decline the request and restate that you only need a read-only repository summary. |
| The DeepSeek model route is unavailable. | Return to [quick-start.md](quick-start.md) and check **Settings → Models**. |

## Reference

The workspace and task steps are based on the [official DeepSeek Harness Web UI guide](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart). Product labels and commands were checked against that guide on 18 December 2026; task results still need to be verified in your own workspace.
