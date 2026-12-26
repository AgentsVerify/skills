# AgentsVerify skills

Verify email addresses, clean prospect lists before outreach and find valid contacts on catch-all domains. These four skills help your AI assistant interpret [AgentsVerify](https://agentsverify.dev) results and decide which contacts to keep.

## Install

Use the [Skills CLI](https://skills.sh/docs/cli) to choose the skills and assistants you want.

```sh
npx skills add AgentsVerify/skills
```

To install just the bulk workflow, run `npx skills add AgentsVerify/skills --skill bulk-email-verification`.

Already using the [AgentsVerify Claude plugin](https://github.com/AgentsVerify/claude-plugin)? It includes these same skills and the MCP connection.

## Connect for live verification

You can compare existing exports or interpret saved results you provide with the skills alone. To verify new addresses or retrieve jobs from your workspace, add the following remote MCP server in your assistant and sign in to AgentsVerify when prompted.

```text
https://api.agentsverify.dev/mcp
```

The skills installer adds instructions only. Your assistant needs remote MCP support with OAuth for the live connection. New checks send the selected addresses to AgentsVerify and use workspace credits. Reading saved results is free. The service keeps verification history in your workspace until you delete it.

## Try a workflow

| Skill | Example request |
| --- | --- |
| [Email verification](skills/email-verification/SKILL.md) | Verify this address and tell me whether to keep it for outreach. |
| [Bulk email verification](skills/bulk-email-verification/SKILL.md) | Verify the email column in my CSV. Show me how many unique contacts passed and prepare a send list. |
| [Catch-all email verification](skills/catch-all-email-verification/SKILL.md) | Which addresses on catch-all domains passed verification? Separate them from the unresolved ones. |
| [Compare email verifiers](skills/compare-email-verifiers/SKILL.md) | Compare these two exports on the same addresses. How many usable contacts did each find, and what did each valid contact cost? |

[Setup guide](https://docs.agentsverify.dev/integrations/mcp) · [Email verification benchmark](https://agentsverify.dev/leaderboard) · [Privacy](https://agentsverify.dev/privacy) · [Support](mailto:support@agentsverify.dev)
