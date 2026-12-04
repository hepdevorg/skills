---
name: hep-chat
description: Use hepos Chat to find a repository channel, read messages, or explicitly share an omp session’s progress in a thread.
---

# hepos Chat

Chat is invite-only in QA. Start at [the QA console](https://app.chat.qa.hep.dev/) once the pilot is deployed. For local device enrollment, send the person to `/skill:join-hep-chat`. Device enrollment and personal Chat sign-in are separate.

1. **Choose the destination.** Confirm the QA workspace and repository with the person. In the console, connect GitHub and open the repository channel. If an authorized repository does not have a channel, ask a workspace member who can link it. For a terminal inventory, use `hep chat --env qa --workspace "$WORKSPACE_ID" device channels --json` with an already enrolled device. A missing channel is not permission to use another identity.
2. **Open the thread.** Open the root message’s thread in the console. In the URL, `/channels/<channel-id>?thread=<root-id>` gives the channel and root IDs. The channel is for the shared timeline; replies and local-agent progress go in the thread.
3. **Attach and share only on request.** In omp with the [Chat extension](https://github.com/hepdevorg/hep-cli/pull/79) loaded, the person runs `/attach-hep-chat WORKSPACE_ID CHANNEL_ID ROOT_ID`, confirms the destination, and uses `/share-hep-chat-progress` to write and confirm a note. Share only the text they review. Keep transcripts, prompts, tool output, file paths, environment data and credentials local. Use `/detach-hep-chat` in that same session when finished. Detaching stops new delivery; it does not erase messages already shared.

Check `hep chat device --help` before using a device subcommand. An older build may not include attachment, inventory or progress. If the command or the QA service is unavailable, report the missing prerequisite; do not claim the action succeeded.
