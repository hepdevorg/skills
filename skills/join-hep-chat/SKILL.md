---
name: join-hep-chat
description: Enroll this terminal as a hepos Chat device in a QA workspace.
disable-model-invocation: true
---

# Join hepos Chat

Use `/skill:join-hep-chat` in omp when you want to enroll this terminal. The join command enrolls a device, not a session or a repository.

1. Ask for the intended QA workspace UUID and a device label, unless the person supplied both. Use a short label such as `Office laptop`, not a path, credential, or personal identifier.
2. If the [Chat extension and its trusted `hep` helper](https://github.com/hepdevorg/hep-cli/blob/73f750b283fb3eef8d08af963c309fef4e2d383b/README.md#qa-chat-device-and-local-omp-attachment) are configured, have the person run `/join-hep-chat WORKSPACE_UUID Office laptop` in omp and confirm the destination. Otherwise, have them run the equivalent command in their terminal:

   ```sh
   hep chat --env qa --workspace "WORKSPACE_UUID" device join --name "Office laptop"
   ```

   Keep the verification code and token out of chat and agent transcripts.

3. In Accounts, select the same workspace and confirm the code shown in the terminal. Verify enrollment in that same terminal:

   ```sh
   hep chat --env qa --workspace "WORKSPACE_UUID" device status
   ```

   Enrollment is complete only when `status` succeeds for that workspace and shows the expected device. If QA or the OS credential store is unavailable, stop there; do not substitute a personal sign-in or a different workspace.

To revoke the device and its Accounts grant, use `hep chat --env qa --workspace "WORKSPACE_UUID" device disconnect`. For channels and threads, see [hep-chat](../hep-chat/SKILL.md).
