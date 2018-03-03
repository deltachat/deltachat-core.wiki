**Strategy to allow reliable, parallel chat messaging through IMAP servers that may be shared with other chat or email clients (MUAs).**

- [ ] If not present, try to upload a (SIEVE) filter rule to the IMAP server that lets it save "Chat: " (and "Re: Chat: "?) messages directly into the chat folder (even when no chat client is online) to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and to avoid users getting notified twice, not only by delta chat but also by the email client).

- [ ] Scan all (not ignored) folders ONCE (on startup and network connection reestablished), to get new messages and update the known contacts.

- [ ] If DC's SIEVE filter is active, watch the chats folder...

- [ ] ...otherwise (DC's SIEVE filter is not active), fall back to...

- [x] ...watch the INBOX folder and let DC itself move the found chat messages into the chat folder, to at least move them away, even if double notifications in non-chat clients can not be avoided with this.

- [ ] If the DC's SIEVE filter is active, and not first in the list of filters to be processed (chat messages might get into other folders), notify the user about the false filter order, that some chat messages might get moved elsewhere and not be noticed by DC instantly, and (if there are not-ignored folders) fall back to short periodical scanning (30 min?) to get chat messages and update known contacts (Or create watches for all not-ignored folders?)...

- [ ] ...Else (all chat messages get into chat folder), scan INBOX after **adequately long** periods, just to update known contacts, and if there are non-DC SIEVE filters rules processed after DC's rules, and there are not-ignored folders, also scan them. (Or create watches for all not-ignored folders?)

- [ ] Have a custom-imap-folder-ignore-list (e.g. to ignore folders that contain forwarded messages, support topics, server specific spam folder etc.), to allow preventing that their addresses are added to the known (chat) contacts.
