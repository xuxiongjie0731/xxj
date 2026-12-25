# Review report

## Scope and sources

- **Product and platform:** DeepSeek Harness Web UI, hosted locally and used in a desktop browser.
- **Reader:** Students and junior developers using DeepSeek Harness for the first time.
- **Review scope:** `user-guide.md`, section **Check the result**, only the bullet beginning “At least one named package or directory”.
- **AI tool and date:** WorkBuddy, 25 December 2026.
- **Request limits:** Review one supplied passage, propose a small wording improvement, preserve product facts and exact UI labels, and do not claim that a product test passed.

Sources used to check the product facts:

- [DeepSeek Harness repository](https://github.com/deepseek-ai/deepseek-harness)
- [Official DeepSeek Harness Web UI guide](https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart)

## AI review and my decision

**Original passage**

> At least one named package or directory matches the selected workspace.

**Actual AI suggestion**

> At least one package or directory named in the summary matches a folder you can open in the selected workspace.

**Decision: Revise and accept.** The suggestion makes the check more observable, but it should also require the reader to verify the agent's description rather than only match a folder name.

**Final wording saved in `user-guide.md`**

> At least one package or directory named in the summary matches a folder you can open in the selected workspace, and its description is accurate.

**Reason:** The revised sentence gives the reader two concrete actions: open the named folder and compare its actual role with the summary. It does not change the product, task, command, UI label, filename, or link.

**Impact check:** The task name, prerequisites, UI labels, relative links, and FAQ answers remain unchanged. No other document update is required for this wording change.

## Feedback and checks

### Session 7 peer feedback

The classmate's comment was:

> The content is clear, and the questions are well chosen. I suggest reading through it once more to check the English wording and formatting. Good job!

The response prepared for the PR Conversation was:

> Thank you for the thoughtful review and positive feedback! I’ll read through the FAQ once more to check the English wording, Markdown formatting, and the README link. If I find anything that needs correction, I’ll commit the changes to the same `add-faq` branch and update this PR. Thanks again for your time!

**Session 7 PR URL:&#x20;**<https://github.com/xuxiongjie0731/xxj/pull/1>

### Verification record

| Check                           | Status     | Evidence or limitation                                                                                                                                                         |
| ------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Official source check           | Passed     | The official Web UI guide confirms **Choose workspace**, the unavailable composer before workspace selection, **Settings → Models**, and model availability without a restart. |
| Relative-link check             | Passed     | Ten relative Markdown links across the seven required project files were checked locally on 25 December 2026; zero failures were found.                                        |
| AI suggestion comparison        | Passed     | The original, suggestion, decision, final wording, and impact check are recorded above.                                                                                        |
| Live DeepSeek Harness task test | Not tested | This review used the documents and official sources, not a live DeepSeek Harness session or an API key.                                                                        |
| GitHub main-branch verification | Not tested | Complete this check after uploading the final files and merging the relevant changes.                                                                                          |

## Limits

- The repository owner still needs to run the documented task in a non-sensitive test workspace and update the task-test row with the actual result. If it remains untested, retain `Not tested` and the exact reason.
- Add the actual Session 7 merged PR URL and confirm that the recorded response matches the response visible in that PR.
- Product facts were checked against official documentation, but DeepSeek Harness is in developer preview and may change.
- No full AI chat transcript is included; this report records the relevant suggestion, decision, evidence, and limitations.
