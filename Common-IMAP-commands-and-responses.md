### Logging in
A1 LOGIN MyLoginId MyP@ssw0rd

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


### Downloading message header information
A1 FETCH 1 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)<br>
A1 FETCH 1:20 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)<br>
A1 FETCH 1,2,4 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)

##### Response (Gmail)
```
* 1 FETCH (UID 15 FLAGS (\Seen) BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] {298}
From: yongjec <Yong_Cho@student.uml.edu>
To: "test.racketscience@gmail.com" <test.racketscience@gmail.com>
Subject: [Msgs] Doctoral Dissertation Defense: Alessandro Simone Agnello,
 Monday Feb 29, Olsen 219
Date: Wed, 17 Feb 2016 12:55:16 +0000
Reply-To: yongjec <Yong_Cho@student.uml.edu>

)
A1 OK Success
```

##### Response (Yahoo)
```
* 1 FETCH (FLAGS (\Seen $NotJunk) UID 51 BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] {190}
From: yongjec <Yong_Cho@student.uml.edu>
To: "yongjec@yahoo.com" <yongjec@yahoo.com>
Subject: test2
Date: Sun, 20 Mar 2016 23:08:24 +0000
Reply-To: yongjec <Yong_Cho@student.uml.edu>

)
A1 OK FETCH completed
```

##### Response (Office365)
```
* 1 FETCH (FLAGS (\Seen) BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] {218}
From: Vice Provost for Research <vpro@uml.edu>
To: Yong Cho <Yong_Cho@student.uml.edu>
Subject: Save the Date: Student Research and Community Engagement Symposium 4/22 & 4/23
Date: Thu, 7 Mar 2013 13:59:36 -0500

 UID 118)
A1 OK FETCH completed.
```