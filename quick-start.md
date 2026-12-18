# Start DeepSeek Harness Web UI and Configure a DeepSeek Model

## Goal

By the end of this guide, you will have a locally running DeepSeek Harness Web UI and a saved DeepSeek model configuration. This is the first core task in the DeepSeek Harness documentation project.

DeepSeek Harness is in developer preview, so commands and interface labels may change. If your screen differs from this guide, check the official Web UI guide linked at the end.

## Before you start

You need:

- A computer with **Node.js** installed, including the `npx` command.
- A **DeepSeek API key** from [platform.deepseek.com](https://platform.deepseek.com/).
- A desktop browser and an internet connection.
- A non-sensitive directory that you can use for this test.

Keep the API key private. Do not include it in terminal commands, documentation, commits, or screenshots.

## 1. Prepare a test directory

Open a terminal and run:

```sh
mkdir dsh-quick-start
cd dsh-quick-start
```

Starting from a dedicated directory keeps this test separate from your personal files. DeepSeek Harness uses the invoking directory as its default filesystem location, although a fresh Web UI does not select a workspace automatically.

## 2. Start the Web UI

In the same terminal, run:

```sh
npx @deepseek-ai/dsh web
```

Leave the terminal process running. For a local launch, the command starts the Web UI at `http://127.0.0.1:3080` by default and normally opens it in your default browser.

If the browser does not open, copy the URL printed by the command and paste it into your browser.

**Check:** The DeepSeek Harness Web UI opens, and the `dsh` process remains running in the terminal.

## 3. Configure the DeepSeek model

1. In the Web UI, open **Settings → Models**.
2. Enter your DeepSeek API key in the DeepSeek model settings.
3. Save the configuration.

The model route becomes usable immediately; you do not need to restart the server.

**Check:** Your DeepSeek API key is saved in **Settings → Models**, and the DeepSeek model route is available.

## Success check

You have completed this task when all of the following are true:

- The Web UI is accessible at the local URL printed by `dsh`.
- The terminal process is still running.
- The DeepSeek API key has been saved under **Settings → Models**.
- The DeepSeek model route is available without a server restart.

You can now stop the local server with `Ctrl+C` if you want to finish the test. Choosing a workspace and running a repository-summary task are separate tasks and are not required for this quick start.

## Troubleshooting

| Problem | What to do |
|---|---|
| The terminal does not recognize `npx`. | Install Node.js, close and reopen the terminal, then try the command again. |
| The browser does not open automatically. | Copy the URL printed in the terminal. The default local address is `http://127.0.0.1:3080`. |
| The local URL does not open. | Check that the original command is still running and inspect the terminal for an error message. |
| The DeepSeek model route is not available. | Return to **Settings → Models**, confirm that the correct API key was entered, and save the configuration again. |

## References

- [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness)
- [Official Web UI guide](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart)

The prerequisites-before-steps structure and the final success check are adapted from the [GitHub Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world).
