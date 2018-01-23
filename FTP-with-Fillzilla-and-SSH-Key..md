#FTP with Fillzilla and SSH Key.

In Filezilla (Mac OSX version) goto "Filezilla -> Settings -> Connection -> SFTP"

There you should add the ssh private key file (eg  ~/.ssh/mykey). Filezilla will convert it to a PPK file.

Create a new connection with the following details

* Host: ip address or domainname
* Post: 22 (FileZilla seems to want to blank this out, but seems that you MUST enter 22)
* Protocol: SFTP - SSH File Transfer Protocol
* Login Type: Normal
* User: Root
* Password: [Leave blank]
* Account: [Leave blank]