Typical use cases, variants and related settings that delta chat might ideally support right out of the box.



----
Use-Cases
**chat and email** (handle both email and chat, full MUA mode)
* needs to show, promt (and optionally notify) on all new (non-spam) messages (not just known contacts)
* have no-chat-detection inbox/contact requests on main screen (chat list)


**chat only** (share account with classic email clients (MUAs) without disturbing each other)
* disable prompting for emails (long messages)
* hide/disable inbox/contact requests (MUA sphere)
* needs a SIEVE filter set up on IMAP server moving "Chat:" messages into the chat folder instead of the inbox and watching the chat folder, to avoid disturbing MUAs. This might also make sense as a general default for all use-cases, to avoid double notifications for messages.


**intermittent/configured chat/email**  (prompt and (sender specific) rules determine thread handling)
* also prompt on long (email) messages, if no specific rule is defined yet
* keep inbox/contact requests accessible/browsable (rules can direct new emails/messages there)

----
Variants
**multi-user** (email account is shared and status changed to "read" by other users, or POP clients)
* notify user on new messages (already read by others) instead of only "new and unread" (might be the default to avoid unreliable notifications for users that still use some pre-existing POP client configuration.



-----
Corresponding issue https://github.com/deltachat/deltachat-android/issues/229

See https://github.com/deltachat/deltachat-android/issues/49#issuecomment-335565565 and the following discussion for possible rules and UI ideas that provide the facts to users.
