### Logging in
<font color="#2C01FF">A1 LOGIN MyLoginId MyP@ssw0rd</font>

##### Response (Gmail)
```
* CAPABILITY IMAP4rev1 UNSELECT IDLE NAMESPACE QUOTA ID XLIST CHILDREN X-GM-EXT-1 UIDPLUS ENABLE MOVE CONDSTORE ESEARCH UTF8=ACCEPT APPENDLIMIT=35882577 LIST-EXTENDED LIST-STATUS
A1 OK MyLoginId@gmail.com authenticated (Success)
```

##### Response (Yahoo)
```
* OK [CAPABILITY IMAP4rev1 ID NAMESPACE X-ID-ACLID UIDPLUS LITERAL+ CHILDREN XAPPLEPUSHSERVICE XYMHIGHESTMODSEQ AUTH=PLAIN AUTH=LOGIN AUTH=XOAUTH2 AUTH=XYMCOOKIE AUTH=XYMECOOKIE AUTH=XYMCOOKIEB64 AUTH=XYMPKI] IMAP4rev1 imapgate-1.8.1_01.20166 imap1013.mail.bf1.yahoo.com
A1 OK AUTHENTICATE completed - Mailbox size in bytes is 9644651
```

##### Response (Office365)
```
* OK The Microsoft Exchange IMAP4 service is ready. [RABNADIAUABSADAANwBDAEEAMAAwADIAOAAuAG4AYQBtAHAAcgBkADAANwAuAHAAcgBvAGQALgBvAHUAdABsAG8AbwBrAC4AYwBvAG0A]
A1 OK LOGIN completed.
```
### Listing mailboxes in the account
A1 LIST "" *

##### Response (Gmail)
```
* LIST (\HasChildren) "/" "INBOX"
* LIST (\HasChildren) "/" "Inbox/test1"
* LIST (\HasChildren) "/" "Inbox/test1/test2"
* LIST (\HasNoChildren) "/" "Inbox/test1/test2/test3"
* LIST (\HasChildren \Noselect) "/" "[Gmail]"
* LIST (\All \HasNoChildren) "/" "[Gmail]/All Mail"
* LIST (\Drafts \HasNoChildren) "/" "[Gmail]/Drafts"
* LIST (\HasNoChildren \Important) "/" "[Gmail]/Important"
* LIST (\HasNoChildren \Sent) "/" "[Gmail]/Sent Mail"
* LIST (\HasNoChildren \Junk) "/" "[Gmail]/Spam"
* LIST (\Flagged \HasNoChildren) "/" "[Gmail]/Starred"
* LIST (\HasNoChildren \Trash) "/" "[Gmail]/Trash"
A1 OK Success
```
##### Response (Yahoo)
```
* LIST (\Junk \HasNoChildren) "/" "Bulk Mail"
* LIST (\Archive \HasNoChildren) "/" "Archive"
* LIST (\Drafts \HasNoChildren) "/" "Draft"
* LIST (\Inbox \HasNoChildren) "/" "Inbox"
* LIST (\Sent \HasNoChildren) "/" "Sent"
* LIST (\Trash \HasNoChildren) "/" "Trash"
A1 OK LIST completed
```

##### Response (Office365)
```
* LIST (\HasNoChildren) "/" Calendar
* LIST (\HasNoChildren) "/" Clutter
* LIST (\HasChildren) "/" Contacts
* LIST (\Marked \HasNoChildren \Trash) "/" "Deleted Items"
* LIST (\HasNoChildren) "/" "Deleted Messages"
* LIST (\HasNoChildren \Drafts) "/" Drafts
* LIST (\Marked \HasChildren) "/" INBOX
* LIST (\HasChildren) "/" INBOX/test1
* LIST (\HasChildren) "/" INBOX/test1/test2
* LIST (\HasNoChildren) "/" INBOX/test1/test2/test3
* LIST (\HasNoChildren) "/" "Job Searching"
* LIST (\HasNoChildren) "/" Journal
* LIST (\HasNoChildren) "/" Junk
* LIST (\HasNoChildren \Junk) "/" "Junk Email"
* LIST (\HasNoChildren) "/" "Junk E-mail"
* LIST (\HasNoChildren) "/" Notes
* LIST (\HasNoChildren) "/" Outbox
* LIST (\HasNoChildren) "/" "Racket Science"
* LIST (\HasNoChildren) "/" SAVE
* LIST (\HasNoChildren) "/" Sent
* LIST (\HasNoChildren \Sent) "/" "Sent Items"
* LIST (\HasNoChildren) "/" Tasks
* LIST (\HasNoChildren) "/" Trash
* LIST (\HasNoChildren) "/" Unwanted
A1 OK LIST completed.
```

### Selecting/examining a mailbox
A1 SELECT INBOX<br />
A1 EXAMINE INBOX

##### Response (Gmail)
```
* FLAGS (\Answered \Flagged \Draft \Deleted \Seen $NotPhishing $Phishing)
* OK [PERMANENTFLAGS ()] Flags permitted.
* OK [UIDVALIDITY 1] UIDs valid.
* 17 EXISTS
* 0 RECENT
* OK [UIDNEXT 21] Predicted next UID.
* OK [HIGHESTMODSEQ 7658]
A1 OK [READ-ONLY] INBOX selected. (Success)
```

##### Response (Yahoo)
```
* 17 EXISTS
* 0 RECENT
* OK [UIDVALIDITY 1] UIDs valid
* OK [UIDNEXT 49] Predicted next UID
* FLAGS (\Answered \Deleted \Draft \Flagged \Seen $Forwarded $Junk $NotJunk)
* OK [PERMANENTFLAGS (\Answered \Deleted \Draft \Flagged \Seen $Forwarded $Junk $NotJunk)] Permanent flags
* OK [HIGHESTMODSEQ 6253372649540681728]
A1 OK [READ-WRITE] SELECT completed; now in selected state
```

##### Response (Office365)
```
* 2845 EXISTS
* 0 RECENT
* FLAGS (\Seen \Answered \Flagged \Deleted \Draft $MDNSent)
* OK [PERMANENTFLAGS (\Seen \Answered \Flagged \Deleted \Draft $MDNSent)] Permanent flags
* OK [UIDVALIDITY 14] UIDVALIDITY value
* OK [UIDNEXT 17878] The next unique identifier value
A1 OK [READ-WRITE] SELECT completed.
```
