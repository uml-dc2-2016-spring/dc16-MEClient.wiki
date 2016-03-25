##### Usage
SELECT command is used to select a mailbox as the current 'working directory', as well as to retrieve certain status information from the mailbox. This command must be sent before certain commands that are specific to a mailbox, such as FETCH. <br />
EXAMINE does the same thing as the SELECT except that it selects the mailbox as read-only. For example, in read-only mode, FETCHing a message body in the selected mailbox will not set \Seen flag to the message. Also, attempting to modify a message's attributes using STORE command will return error.

##### Command example
```
A1 SELECT INBOX
A1 EXAMINE INBOX
```

##### Response example (imap.gmail.com)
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

##### Response example (mail.imap.yahoo.com)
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

##### Response example (outlook.office365.com)
```
* 2845 EXISTS
* 0 RECENT
* FLAGS (\Seen \Answered \Flagged \Deleted \Draft $MDNSent)
* OK [PERMANENTFLAGS (\Seen \Answered \Flagged \Deleted \Draft $MDNSent)] Permanent flags
* OK [UIDVALIDITY 14] UIDVALIDITY value
* OK [UIDNEXT 17878] The next unique identifier value
A1 OK [READ-WRITE] SELECT completed.
```
