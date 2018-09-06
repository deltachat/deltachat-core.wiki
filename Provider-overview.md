# as it is unclear what happens to this wiki in the future (eg. when changing the hoster), we would suggest **NOT TO USE THIS WIKI ANYMORE** and to use [other channels](https://delta.chat/en/contribute) for discussions and information.

**THIS OVERVIEW IS DISCONTINUED** and continued at https://support.delta.chat/t/provider-overview/56

The following table shows some typical providers and how they work together with Delta Chat.

The table is **far away from being complete**. If your favourite provider is
not listed here, it is probable that it works with Delta Chat anyway - and it
would be very helpful for other users if you add the missing information to the
table then :)


Provider        | Required Preparations                     | Required credentials beyond email & password (not auto-configured)              | Countries| Worked on  | Comments 
----------------|----------------------------------|---------------------------|----------|------------|----------------------------------------
bluewin.ch      | activation code delivered to physical mailing address, or swisscom mobile number                                 |                           | ch       |            | geo locked
all-inkl.com    |                              |           | de       | 2017-12    | webhoster for user-domains
gmx.net         | activate access for external mail client at gmx side  |           | de       | 2017-06    | if anyway an external mail client has been used no further action is required
kontent.com     | disable greylisting (will generate 5 min delay)|                           | de       |            |
mailbox.org     |                              |           | de       | 2017-06    |
posteo.de       |                              |           | de       | 2017-06    |
strato.de       |                              | imap.strato.de| de       | 2017-02    | webhoster for user-domains
t-online.de     |                                  |                           | de       |            | chat folder can not be created (allowed only below INBOX [issue 108](https://github.com/deltachat/deltachat-android/issues/108))
web.de          | ?                                |           | de       | 2017-06    |
disroot.org     |                              |           | nl       | 2017-06    | xmpp & matrix
ziggo.nl        |                                  |                           | nl       |            |
yandex.ru       |                              |           | ru (ua)  | 2017-12    |
yandex.com      |                              |           |          | 2018-08    |
mail.ru         |                              |           | ru (ua)  | 2017-12    | also vk.com
ukr.net         |                                  |                           | ua       |            |
i.ua            |                                  |                           | ua       |            |
aol.com         | send one mail via web, captcha   |           | us       | 2017-12    | bound-to-phone
comcast.net     |                                  |                           | us       |            |
fastmail.com    |                                  | app-specific password          | au       | 2018-05       |
freenet.de      |                                  |                           | us       |            |
gmail.com       | enable IMAP and less secure apps |           | us       | 2017-06    | chats-folder does not work
icloud.com      |                                  |                           | us       |            |
outlook.com     |                              | special flags | us       |            | also hotmail.com, [flag details](https://github.com/deltachat/deltachat-android/issues/168#issuecomment-350532936)
riseup.net      |                                  |                           | us       |            | 
rogers.com      |                                  |                           | us       |            |
verizon.net     |                                  |                           | us       |            |
yahoo.com       | enable less secure apps          |           | us       | 2017-12    | bound-to-phone, no IMAP-IDLE
zoho.com        |                              |  imappro.zoho.com (domain host)         | us, India| 2017-09    |
autistici.org   |                                  |                           | us       |   2018-01         | also xmpp JID
vfemail.net     |                                  |                           | us       |   2017-10         |  

_Legend:_  
_Provider:_     name/website of the e-mail-service-provider  
_Preparations:_ what must be done eg. in the provider's webfrontend to use Delta Chat  
_Credentials:_  these credentials must be typed into the Delta Chat app  
_Countries:_    where was the provider founded? where is the service typically used (unless worldwide)?  
_Comments:_     other typical domains, is the service bound to a phone number etc.

