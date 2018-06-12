**Programming (coding) strategy for reliable, non-disturbing chat communication through IMAP server accounts that allows multiple chat or email clients at the same time (parallel MUAs), and using as few battery as possible.**


Corresponding issue: https://github.com/deltachat/deltachat-core/issues/117

## Requirements

Not all IMAP servers can provide all relevant features:

  * IMAP-idle/push notifications (PUSH)
  * notifications for multiple folders using IMAP-idle/push or [notify](https://tools.ietf.org/html/rfc5465) (2xPUSH)
  * server based message filtering (SRV_FILTER)
  * configration interface for MUAs to manage server based message filtering (SIEVE)

## Approach

Make use of the server features when available, otherwise fall back to a behavior that works as best as possible.

## Goals

* DC messages should cause a notification in DC as soon as possible.

    (Possible with PUSH and 2xPUSH.)

* Multiple DC instances on the same account should work nicely together.

    (Possible with 2xPUSH, or an alternative marking+moving (AltMarkMove) scheme for chat messages.)

* DC and other MUAs on the same account should work nicely together.

    (Requires 2xPUSH, to avoid falling back to the alternative marking+moving (AltMarkMove) scheme.)

* DC messages should not cause a notification in other MUAs like K9, Thunderbird etc.

    (Requires SRV_FILTER.)


## Limitations

If no server based filtering can be configured (automatically, by an admin or the user), incoming chat messages may trigger disturbing notifications in classic email clients. (And would require to configure all those clients to ignore chat messages.)

## Implementation Design

### setup (first start after installation)

- [x] If the folder `DeltaChat` does not exist, neither in the root nor under `INBOX<separator>`, try creating the folder in the root folder. If creation fails try prepending `INBOX<separator>`. (https://github.com/deltachat/deltachat-core/issues/47)

- [ ] Allow the user to select the desired Email-Chat permission mode: (May just be link to the "Select Email-Chat permission mode" modal.)

```
Email-Chat Permission Mode

Usually, only email messages from your approved contacts, including those in 
your address book, appear as new incoming chats. 

Delta Chat can check your emails on the server to automatically determine 
your approved email receivers (i.e. to which you've sent emails yourself, 
and to whom you've seen those sending to).

(Link: List of scanned and ignored folders)

   * No, do not go through the email headers on the server.
     (Whitelisting, strictly manual additions of chat partners.)

   * Continuously check for newly approved contacts. (Default)
     (Your email usage automatically approves contacts.)

   * Instead, allow **ALL** incoming emails to open new chats.
     (Blacklisting, may get noisy, you can only block individual contacts.)
```
The first two options enable MsgSCAN. For further configuration consequences see https://github.com/deltachat/deltachat-core/wiki/Use-Cases.

- [ ] Have a custom-imap-folder-ignore-list (for the user to let DC ignore e.g. folders that contain messages forwarded from a secondary address, concerning support topics, or in server specific spam folders etc.), to allow preventing that contained addresses are added to the approved (chat) contacts.

- [ ] Allow the user to select the message storage authority: (May just be link to the "Message Storage Authority" modal.

```
Message Storage Authority

* Server (Default. Deletions on server affect all clients, allows replication on multiple clients)

* Local (Deletions on server do not affect this client, allows a longer local history)

```

### (re-)inits (at startup if network is available & on [Connection state changes](https://stackoverflow.com/questions/6169059/android-event-for-internet-connectivity-state-change))

- [ ] Determine the server's capabilities to enable any corresponding deltachat support:
  * PUSH (disabled/false/true)
  * 2xPUSH (disabled,false,IDLE,NOTIFY)
  * SIEVE (disabled/false/true)

- [ ] **ToDo first** (for quickly working notifications): If 2xPUSH is not supported, set AltMarkMove to true.

- [ ] Determine "Email-chat server filter rules".
  Have filter statements looking for:
  * Header `Chat-Version` exists and value is not `false`
  * Header `References` containing "mr.thread" (classic MUAs answering chats)
  * According to 4) from https://github.com/deltachat/deltachat-core/wiki/Use-Cases#missing-options:

    Body `length < x characters`

  With AltMarkMove, set filter actions to flag chat messages as "seen" (read/presented). (Prevents notifications popping up in classic MUAs about every chat line and receipt.)

  Otherwise, let the server filters move (deliver) chat messages directly into the chat folder.


- [ ] If SIEVE is available
  * Ensure the current "Email-chat server filter rules" block is inserted at the beginning of the active filter on the IMAP server (if necessary, move block to beginning). The filters direct "Chat: " (and "Re: Chat: "?) messages directly into the chat folder (even when no chat client is on-line), to prevent non-chat email clients like thunderbird or K-9 from getting flooded with chat messages and return receipts (and to avoid users getting notified twice, not only by delta chat but also by the email client). And remove any deltachat filters that are only processed later (not first in list).

  * Otherwise, inform the user/admin, to manually configure the "Email-chat server filter rules".

- [ ] If MsgSCAN is true and the OS is not in data saving mode, scan (not ignored) folders for changes (new email header data) ONCE, to update the list of approved email receivers ("known contacts").

- [ ] re-init push subscriptions:


### push subscriptions

- [ ] If 2xPUSH is not false or disabled, watch both the INBOX and the DeltaChat folder using the determined method.

- [x] Otherwise, and if PUSH is true, watch only the INBOX (watching a single INBOX folder is supported by most servers, is most efficient, and still allows multiple clients to properly track current message states with AltMarkMove)



### Message Handling

- [ ] Have a way to exempt the chat message detection when the header `Chat-Version` equals `false`. (Allows preventing DC clients to move the message into the chat folder again, after using the...

- [ ] ...option to move long email replies that evolved from a chat back to the inbox, flagged as not yet seen. (Second general feature in https://github.com/deltachat/deltachat-core/wiki/Use-Cases)

- [ ] If new chat message is detected in INBOX: If AltMarkMove is true, mark chat messages as "seen", ... 

  - [ ] ... else (AltMarkMove is NOT true), move the chat message into the chat folder. (Both actions are done as soon as possible, just in case that there are no server filters available, to minimize the issue that other MUAs notify upon finding the message in the INBOX.)

- [ ] **ToDo first** (for quickly working notifications): With AltMarkMove, consider *all chat messages in INBOX** as unread/not shown yet (i.e. notify and display as new, even if the "seen" flag is set), and consider only those messages as read that have already been moved into the chats folder. (Allows for notifications to work for new chat messages without disturbing email clients by configuring server filters.)
  - [ ] When chat clients see chat messages get deleted from INBOX, they may assume the message has been shown
  - [ ] To also allow for cross client deletions (with server storage authority), wait a second and check whether a deleted chat message in INBOX has reappeared in the chat folder, or has been deleted for good.

- [x] Notify the user about the new message.

- [x] ? If a new message is shown to the user, set the "seen" flag (in case it hasn't yet) and move the message into the chat folder (in case it hasn't yet). Messages might also be manually copied to INBOX, or server filters may not be available.

- [ ] When sending messages AND AltMarkMove is true, upload sent chat messages into INBOX with the "seen" flag set. (It maybe needed to first upload to chat folder, set flag, and move into INBOX, to avoid the flag to be ever unset?) This enables other chat clients to pick it up quickly through the push mechanism. Then move sent messages into the chat folder (again) after a 15 seconds timeout, or if a sent chat message with a timestamp more than 30 seconds ago is found (garbage collection).



### polling/scanning

- [ ] If the DC's SIEVE filter is active, and not first in the list of filters to be processed (chat messages might get delivered into other folders) and (if there are other not-ignored folders), notify the user "about the false filter order, that some chat messages might get moved elsewhere, DC needs to do polling, and not notice messages instantly", and fall back to **short periodical scanning** (5..30 min?) to get all chat messages and to update the known contacts from the email communication (Or better create watches for all not-ignored folders? IMAP-notify?) ...

- [ ] ...Else (most chat messages get delivered right into the chat folder), repeat scanning the INBOX only after **adequately long periods** (6h?, once a day?), to move chat messages that can not be catched by SIEVE rules and update the known contacts from any ongoing email communication. And only if there are also non-DC SIEVE filter rules present after DC's filter rules, and there are not-ignored folders that could hold new emails, also scan these possibly multi-GB of message folders (once a day ?). (Or better create watches for all not-ignored folders? IMAP-notify?)  (Scan folders only if not in data saving mode?)


### termination (network disconnection events)
- [ ] If the network is lost or turned off, close any stalled network connection and stop all re-connection and scanning attempts, to save battery


