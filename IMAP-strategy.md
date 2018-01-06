
- [ ] If not present, upload a (SIEVE) filter rule to the IMAP server that immediately moves "Chat: " (and "Re: Chat: "?) messages into the chat folder (even when chat client is offline) to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and to avoid users getting notified twice, not only by delta chat but also by the email client).

- [ ] Scan all (not ignored) folders ONCE, to populate the known contacts.

- [ ] Configuration option to repeat scanning all (not ignored) folders to update the known contacts after adequately long periods (daily?), only if other (SIEVE) filter rules exist in addition to DC's SIEVE filter.

- [ ] If DC's SIEVE filter is active, watch only the chats folder...

- [ ] ...otherwise (SIEVE filter rule is not active) fall back to...

- [x] ...watch the INBOX folder and let DC move the found chat messages into the chat folder, to at least move them away, even if double notifications in non-chat clients can not be avoided with this.

- [ ] If the "Chat: " subject filter is active, but not first in the list of filters to be processed, notify the user about the false filter order, that some chat messages won't get picked up instantly, and (if there are not-ignored folders) fall back to short periodical scanning (30 min?) to get chat messages and update known contact (Or create watches?)...

- [ ] ...Else, If all non-DC active SIEVE filters are processed later, (if there are not-ignored folders) only do a daily scan to update known contacts. (Or create watches?)

- [ ] Have a custom-imap-folder-ignore-list (e.g. to ignore forwarded messages, support topics, server specific spam folder etc.), to prevent adding their addresses to the known contacts.
