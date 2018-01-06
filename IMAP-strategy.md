
- [ ] Upload a (SIEVE) filter rule to the IMAP server that immediately moves "Chat: " (and "Re: Chat: "? and DC originating) messages into the chat folder to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and mobile users getting notified not only by delta chat but also the email client).

- [ ] Scan all (not ignored) folders once, to populate the known contacts.

- [ ] If the SIEVE filter is active, watch only the chats folder...

- [ ] ...otherwise (SIEVE filter rule is not active) fall back to...

- [x] ...watch the INBOX folder and let DC move the found chat messages into the chat folder, to at least move them away, even if double notifications in non-chat clients can not be avoided with this.

- [ ] If the "Chat: " subject filter is active, but not first in the list of filters to be processed, notify the user about the false filter order, that some chat messages won't get picked up instantly, and fall back to periodical scanning of (not ignored) folders.

- [ ] custom-imap-folder-ignore-list (e.g. forwarded messages, support topics, server specific spam folder etc.), to prevent adding spam addresses etc. to the known contacts.
