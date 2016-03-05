- Download and install OpenSSL for Windows package. It can be downloaded from http://gnuwin32.sourceforge.net/packages/openssl.htm.

- Open a command prompt.

- Enter `openssl s_client -connect imap.gmail.com:993 -crlf`.

- Now you are connected to the server and ready to send commands. Start by sending a LOGIN command: `A1 LOGIN YourLoginId Y0urL0ginP@ssw0rd`.

- Beware that all commands must be typed somewhere else and copied over because the s_client will send each of your input character to the server as you type them without waiting for a newline character.
