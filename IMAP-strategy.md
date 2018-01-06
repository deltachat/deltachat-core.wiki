
- [ ] Upload a (SIEVE) filter rule to the IMAP server that immediately moves "Chat: " (and "Re: Chat: "? and DC originating) messages into the chat folder to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and mobile users getting notified not only by delta chat but also the email client).

- [ ] Watch the chats folder, in order to make it work with above filter rule.

- [x]  Periodically scan all folders (except spam) to get chat messages that might have been moved by other (client) filters etc, and to collect known addresses.

- [ ] make the folders that are never scanned configurable, to allow provider adjustments that prevent adding spam addresses etc. into the known addresses.



- [ ] If above (SIEVE) filter rule is not active...

- [x] Watch the INBOX folder and let DC move the found chat messages into the chat folder, to at least move them away even if notifications in non-chat clients can not be avoided.



- [ ] If the "Chat: " subject filter is not first in the list of filters to be processed notify the user about the filter order, that some chat messages won't get picked up instantly, and fall back to periodical scanning of (not ignored) folders.


