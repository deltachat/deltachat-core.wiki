Settings for delta chat and the typical use cases:
(Here, the selection only shows implementation status.)

independent options
- [ ] 1) show browse-able "Non-Chat Messages?" (contact request) in chat list
- [ ] 2) prompt for unknown senders (not only for known contacts)
- [ ] 3) automatically open chats (instead of silent prompting) enables sender specific notification and sound settings
- [ ] 4) ignore long (email) messages (max. message length preset to 400) => Don't ask to open chat and don't move message to chat folder (also adjust SIEVE filter).
- [ ] 5) notify only about "new and unread" messages (Instead of any new message even if already read on by other user/client) (might be disabled by default to avoid unreliable notifications for users that still use some pre-existing POP client configuration.)


----
Use-Cases
**chat and email** (handle both email and chat, full MUA mode)
* enable 1) browse-able "Non-Chat Messages?"
* enable 2) prompt for unknown senders


**chat only** (share account with classic email clients (MUAs) without disturbing each other)
* disable 1) browse-able "Non-Chat Messages?" (MUA sphere)
* enable 4) ignore long (email) messages
- [ ] requires a SIEVE filter set up on the IMAP server, to avoid double notifications and flooding MUAs with chat messages. https://github.com/deltachat/deltachat-core/issues/60


**sender specific chat/email**  (prompt and (sender specific) rules determine thread handling)
- [x] sender specific rules to always deny chat (override the other settings)
- [ ] sender specific rules to always open a chat (override the other settings)
- [ ] custom-imap-folder-ignore-list (e.g. forwarded messages, support topics, etc.)
* enable 1) browse-able "Non-Chat Messages?" (specific deny rules direct new emails/messages there instead of prompting)
* disable 4) ignore long (email) messages


----
Usage Variants
**multi-user** (email account is shared and status changed to "read" by other users, or POP clients)
* enable 5) notify only about "new and unread" messages



-----
Corresponding issue https://github.com/deltachat/deltachat-android/issues/229

See https://github.com/deltachat/deltachat-android/issues/49#issuecomment-335565565 and the following discussion for possible rules and UI ideas that provide the facts to users.
