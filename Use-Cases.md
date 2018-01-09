**Missing Options that block the delta chat usability for the typical use cases.**

(Here, the selection only shows the implementation status.)

independent configuration options
- [ ] 1) show browse-able (...) Email Log (formerly contact requests) in chat list (show by default with option to hide?)
- [ ] 2) consider unknown senders for chats (not only known contacts)
- [ ] 3) automatically open (browse-able) chats (instead of serial prompting)
- [ ] 4) ignore lengthy (email) messages (default max. chat message length to 400) => Don't ask to open chat and don't move message to chat folder (also adjust SIEVE filter).
- [ ] 5) notify only about "new and unread" messages (Instead of any new message), even if already read on by other user/client (disabled by default, to avoid unreliable notifications for users that still have some parallel POP client configured.)
- [ ] 6) notify only about unread new messages (ignore new but already read elsewhere)

general features
- [ ] option to move email messages that appear in a chat by mistake back to the "(...) Email Log"
- [ ] option to dismiss a message as spam (https://github.com/deltachat/deltachat-android/issues/240)

special rules

(introduce some rules that don't need any user configurations, checkboxes below)

----
Example use-Cases and their configurations

**chat and email** (handle both email and chat, full MUA mode)
* enable 1) browse-able Email Log, or 3) automatically open browse-able chats
* enable 2) consider unknown senders


**chat only** (share account with classic email clients (MUAs) WITHOUT disturbing each other)
* disable 1) browse-able Email Log (MUA sphere)
* optionally enable 4) ignore lengthy (email) messages
- [ ] requires a SIEVE filter set up on the IMAP server, to avoid double notifications and flooding MUAs with chat messages. https://github.com/deltachat/deltachat-core/issues/60


**sender specific chat/email**  (prompt and (sender specific) rules determine thread handling)
* optionally enable 4) ignore lengthy (email) messages with a max. chat message length of zero, to only chat with specific contacts
- [x] sender specific rules to never assume a chat (overrides general settings),
- [ ] sender specific rules to always open a chat (overrides general settings)
- [ ] custom-imap-folder-ignore-list (e.g. to ignore forwarded messages, support topics, etc.)
* optionally enable 1) browse-able Email Log (specific deny rules direct new emails/messages there instead of prompting)
* disable 4) ignore long (email) messages

**specific messages**
- [x] prompt/open chat if a known sender wrote using delta chat (override for sender specific "never assume a chat")
- [ ] prompt/open chat if a known sender used a subject beginning with "Chat: " (case insensitive) (override for sender specific "never assume a chat")
- [ ] Allow *known contacts* to send a message beginning with an "ALERT" or "ALARM" subject (case insesitive) to  override general muting (but not the per contact and whole system muting?). To allow paging for really important messages but being able to block.
- [ ] Allow the sender to suppress paging the receiver when sending low priority, silent (status) messages. Any idea for an intuitive method here, anyone? Maybe using braces "(Chat:)" or a subject not beginning with "Chat:"  from a known chat contact sent with a chat program? "Silent Chat:"?
  
----
Usage Variants

**multi-user** (email account is shared and message status gets changed to "read" by other users, or POP clients)
* enable 5) notify only about unread new messages



-----
Corresponding issue https://github.com/deltachat/deltachat-android/issues/229

https://github.com/deltachat/deltachat-android/issues/49#issuecomment-335565565 Original discussion for possible rules and UI ideas that provide the facts to users.
