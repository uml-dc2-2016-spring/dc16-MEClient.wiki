##### Usage
SEARCH command is used to retrieve message sequence numbers or UIDs that meet certain conditions. SELECT/EXAMINE command must be sent to designate a mailbox before sending this command because sequence numbers and UIDs are only applicable within a mailbox.

##### Command example 1
```
A1 UID SEARCH ALL<br />
A1 SEARCH ALL<br />
A1 UID SEARCH SEEN<br />
```

##### Response example (imap.gmail.com)
```
* SEARCH 1 2 3 4 6 7 8 9 10 12 13 14 15 16 17 18 19 34 35
a1 OK SEARCH completed (Success)
```

##### Response example (imap.mail.yahoo.com)
```
* SEARCH 1 6 7 8 9 10 11 38 39 41 42 43 44 45 46 47 48 49 50 51 54
A1 OK UID SEARCH completed
```

##### Response example (outlook.Office365.com)
```
* SEARCH 1 6 7 9 25 31 53 66 68 73 81 82 84 85 86 87 88 102 108
A1 OK SEARCH completed.
```