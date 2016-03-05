# Common IMAP commands and responses

### Log in

#### Command
A1 LOGIN MyLoginId MyP@ssw0rd

#### Response (Gmail)
###
* openssl s_client -connect outlook.office365.com:993 -crlf
A1 LOGIN yong_cho@student.uml.edu Rainbow12
CAPABILITY IMAP4rev1 UNSELECT IDLE NAMESPACE QUOTA ID XLIST CHILDREN X-GM-EXT-1 UIDPLUS ENABLE MOVE CONDSTORE ESEARCH UTF8=ACCEPT APPENDLIMIT=35882577 LIST-EXTENDED LIST-STATUS
A1 OK test.racketscience@gmail.com authenticated (Success)
###

#### Response (Yahoo)
###
* OK [CAPABILITY IMAP4rev1 ID NAMESPACE X-ID-ACLID UIDPLUS LITERAL+ CHILDREN XAPPLEPUSHSERVICE XYMHIGHESTMODSEQ AUTH=PLAIN AUTH=LOGIN AUTH=XOAUTH2 AUTH=XYMCOOKIE AUTH=XYMECOOKIE AUTH=XYMCOOKIEB64 AUTH=XYMPKI] IMAP4rev1 imapgate-1.8.1_01.20166 imap1013.mail.bf1.yahoo.com
A1 OK AUTHENTICATE completed - Mailbox size in bytes is 9644651
###

#### Response (Office365)
###
* OK The Microsoft Exchange IMAP4 service is ready. [RABNADIAUABSADAANwBDAEEAMAAwADIAOAAuAG4AYQBtAHAAcgBkADAANwAuAHAAcgBvAGQALgBvAHUAdABsAG8AbwBrAC4AYwBvAG0A]
A1 OK LOGIN completed.
###
