# DeepSeek Harness Web UI FAQ

This FAQ answers three common questions about the locally hosted DeepSeek Harness Web UI. It supplements the [quick start](quick-start.md) and [user guide](user-guide.md); the complete task steps remain in those guides.

## What should I do if the browser does not open automatically?

Copy the URL printed in the terminal and open it in your desktop browser. The local Web UI uses `http://127.0.0.1:3080` by default.

A local launch normally opens the default browser, but the printed URL is the reliable starting point if it does not. Keep the `dsh` process running while you use the Web UI.

## Why is the session composer unavailable?

A fresh Web UI has no selected workspace. Select **Choose workspace**, add the project directory where you started `dsh`, and select that directory.

The session composer remains unavailable until a workspace is selected. If the agent later describes unexpected files, check both the directory used to start `dsh` and the workspace you selected.

## Do I need to restart the server after saving my DeepSeek API key?

No. Open **Settings → Models**, enter your DeepSeek API key, and save it. The model route becomes usable immediately without restarting the server.

If the route is not available, return to **Settings → Models** and confirm that the correct key was entered and saved. Never include the real key in documentation, commits, or screenshots.

## Source check

Product facts and interface labels were checked against the following official sources on 25 December 2026:

- [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness)
- [Official Web UI guide](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart)

DeepSeek Harness is in developer preview. Task results should still be verified in the version installed on your computer.
