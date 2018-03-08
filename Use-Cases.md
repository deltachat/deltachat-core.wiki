**Missing options that block delta chat usability for typical use cases.**

Corresponding issue: https://github.com/deltachat/deltachat-android/issues/229

Current default usage: The user needs to follow the Email Log to catch chat attempts by **unknown** contacts. For **known** contacts, incoming **new chats** are only opened after confirming an "Open Chat?" prompt.

(The following checkboxes are only there to track the implementation status.)

### Missing options

**independent configuration options**
- [ ] 1) Show "(...) E-Mail Log" (formerly contact requests) in chat list. Required to find chat attempts from not yet known senders. Default: show (Below the chat list scroll box (like a footer) on the main screen. Notification sound disabled by default.)

  (2) Chats with unknown contacts:
- [ ] 2.0) Prompt/open tentative chat for **all** messages. Default: off
- [ ] 2.1) Prompt/open tentative chat for **all email-chat compliant messages**. A convenience vs. noise option, allows to have chats without having to always look through the Email Log for new contact requests. Default: off (if on, one can only rely on a spam filter to prevent annoyances, once the email chat standard is commonly used by spammers)
- [ ] 3) Always open (browse-able) tentative chats (instead of serial prompting without an overview about pending chat attempts). Default: depends on ease of chat deletion:

  The serial prompting, and this option could be made obsolete with tentative chats: All not-yet-answered chats in the chat list could have an "X" button to remove the chat, and also and "X" button somewhere within not-yet-answered chats, for quick deletion of chat attempts after reading the message. Then on deletion, ask about always-deny/this-is-spam. Correspondingly, on first answering/opening a chat from the email log, ask about allow rules? Then the separate prompting mechanism and this config option 3) could be dropped again completely.

- [ ] 4) (not a requirement for V1.0) Ignore email messages exceeding a max. length (whitelisting). Also have max. chat message length field not counting attachments (default to 1000 chars?). => This delegates messages to be handled in other MUA: Don't ask/open chat and don't move message to chat folder (also adjust SIEVE filter accordingly), only show an envelope icon in existing chats as a link to the received email? Allows parallel, slower paced, elaborated E-Mail exchange without chat disturbance. Default: on if email log is hidden (assumes parallel MUA)? Anyway, allow to easily move email messages that falsely entered a chat back to email log (or to collapse to an icon).
- [ ] 5) Single-user multi-device hopping: Notify only about **unread new** messages (ignore new messages already read elsewhere). Default: off (Avoids unreliable notifications for users that still have some parallel POP client configured.)

**general features**
- [ ] option to move unrelated email messages that appear in a chat by mistake back to the "(...) Email Log" (https://github.com/deltachat/deltachat-android/issues/49)
- [ ] option to dismiss a message as spam (https://github.com/deltachat/deltachat-android/issues/240)

**special rules**

introduce some rules that don't need any user configurations (checkboxes below)


### Example use-Cases and their configurations

**handle all messages, chat and email** with deltachat (full MUA mode)
* enable 1) "browse-able Email Log", or 3) "always open browse-able chats"
* enable 2.0) "open chat for **all** messages"


**handle only chats** (account shared with parallel classic email clients (MUAs) WITHOUT disturbing each other)
- [ ] requires a SIEVE filter set up on the IMAP server, to avoid double notifications and flooding MUAs with chat messages. https://github.com/deltachat/deltachat-core/issues/60
* optionally disable 1) "browse-able Email Log" (once the user understands it, has a complete, limited list of chats, and is not looking for new chat requests anymore, since all emails are handled in the MUA)
* optionally enable 2.1) "consider all email chat compliant messages", to not have to look for new chat requests in the email log (on low-spam email accounts)
* optionally enable 4) "ignore lengthy email messages (whitelisting)"



**sender specific chat/email handling**  (prompt user and save rules to determine thread handling)
* optionally enable 4) "ignore lengthy email messages (whitelisting)" with a max. chat message length of zero, to only chat with specific contacts (unconditional whitelisting), or keep 4) disabled (blacklisting)
* When blacklisting, optionally enable 2.0) "open chat for **all** messages" to get prompted for a rule for every sender.
- [x] sender specific rules to never open a chat (black-outs, overrides general settings),
- [ ] sender specific rules to always open a chat (white-ins, overrides general settings)
- [ ] custom-imap-folder-ignore-list (e.g. to ignore forwarded messages, support topics, etc.)
* prossibly disable 1) "show (...) Email Log" (following the log may not be interesting if opening a chat for all not-blacklisted senders, or after being done with whitelisting)


**specific messages**
- [ ] always prompt/open chat if a **known** sender wrote a email chat standard compliant message (allows overriding  sender specific "never assume a chat for new emails" by sender actually using a chat messenger)
- [ ] prompt/open chat if a known sender used a subject beginning with "Chat: " (case insensitive) (override for sender specific "never assume a chat")
- [ ] Allow *known contacts* to send a message beginning with an "ALERT" or "ALARM" subject (case insensitive) to  override general muting (but not the per contact and whole system muting?). To allow paging for really important messages but being able to block.
- [ ] Allow the sender to suppress paging the receiver when sending low priority, silent (status) messages. Any idea for an intuitive method here, anyone? Maybe using braces "(Chat:)" or a subject not beginning with "Chat:"  from a known chat contact sent with a chat program? "Silent Chat:", "Whisper:" ?
  
----
Usage Variants

**multi-device hopping** (message status gets changed to "read" by other device)
* enable 5) "notify only about **unread new** messages" (ignore if newly seen but already read elsewhere)

Keep it disabled (default) when account is shared with other users, or POP clients, that that may change status to read, to avoid not getting notified if another email client already set the status to "read".


