##### Usage
LIST command is used to retrieve the list of the mailboxes in the account.

##### Command example
```
A1 LIST "" *
```

##### Response example (imap.gmail.com)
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
##### Response example (mail.imap.yahoo.com)
```
* LIST (\Junk \HasNoChildren) "/" "Bulk Mail"
* LIST (\Archive \HasNoChildren) "/" "Archive"
* LIST (\Drafts \HasNoChildren) "/" "Draft"
* LIST (\Inbox \HasNoChildren) "/" "Inbox"
* LIST (\Sent \HasNoChildren) "/" "Sent"
* LIST (\Trash \HasNoChildren) "/" "Trash"
A1 OK LIST completed
```

##### Response example (outlook.office365.com)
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
