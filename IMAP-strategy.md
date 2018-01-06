
- [ ] Upload a (SIEVE) filter rule to the IMAP server that immediately moves "Chat: " (and "Re: Chat: "? and DC originating) messages into the chat folder to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and mobile users getting notified not only by delta chat but also the email client).

- [ ] Scan all (not ignored) folders ONCE, to populate the known contacts.

- [ ] Configuration option to repeat scanning all (not ignored) folders to update the known contacts after adequately long periods (daily?), only if other (SIEVE) filter rules exist in addition to DC's SIEVE filter.

- [ ] If DC's SIEVE filter is active, watch only the chats folder...

- [ ] ...otherwise (SIEVE filter rule is not active) fall back to...

- [x] ...watch the INBOX folder and let DC move the found chat messages into the chat folder, to at least move them away, even if double notifications in non-chat clients can not be avoided with this.

- [ ] If the "Chat: " subject filter is active, but not first in the list of filters to be processed, notify the user about the false filter order, that some chat messages won't get picked up instantly, and fall back to short periodical scanning of (not ignored) folders for chat messages.

- [ ] Have a custom-imap-folder-ignore-list (e.g. for forwarded messages, support topics, server specific spam folder etc.), to prevent adding their addresses to the known contacts.
