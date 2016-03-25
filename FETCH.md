##### Usage
FETCH command is used to retrieve a message. SELECT or EXAMINE command must be sent in order to designate a mailbox before sending this command.

### Retrieving specific header information
##### Command example
```
A1 FETCH 1 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)
A1 FETCH 1:20 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)
A1 FETCH 1,2,4 (FLAGS BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] UID)
```

##### Response example (imap.gmail.com)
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

##### Response example (mail.imap.yahoo.com)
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

##### Response example (outlook.office365.com)
```
* 1 FETCH (FLAGS (\Seen) BODY[HEADER.FIELDS (SUBJECT DATE FROM TO REPLY-TO)] {218}
From: Vice Provost for Research <vpro@uml.edu>
To: Yong Cho <Yong_Cho@student.uml.edu>
Subject: Save the Date: Student Research and Community Engagement Symposium 4/22 & 4/23
Date: Thu, 7 Mar 2013 13:59:36 -0500

 UID 118)
A1 OK FETCH completed.
```
