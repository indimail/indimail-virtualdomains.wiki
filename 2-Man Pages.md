# INTRODUCTION

This page documents the 500 topics for indimail under the below standard man page sections. They have been converted from the original UNIX man pages using [pandoc](https://pandoc.org/).

 [Section 1 - General Commands](#section-1---general-commands)  
 [Section 8 - System Administration Commands and Daemons](#section-8---system-administration-commands-and-daemons)  
 [Section 5 - File Formats and Conventions](#section-5---file-formats-and-conventions)  
 [Section 7 - Miscellaneous](#section-7---miscellaneous)  
 [Section 3 - Library Functions](#section-3---library-functions)

## Section 1 - General Commands

[822addr (1)](https://github.com/mbhangui/indimail-mta/wiki/822addr) - extract 822 headers with values from email.  
[822body (1)](https://github.com/mbhangui/indimail-mta/wiki/822body) - print the body of a mail message  
[822bodyfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/822bodyfilter) - filter message body through a program.  
[822date (1)](https://github.com/mbhangui/indimail-mta/wiki/822date) - print the date in a mail message  
[822field (1)](https://github.com/mbhangui/indimail-mta/wiki/822field) - print the value of a header field in a mail message  
[822fields (1)](https://github.com/mbhangui/indimail-mta/wiki/822fields) - extract 822 field values from email headers.  
[822header (1)](https://github.com/mbhangui/indimail-mta/wiki/822header) - print the header of a mail message  
[822headerfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/822headerfilter) - filter message header through a program.  
[822headerok (1)](https://github.com/mbhangui/indimail-mta/wiki/822headerok) - Check if email message header is 822-compliant.  
[822print (1)](https://github.com/mbhangui/indimail-mta/wiki/822print) - print a mail message  
[822received (1)](https://github.com/mbhangui/indimail-mta/wiki/822received) - print the Received fields in a mail message  
[addcr (1)](https://github.com/mbhangui/indimail-mta/wiki/addcr) - inserts a CR (015) before each LF (012)  
[altermime (1)](https://github.com/mbhangui/indimail-mta/wiki/altermime) - MIME encoded email pack alteration tool  
[argv0 (1)](https://github.com/mbhangui/indimail-mta/wiki/argv0) - runs a program with a specified 0th argument.  
[autoresponder (1)](https://github.com/mbhangui/indimail-mta/wiki/autoresponder) - Rate and time limited autoresponder for qmail/indimail  
[batv (1)](https://github.com/mbhangui/indimail-mta/wiki/batv) - Bounce Address Tag Validation Tester for indimail-mta  
[bf_compact (1)](https://github.com/mbhangui/indimail-mta/wiki/bf_compact) - shell script to compact a bogofilter directory  
[bf_copy (1)](https://github.com/mbhangui/indimail-mta/wiki/bf_copy) - shell script to copy a bogofilter working directory  
[bf_tar (1)](https://github.com/mbhangui/indimail-mta/wiki/bf_tar) - shell script to write a tar file of a bogofilter directory to stdout  
[bogofilter (1)](https://github.com/mbhangui/indimail-mta/wiki/bogofilter) - fast Bayesian spam filter  
[bogolexer (1)](https://github.com/mbhangui/indimail-mta/wiki/bogolexer) - Utility program for separating email messages into tokens  
[bogotune (1)](https://github.com/mbhangui/indimail-mta/wiki/bogotune) - find optimum parameter settings for bogofilter  
[bogoupgrade (1)](https://github.com/mbhangui/indimail-mta/wiki/bogoupgrade) - upgrades bogofilter database to current version  
[bogoutil (1)](https://github.com/mbhangui/indimail-mta/wiki/bogoutil) - Dumps, loads, and maintains bogofilter database files  
[bouncesaying (1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying) - perhaps bounce each incoming message  
[cdbdump (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbdump) - read cdb in stdin and print database in cdbmake format.  
[cdbget (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbget) - search for records in cdb  
[cdbgetm (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbgetm) - search for multiple records matching a key in cdb  
[cdbmake (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbmake) - write cdb by reading series of encoded records on input  
[cdbstats (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbstats) - read cdb on stdin and print statistics  
[cdbtest (1)](https://github.com/mbhangui/indimail-mta/wiki/cdbtest) - read cdb on stdin and test it.  
[checkaddr (1)](https://github.com/mbhangui/indimail-mta/wiki/checkaddr) - match address in 822addr output  
[checkdomain (1)](https://github.com/mbhangui/indimail-mta/wiki/checkdomain) - match domain in 822addr output  
[cidr (1)](https://github.com/mbhangui/indimail-mta/wiki/cidr) - convert an ip Range to CIDR  
[columnt (1)](https://github.com/mbhangui/indimail-mta/wiki/columnt) - align columns in a table  
[condredirect (1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect) - perhaps redirect mail to another address  
[condtomaildir (1)](https://github.com/mbhangui/indimail-mta/wiki/condtomaildir) - Feed message to program and perhaps store message  
[couriertcpd (1)](https://github.com/mbhangui/indimail-mta/wiki/couriertcpd) - the Courier mail server TCP server daemon  
[couriertls (1)](https://github.com/mbhangui/indimail-mta/wiki/couriertls) - the Courier mail server TLS/SSL protocol wrapper  
[crc (1)](https://github.com/mbhangui/indimail-mta/wiki/crc) - checksum files  
[crcdiff (1)](https://github.com/mbhangui/indimail-mta/wiki/crcdiff) - compare two crc lists and report the difference  
[date@ (1)](https://github.com/mbhangui/indimail-mta/wiki/date@) - prints the date on a remote host.  
[datemail (1)](https://github.com/mbhangui/indimail-mta/wiki/datemail) - Insert local time in RFC 822 Date header before injecting mail  
[delcr (1)](https://github.com/mbhangui/indimail-mta/wiki/delcr) - removes a CR (015) at the end of each line of input, if a CR is present.  
[dnsblcheck (1)](https://github.com/mbhangui/indimail-mta/wiki/dnsblcheck) - check ip address in DNS blacklist database  
[dnscname (1)](https://github.com/mbhangui/indimail-mta/wiki/dnscname) - Do CNAME dns lookup for a FQDN  
[dnsfq (1)](https://github.com/mbhangui/indimail-mta/wiki/dnsfq) - Retrieve AAAA and A records for a fqdn  
[dnsmxip (1)](https://github.com/mbhangui/indimail-mta/wiki/dnsmxip) - Retrieve mail exchanger records for a fqdn  
[dnsptr (1)](https://github.com/mbhangui/indimail-mta/wiki/dnsptr) - Do a PTR lookup and display retrieved fqdn  
[dnstlsarr (1)](https://github.com/mbhangui/indimail-mta/wiki/dnstlsarr) - DANE/TLSA RR Tester. Display TLSA RR record for a host  
[dot-forward (1)](https://github.com/mbhangui/indimail-mta/wiki/dot-forward) - read a .forward file under qmail  
[dotls (1)](https://github.com/mbhangui/indimail-mta/wiki/dotls) - TLS/SSL protocol wrapper  
[drate (1)](https://github.com/mbhangui/indimail-mta/wiki/drate) - indimail domain rate control  
[except (1)](https://github.com/mbhangui/indimail-mta/wiki/except) - reverse the exit code of a program  
[fastforward (1)](https://github.com/mbhangui/indimail-mta/wiki/fastforward) - forward mail according to a cdb database  
[fetchmail (1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmail) - fetch mail from a POP, IMAP, ETRN, or ODMR-capable server  
[fetchmailconf (1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmailconf) - fetch mail from a POP, IMAP, ETRN, or ODMR-capable server  
[filterto (1)](https://github.com/mbhangui/indimail-mta/wiki/filterto) - perhaps redirect mail to another address  
[finger@ (1)](https://github.com/mbhangui/indimail-mta/wiki/finger@) - gets user information from a remote host.  
[fixcrio (1)](https://github.com/mbhangui/indimail-mta/wiki/fixcrio) - inserts missing CRs at the ends of lines.  
[flash (1)](https://github.com/mbhangui/indimail-mta/wiki/flash) - Secure Host Interface - A menu shell with hotkeys and process group management  
[formail (1)](https://github.com/mbhangui/indimail-mta/wiki/formail) - mail (re)formatter  
[forward (1)](https://github.com/mbhangui/indimail-mta/wiki/forward) - forward new mail to one or more addresses.  
[http@ (1)](https://github.com/mbhangui/indimail-mta/wiki/http@) - gets a web page from a remote host.  
[ifaddr (1)](https://github.com/mbhangui/indimail-mta/wiki/ifaddr) - check if address appears in a field in a message.  
[iftocc (1)](https://github.com/mbhangui/indimail-mta/wiki/iftocc) - check for blind carbon copies  
[iftoccfrom (1)](https://github.com/mbhangui/indimail-mta/wiki/iftoccfrom) - Check if recipient is listed in To, CC or From field in a message  
[incrmesg (1)](https://github.com/mbhangui/indimail-mta/wiki/incrmesg) - Display incremental messages in log files  
[incrypt (1)](https://github.com/mbhangui/indimail-mta/wiki/incrypt) - command line implementation of crypt(3)  
[inewaliases (1)](https://github.com/mbhangui/indimail-mta/wiki/inewaliases) - create a forwarding database from /etc/aliases  
[initsvc (1)](https://github.com/mbhangui/indimail-mta/wiki/initsvc) - Enable / Disable IndiMail services  
[inotify (1)](https://github.com/mbhangui/indimail-mta/wiki/inotify) - monitor file system events  
[ischema (1)](https://github.com/mbhangui/indimail-mta/wiki/ischema) - indimail schema updater  
[ismaildup (1)](https://github.com/mbhangui/indimail-mta/wiki/ismaildup) - Duplicate Email eliminator  
[iwebadmin (1)](https://github.com/mbhangui/indimail-mta/wiki/iwebadmin) - CGI program for indimail administration frontend  
[lockfile (1)](https://github.com/mbhangui/indimail-mta/wiki/lockfile) - conditional semaphore-file creator  
[logclient (1)](https://github.com/mbhangui/indimail-mta/wiki/logclient) - Send incremental messages in log files to a log server  
[logsrv (1)](https://github.com/mbhangui/indimail-mta/wiki/logsrv) - log message monitor  
[mailbot (1)](https://github.com/mbhangui/indimail-mta/wiki/mailbot) - A MIME-aware autoresponder utility  
[maildir2mbox (1)](https://github.com/mbhangui/indimail-mta/wiki/maildir2mbox) - move mail from a maildir to an mbox  
[maildiracl (1)](https://github.com/mbhangui/indimail-mta/wiki/maildiracl) - manage access control lists  
[maildircmd (1)](https://github.com/mbhangui/indimail-mta/wiki/maildircmd) - pipe a maildir through a command  
[maildirdeliver (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirdeliver) - deliver a mail message to a maildir  
[maildirkw (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirkw) - set maildir message keywords  
[maildirmake (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirmake) - create maildirs and maildir folders  
[maildirqmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirqmtp) - send a maildir through QMTP  
[maildirserial (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirserial) - send a maildir through a client  
[maildirsize (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirsize) - print Maildir++ quota usage of a Maildir  
[maildirsmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirsmtp) - send a maildir through SMTP  
[maildirwatch (1)](https://github.com/mbhangui/indimail-mta/wiki/maildirwatch) - wait for changes to a maildir  
[maildrop (1)](https://github.com/mbhangui/indimail-mta/wiki/maildrop) - mail delivery filter/agent  
[mailsubj (1)](https://github.com/mbhangui/indimail-mta/wiki/mailsubj) - send a mail message with a subject line  
[makedat (1)](https://github.com/mbhangui/indimail-mta/wiki/makedat) - create GDBM/DB files for maildrop  
[matchup (1)](https://github.com/mbhangui/indimail-mta/wiki/matchup) - collect information on messages and deliveries  
[mbox2maildir (1)](https://github.com/mbhangui/indimail-mta/wiki/mbox2maildir) - move mail from a mbox to a maildir  
[mconnect (1)](https://github.com/mbhangui/indimail-mta/wiki/mconnect) - connects to a remote SMTP server.  
[mconnect-io (1)](https://github.com/mbhangui/indimail-mta/wiki/mconnect-io) - connects to a remote SMTP server.  
[multipipe (1)](https://github.com/mbhangui/indimail-mta/wiki/multipipe) - supervise an pipeline of commands  
[new-inject (1)](https://github.com/mbhangui/indimail-mta/wiki/new-inject) - preprocess a mail message  
[newinclude (1)](https://github.com/mbhangui/indimail-mta/wiki/newinclude) - create a binary mailing list from an :include: file  
[plugtest (1)](https://github.com/mbhangui/indimail-mta/wiki/plugtest) - test qmail-smtpd plugins  
[predate (1)](https://github.com/mbhangui/indimail-mta/wiki/predate) - Prepend RFC 822 compliant Date header to data  
[preline (1)](https://github.com/mbhangui/indimail-mta/wiki/preline) - prepend lines to message  
[printdir (1)](https://github.com/mbhangui/indimail-mta/wiki/printdir) - display directory structure layout for a virtual domain  
[printforward (1)](https://github.com/mbhangui/indimail-mta/wiki/printforward) - print the instructions in a forwarding database  
[printmaillist (1)](https://github.com/mbhangui/indimail-mta/wiki/printmaillist) - print the contents of a binary mailing list  
[procmail (1)](https://github.com/mbhangui/indimail-mta/wiki/procmail) - autonomous mail processor  
[qaes (1)](https://github.com/mbhangui/indimail-mta/wiki/qaes) - qmail/IndiMail AES Encryption/Decryption Utility  
[qarf (1)](https://github.com/mbhangui/indimail-mta/wiki/qarf) - qmail/IndiMail Abuse Report Format Generator  
[qbase64 (1)](https://github.com/mbhangui/indimail-mta/wiki/qbase64) - base64 encode/decode data and print to standard output  
[qdane (1)](https://github.com/mbhangui/indimail-mta/wiki/qdane) - qmail DANE/TLSA RR verification daemon  
[qfilelog (1)](https://github.com/mbhangui/indimail-mta/wiki/qfilelog) - log messages to a single file  
[qfrontend (1)](https://github.com/mbhangui/indimail-mta/wiki/qfrontend) - frontend for executing qmail-qfilter filters  
[qlogselect (1)](https://github.com/mbhangui/indimail-mta/wiki/qlogselect) - selectively copy entries from a qmail log file  
[qmail-cat (1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-cat) - concatenate files and print on the standard output  
[qmail-qfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qfilter) - front end for qmail-multi that does filtering  
[qmail-rm (1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-rm) - Remove mails from Queue  
[qmaildirmake (1)](https://github.com/mbhangui/indimail-mta/wiki/qmaildirmake) - create a maildir for incoming mail  
[qmaildirwatch (1)](https://github.com/mbhangui/indimail-mta/wiki/qmaildirwatch) - look for new mail in a maildir  
[qnotify (1)](https://github.com/mbhangui/indimail-mta/wiki/qnotify) - respond to Message Disposition Notifications  
[qreceipt (1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt) - respond to delivery notice requests  
[qtop (1)](https://github.com/mbhangui/indimail-mta/wiki/qtop) - display queue load for indimail-mta (qscheduler) running in IPC mode  
[rblsmtpd (1)](https://github.com/mbhangui/indimail-mta/wiki/rblsmtpd) - blocks mail from RBL-listed sites. It works with any SMTP server that can run under tcpserver (1)  
[readproctitle (1)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle) - maintains an automatically rotated log in memory for inspection by ps (1).  
[recordio (1)](https://github.com/mbhangui/indimail-mta/wiki/recordio) - records the input and output of a program.  
[reformail (1)](https://github.com/mbhangui/indimail-mta/wiki/reformail) - E-mail reformatting tool  
[relaytest (1)](https://github.com/mbhangui/indimail-mta/wiki/relaytest) - test if a host is an open relay  
[replier (1)](https://github.com/mbhangui/indimail-mta/wiki/replier) - In dot-qmail, run a program to reply to an address  
[replier-config (1)](https://github.com/mbhangui/indimail-mta/wiki/replier-config) - The replier-config Program  
[ripmime (1)](https://github.com/mbhangui/indimail-mta/wiki/ripmime) - email attachment / decomposition tool.  
[ripole (1)](https://github.com/mbhangui/indimail-mta/wiki/ripole) - extracts attachments from OLE2 data files (ie, M$ Office docs)  
[rrforward (1)](https://github.com/mbhangui/indimail-mta/wiki/rrforward) - round-robin message delivery  
[rrt (1)](https://github.com/mbhangui/indimail-mta/wiki/rrt) - respond to Return Receipts  
[serialcmd (1)](https://github.com/mbhangui/indimail-mta/wiki/serialcmd) - Pipe files through a command  
[serialqmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/serialqmtp) - blast files across QMTP  
[serialsmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/serialsmtp) - blast files across SMTP  
[setforward (1)](https://github.com/mbhangui/indimail-mta/wiki/setforward) - create a forwarding database  
[setmaillist (1)](https://github.com/mbhangui/indimail-mta/wiki/setmaillist) - create a binary mailing list  
[sharedindexinstall (1)](https://github.com/mbhangui/indimail-mta/wiki/sharedindexinstall) - Installs the shared index files  
[sharedindexsplit (1)](https://github.com/mbhangui/indimail-mta/wiki/sharedindexsplit) - Splits a shared index file into multiple ones  
[showbytes (1)](https://github.com/mbhangui/indimail-mta/wiki/showbytes) - log message monitor  
[spfquery (1)](https://github.com/mbhangui/indimail-mta/wiki/spfquery) - SPF query tool  
[spipe (1)](https://github.com/mbhangui/indimail-mta/wiki/spipe) - supervise an pipeline of commands  
[srsfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/srsfilter) - in dot-qmail filter messages using SRS  
[svps (1)](https://github.com/mbhangui/indimail-mta/wiki/svps) - prints the status of all services started by svscan  
[swaks (1)](https://github.com/mbhangui/indimail-mta/wiki/swaks) - SMTP transaction tester  
[tai2tai64n (1)](https://github.com/mbhangui/indimail-mta/wiki/tai2tai64n) - convert TAI timestamps to TAI64N  
[tai64n2tai (1)](https://github.com/mbhangui/indimail-mta/wiki/tai64n2tai) - convert TAI64N timestamps to TAI  
[tcp-env (1)](https://github.com/mbhangui/indimail-mta/wiki/tcp-env) - set up TCP-related environment variables  
[tcpcat (1)](https://github.com/mbhangui/indimail-mta/wiki/tcpcat) - prints data from a remote host.  
[tcpclient (1)](https://github.com/mbhangui/indimail-mta/wiki/tcpclient) - creates an outgoing TCP IPv4 or IPv6 connection.  
[tcprules (1)](https://github.com/mbhangui/indimail-mta/wiki/tcprules) - compiles rules for tcpserver (1).  
[tcprulescheck (1)](https://github.com/mbhangui/indimail-mta/wiki/tcprulescheck) - checks tcprules  
[tcpserver (1)](https://github.com/mbhangui/indimail-mta/wiki/tcpserver) - accepts incoming TCP connections.  
[teepipe (1)](https://github.com/mbhangui/indimail-mta/wiki/teepipe) - copy stdin to a program and stdout  
[uacl (1)](https://github.com/mbhangui/indimail-mta/wiki/uacl) - test qmail-smtpd access list  
[udpclient (1)](https://github.com/mbhangui/indimail-mta/wiki/udpclient) - log messages via UDP  
[vaddaliasdomain (1)](https://github.com/mbhangui/indimail-mta/wiki/vaddaliasdomain) - Create an domain aliased to an existing virtual domain  
[vadddomain (1)](https://github.com/mbhangui/indimail-mta/wiki/vadddomain) - Create a virtual domain  
[vadduser (1)](https://github.com/mbhangui/indimail-mta/wiki/vadduser) - Add a new user to a virtual domain  
[valias (1)](https://github.com/mbhangui/indimail-mta/wiki/valias) - add/modify/delete alias for virtual users  
[vatrn (1)](https://github.com/mbhangui/indimail-mta/wiki/vatrn) - Enable ATRN domain for On Demand Mail Relay (ODMR)  
[vbulletin (1)](https://github.com/mbhangui/indimail-mta/wiki/vbulletin) - instant bulletin for IndiMail  
[vcfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/vcfilter) - create, modify, delete vfilters  
[vdeldomain (1)](https://github.com/mbhangui/indimail-mta/wiki/vdeldomain) - Delete a virtual domain  
[vdeluser (1)](https://github.com/mbhangui/indimail-mta/wiki/vdeluser) - remove a user from a virtual domain  
[vdominfo (1)](https://github.com/mbhangui/indimail-mta/wiki/vdominfo) - Display domain information for virtual domains  
[vgroup (1)](https://github.com/mbhangui/indimail-mta/wiki/vgroup) - create distribution groups for set of users in a virtual domain  
[vipmap (1)](https://github.com/mbhangui/indimail-mta/wiki/vipmap) - maps an ip address to a virtual domain  
[vlimit (1)](https://github.com/mbhangui/indimail-mta/wiki/vlimit) - Set / Modify Domain wide Limits  
[vmoddomain (1)](https://github.com/mbhangui/indimail-mta/wiki/vmoddomain) - Modify delivery instruction for a virtual domain or set domain limits  
[vmoduser (1)](https://github.com/mbhangui/indimail-mta/wiki/vmoduser) - Modify virtual user attributes  
[vmoveuser (1)](https://github.com/mbhangui/indimail-mta/wiki/vmoveuser) - move homedir of a virtual user to a new path  
[vpasswd (1)](https://github.com/mbhangui/indimail-mta/wiki/vpasswd) - change passwd for virtual domain user  
[vrenamedomain (1)](https://github.com/mbhangui/indimail-mta/wiki/vrenamedomain) - rename a virtual domain or an alias_domain to a new name  
[vrenameuser (1)](https://github.com/mbhangui/indimail-mta/wiki/vrenameuser) - change email address of a virtual user to a new email address  
[vserverinfo (1)](https://github.com/mbhangui/indimail-mta/wiki/vserverinfo) - Display server info of a node in a IndiMail cluster  
[vsetuserquota (1)](https://github.com/mbhangui/indimail-mta/wiki/vsetuserquota) - Set quota for a user in a virtual domain  
[vtable (1)](https://github.com/mbhangui/indimail-mta/wiki/vtable) - create MySQL table from text file templates  
[vuserinfo (1)](https://github.com/mbhangui/indimail-mta/wiki/vuserinfo) - display attributes for a virtual user  
[who@ (1)](https://github.com/mbhangui/indimail-mta/wiki/who@) - prints the list of active users on a remote host.  
[xqp (1)](https://github.com/mbhangui/indimail-mta/wiki/xqp) - locate a message given its qp  
[xrecipient (1)](https://github.com/mbhangui/indimail-mta/wiki/xrecipient) - locate all deliveries to one recipient  
[xsender (1)](https://github.com/mbhangui/indimail-mta/wiki/xsender) - locate all messages from one sender  
## Section 8 - System Administration Commands and Daemons

[nssd (8)](https://github.com/mbhangui/indimail-mta/wiki/nssd) - NSS daemon for IndiMail  
[InLookup (8)](https://github.com/mbhangui/indimail-mta/wiki/InLookup) - Connection Pooling server for Name Lookups  
[adminclient (8)](https://github.com/mbhangui/indimail-mta/wiki/adminclient) - Client for running IndiMail programs remotely  
[cdb-database (8)](https://github.com/mbhangui/indimail-mta/wiki/cdb-database) - prepare cdb assignments for ctrlenv  
[chowkidar (8)](https://github.com/mbhangui/indimail-mta/wiki/chowkidar) - SPAM Guard for IndiMail  
[cleanq (8)](https://github.com/mbhangui/indimail-mta/wiki/cleanq) - clean up qscanq work directory  
[clearopensmtp (8)](https://github.com/mbhangui/indimail-mta/wiki/clearopensmtp) - remove stale IP's authorized for pop before SMTP  
[ctrlenv (8)](https://github.com/mbhangui/indimail-mta/wiki/ctrlenv) - runs another program with environment modified, according to a match in control file having key value pairs, where key can be any ...  
[dbinfo (8)](https://github.com/mbhangui/indimail-mta/wiki/dbinfo) - Dbinfo Structure Administration  
[deliverquota (8)](https://github.com/mbhangui/indimail-mta/wiki/deliverquota) - deliver to a maildir with a quota  
[dk-filter (8)](https://github.com/mbhangui/indimail-mta/wiki/dk-filter) - sign/verify using DK/DKIM (SSP/ADSP optionally) and deliver a mail message for delivery  
[dknewkey (8)](https://github.com/mbhangui/indimail-mta/wiki/dknewkey) - create a new domain key  
[dktest (8)](https://github.com/mbhangui/indimail-mta/wiki/dktest) - exercise the domainkeys library  
[docker-entrypoint (8)](https://github.com/mbhangui/indimail-mta/wiki/docker-entrypoint) - entry point for docker/podman images  
[envdir (8)](https://github.com/mbhangui/indimail-mta/wiki/envdir) - runs another program with environment modified according to files in a specified directory.  
[envuidgid (8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid) - runs another program with environment variables indicating a specified account's uid and gid.  
[fghack (8)](https://github.com/mbhangui/indimail-mta/wiki/fghack) - is an anti-backgrounding tool.  
[greydaemon (8)](https://github.com/mbhangui/indimail-mta/wiki/greydaemon) - greylisting daemon  
[hostcntrl (8)](https://github.com/mbhangui/indimail-mta/wiki/hostcntrl) - add, modify, delete hostcntrl entries  
[hostsync (8)](https://github.com/mbhangui/indimail-mta/wiki/hostsync) - Synchronize user additions/deletions across cluster  
[imapd (8)](https://github.com/mbhangui/indimail-mta/wiki/imapd) - The Courier IMAP server  
[imaplogin (8)](https://github.com/mbhangui/indimail-mta/wiki/imaplogin) - The Courier IMAP server  
[indisrvr (8)](https://github.com/mbhangui/indimail-mta/wiki/indisrvr) - IndiMail administration server  
[inlookup (8)](https://github.com/mbhangui/indimail-mta/wiki/inlookup) - Connection Pooling server for Name Lookups  
[inquerytest (8)](https://github.com/mbhangui/indimail-mta/wiki/inquerytest) - Test InLookup Queries  
[install_tables (8)](https://github.com/mbhangui/indimail-mta/wiki/install_tables) - create All IndiMail MySQL tables using builtin templates  
[ipchange (8)](https://github.com/mbhangui/indimail-mta/wiki/ipchange) - Modify IP Address records in IndiMail Database  
[irmail (8)](https://github.com/mbhangui/indimail-mta/wiki/irmail) - handle remote mail received via uucp  
[isendmail (8)](https://github.com/mbhangui/indimail-mta/wiki/isendmail) - IndiMail to Sendmail compatibility interface  
[ldap-checkpwd (8)](https://github.com/mbhangui/indimail-mta/wiki/ldap-checkpwd) - LDAP checkpassword Interface  
[logalert (8)](https://github.com/mbhangui/indimail-mta/wiki/logalert) - watch files for specific patterns  
[logselect (8)](https://github.com/mbhangui/indimail-mta/wiki/logselect) - select parts of logs created by multilog(8)  
[logsrv (8)](https://github.com/mbhangui/indimail-mta/wiki/logsrv) - log message monitor  
[makeimapaccess (8)](https://github.com/mbhangui/indimail-mta/wiki/makeimapaccess) - Build IMAP server access file  
[mgmtpass (8)](https://github.com/mbhangui/indimail-mta/wiki/mgmtpass) - Create, Modify Admin Passwords for IndiMail administration  
[mini-smtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/mini-smtpd) - receive mail via SMTP  
[minisvc (8)](https://github.com/mbhangui/indimail-mta/wiki/minisvc) - daemontools mini Service Configuration Tool  
[mkdhparams (8)](https://github.com/mbhangui/indimail-mta/wiki/mkdhparams) - create DH parameter file  
[mkimapdcert (8)](https://github.com/mbhangui/indimail-mta/wiki/mkimapdcert) - create a test SSL certificate for IMAP over SSL  
[mkpop3dcert (8)](https://github.com/mbhangui/indimail-mta/wiki/mkpop3dcert) - create a test SSL certificate for POP3 over SSL  
[mlmatchup (8)](https://github.com/mbhangui/indimail-mta/wiki/mlmatchup) - collect information on messages and deliveries through multilog  
[multilog (8)](https://github.com/mbhangui/indimail-mta/wiki/multilog) - reads a sequence of lines from stdin and appends selected lines to any number of logs.  
[ofmipd (8)](https://github.com/mbhangui/indimail-mta/wiki/ofmipd) - accept outgoing mail through OFMIP  
[ofmipname (8)](https://github.com/mbhangui/indimail-mta/wiki/ofmipname) - build a name-address database for ofmipd  
[osh (8)](https://github.com/mbhangui/indimail-mta/wiki/osh) - operator shell, a privileged restricted shell  
[pam-multi (8)](https://github.com/mbhangui/indimail-mta/wiki/pam-multi) - PAM module supporting multiple configurable methods  
[pgrphack (8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack) - runs a program in a separate process group.  
[pop3d (8)](https://github.com/mbhangui/indimail-mta/wiki/pop3d) - The Courier POP3 server  
[pop3login (8)](https://github.com/mbhangui/indimail-mta/wiki/pop3login) - The Courier POP3 server  
[postdel (8)](https://github.com/mbhangui/indimail-mta/wiki/postdel) - deliver mail to a user in a virtual domain using postfix  
[proxyimap (8)](https://github.com/mbhangui/indimail-mta/wiki/proxyimap) - IMAP Proxy  
[proxypop3 (8)](https://github.com/mbhangui/indimail-mta/wiki/proxypop3) - POP3 Proxy  
[qhpsi (8)](https://github.com/mbhangui/indimail-mta/wiki/qhpsi) - queue a mail message for delivery  
[qmail-cdb (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-cdb) - prepare data in cdb format for qmail .  
[qmail-clean (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-clean) - clean up the queue directory  
[qmail-command (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command) - user-specified mail delivery program  
[qmail-daned (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-daned) - TLSA Record Checker for IndiMail  
[qmail-direct (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-direct) - deliver mail message directly to Maildir  
[qmail-dk (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-dk) - sign/verify and queue a mail message for delivery  
[qmail-dkim (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-dkim) - sign/verify using DKIM (SSP/ADSP optionally) and queue a mail message for delivery  
[qmail-getpw (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-getpw) - give addresses to users  
[qmail-greyd (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-greyd) - greylisting daemon for IndiMail, qmail and netqmail  
[qmail-inject (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-inject) - preprocess and send a mail message  
[qmail-internals (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-internals) - Overview of qmail internals  
[qmail-local (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-local) - deliver or forward a mail message  
[qmail-lspawn (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-lspawn) - schedule local deliveries  
[qmail-multi (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-multi) - queue multiplexor and filter  
[qmail-newmrh (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-newmrh) - prepare morercpthosts for qmail-smtpd  
[qmail-newu (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-newu) - prepare address assignments for qmail-lspawn  
[qmail-nullqueue (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-nullqueue) - dissapear a mail  
[qmail-popbull (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-popbull) - insert bulletins  
[qmail-poppass (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-poppass) - change passwords from across the network using the setpassword interface  
[qmail-pw2u (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-pw2u) - build address assignments from a passwd file  
[qmail-qmqpc (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpc) - queue a mail message via QMQP  
[qmail-qmqpd (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpd) - receive mail via QMQP  
[qmail-qmtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmtpd) - receive mail via QMTP  
[qmail-qread (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qread) - list outgoing messages and recipients  
[qmail-queue (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue) - queue a mail message for delivery  
[qmail-remote (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-remote) - send mail via SMTP / ESMTP or QMTP  
[qmail-rspawn (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-rspawn) - schedule remote deliveries  
[qmail-send (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send) - deliver mail messages from the queue with rate control  
[qmail-showctl (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-showctl) - analyze indimail configuration, services and queues  
[qmail-smtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd) - receive mail via SMTP  
[qmail-spamfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-spamfilter) - spam filter for indimail  
[qmail-sql (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-sql) - prepare data in MySQL for qmail-smtpd(8) .  
[qmail-start (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-start) - Turn on mail delivery with fixed number of queues or load dependent dynamic queues  
[qmail-tcpok (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpok) - clear TCP timeout table  
[qmail-tcpto (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpto) - print TCP timeout table  
[qmail-todo (8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-todo) - process todo messages from the queue  
[qmailctl (8)](https://github.com/mbhangui/indimail-mta/wiki/qmailctl) - control / query indimail startup / shutdown  
[qmonitor (8)](https://github.com/mbhangui/indimail-mta/wiki/qmonitor) - Monitor queue loads and increase it dynamically  
[qmta-send (8)](https://github.com/mbhangui/indimail-mta/wiki/qmta-send) - standalone mail delivery  
[qscanq (8)](https://github.com/mbhangui/indimail-mta/wiki/qscanq) - qmail virus scanner  
[qscanq-stdin (8)](https://github.com/mbhangui/indimail-mta/wiki/qscanq-stdin) - qmail virus scanner  
[qscheduler (8)](https://github.com/mbhangui/indimail-mta/wiki/qscheduler) - Turn on mail delivery with fixed number of queues or load dependent dynamic queues  
[queue-fix (8)](https://github.com/mbhangui/indimail-mta/wiki/queue-fix) - Create or Repair a qmail queue structure  
[readproctitle (8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle) - maintains an automatically rotated log in memory for inspection by ps (1).  
[recipient-cdb (8)](https://github.com/mbhangui/indimail-mta/wiki/recipient-cdb) - prepare recipients for qmail-smtpd  
[resetquota (8)](https://github.com/mbhangui/indimail-mta/wiki/resetquota) - resets/corrects maildirquota for a Maildir  
[rpclog (8)](https://github.com/mbhangui/indimail-mta/wiki/rpclog) - RPC based log collector  
[run-cleanq (8)](https://github.com/mbhangui/indimail-mta/wiki/run-cleanq) - request cleanq to be run  
[setlock (8)](https://github.com/mbhangui/indimail-mta/wiki/setlock) - runs another program with a file locked.  
[setqload (8)](https://github.com/mbhangui/indimail-mta/wiki/setqload) - Set queue load manually to dynamically add a new queue  
[setuidgid (8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid) - runs another program under a specified account's uid and gid.  
[slowq-send (8)](https://github.com/mbhangui/indimail-mta/wiki/slowq-send) - deliver mail messages from the queue with rate control  
[slowq-start (8)](https://github.com/mbhangui/indimail-mta/wiki/slowq-start) - turn on mail delivery  
[softlimit (8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit) - runs another program with new resource limits.  
[spawn-filter (8)](https://github.com/mbhangui/indimail-mta/wiki/spawn-filter) - Interceptor for qmail-local / qmail-remote  
[splogger (8)](https://github.com/mbhangui/indimail-mta/wiki/splogger) - make entries in syslog  
[sql-database (8)](https://github.com/mbhangui/indimail-mta/wiki/sql-database) - prepare data in MySQL for ctrlenv(8) .  
[sslerator (8)](https://github.com/mbhangui/indimail-mta/wiki/sslerator) - TLS/SSL protocol wrapper  
[supervise (8)](https://github.com/mbhangui/indimail-mta/wiki/supervise) - starts and monitors a service.  
[surblfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/surblfilter) - qmail SURBL blocklist interface  
[surblqueue (8)](https://github.com/mbhangui/indimail-mta/wiki/surblqueue) - qmail SURBL blocklist interface  
[svc (8)](https://github.com/mbhangui/indimail-mta/wiki/svc) - controls services monitored by supervise(8).  
[svctool (8)](https://github.com/mbhangui/indimail-mta/wiki/svctool) - IndiMail/indimail-mta Service Configuration Tool  
[svok (8)](https://github.com/mbhangui/indimail-mta/wiki/svok) - checks whether supervise(8) is running.  
[svscan (8)](https://github.com/mbhangui/indimail-mta/wiki/svscan) - starts and monitors a collection of services  
[svscanboot (8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot) - starts svscan (8) in the service directories, with output and error messages logged through multilog (8).  
[svstat (8)](https://github.com/mbhangui/indimail-mta/wiki/svstat) - prints the status of services monitored by supervise (8).  
[sys-checkpwd (8)](https://github.com/mbhangui/indimail-mta/wiki/sys-checkpwd) - indimail-mta checkpassword program for authentication  
[tai64n (8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n) - puts a precise timestamp on each line.  
[tai64nlocal (8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal) - converts precise TAI64N timestamps to a human-readable format.  
[tai64nunix (8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nunix) - Convert external TAI64N timestamps to fractional seconds since epoch.  
[tcplookup (8)](https://github.com/mbhangui/indimail-mta/wiki/tcplookup) - TCP/IP frontend for inlookup  
[udplogger (8)](https://github.com/mbhangui/indimail-mta/wiki/udplogger) - Receive log message from UDP clients and print on stdout  
[updaterules (8)](https://github.com/mbhangui/indimail-mta/wiki/updaterules) - Rebuild tcp.smtp.cdb with list of static ip stored in tcprules  
[vacation (8)](https://github.com/mbhangui/indimail-mta/wiki/vacation) - auto responder for virtual domain user  
[vcalias (8)](https://github.com/mbhangui/indimail-mta/wiki/vcalias) - convert .qmail to IndiMail valias database  
[vcaliasrev (8)](https://github.com/mbhangui/indimail-mta/wiki/vcaliasrev) - convert IndiMail valias database to .qmail  
[vchkpass (8)](https://github.com/mbhangui/indimail-mta/wiki/vchkpass) - checkpassword program for IndiMail authentication  
[vdelivermail (8)](https://github.com/mbhangui/indimail-mta/wiki/vdelivermail) - deliver mails to users in a virtual domain  
[vdeloldusers (8)](https://github.com/mbhangui/indimail-mta/wiki/vdeloldusers) - remove inactive users  
[vfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/vfilter) - Filter capable MDA for IndiMail  
[vfstab (8)](https://github.com/mbhangui/indimail-mta/wiki/vfstab) - Filesystem balancing Utility  
[vhostid (8)](https://github.com/mbhangui/indimail-mta/wiki/vhostid) - Add, Modify, Delete, Display IndiMail hostid mapping  
[vpriv (8)](https://github.com/mbhangui/indimail-mta/wiki/vpriv) - Set privilege for admin user to run IndiMail commands  
[vproxy (8)](https://github.com/mbhangui/indimail-mta/wiki/vproxy) - Generic Proxy  
[vreorg (8)](https://github.com/mbhangui/indimail-mta/wiki/vreorg) - Recreate Directory Structure Layout for a virtual domain  
[vsetpass (8)](https://github.com/mbhangui/indimail-mta/wiki/vsetpass) - change passwords from across the network using the setpassword interface  
[vsmtp (8)](https://github.com/mbhangui/indimail-mta/wiki/vsmtp) - Setup artificial routes for qmail-remote  
## Section 5 - File Formats and Conventions

[nssd.conf (5)](https://github.com/mbhangui/indimail-mta/wiki/nssd.conf) - NSS database configuration for nssd  
[qmtp (5)](https://github.com/mbhangui/indimail-mta/wiki/qmtp) - Quick Mail Transfer Protocol  
[addresses (5)](https://github.com/mbhangui/indimail-mta/wiki/addresses) - formats for Internet mail addresses  
[dot-qmail (5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail) - control the delivery of mail messages  
[envelopes (5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes) - sender/recipient lists attached to messages  
[indimail-env (5)](https://github.com/mbhangui/indimail-mta/wiki/indimail-env) - indimail-mta environment variables  
[maildir (5)](https://github.com/mbhangui/indimail-mta/wiki/maildir) - directory for incoming mail messages  
[mbox (5)](https://github.com/mbhangui/indimail-mta/wiki/mbox) - file containing mail messages  
[procmailex (5)](https://github.com/mbhangui/indimail-mta/wiki/procmailex) - procmail rcfile examples  
[procmailrc (5)](https://github.com/mbhangui/indimail-mta/wiki/procmailrc) - procmail rcfile  
[procmailsc (5)](https://github.com/mbhangui/indimail-mta/wiki/procmailsc) - procmail weighted scoring technique  
[qmail-control (5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-control) - qmail configuration files  
[qmail-header (5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-header) - format of a mail message  
[qmail-log (5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-log) - the qmail activity record  
[qmail-srs (5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-srs) - qmail srs configuration files  
[qmail-users (5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-users) - assign mail addresses to users  
[rewriting (5)](https://github.com/mbhangui/indimail-mta/wiki/rewriting) - syntactic changes to mail-address host names  
[tcp-environ (5)](https://github.com/mbhangui/indimail-mta/wiki/tcp-environ) - TCP-related environment variables  
## Section 7 - Miscellaneous

[IndiMail (7)](https://github.com/mbhangui/indimail-mta/wiki/IndiMail) - A Multi-host distributed Mail Server  
[authlib (7)](https://github.com/mbhangui/indimail-mta/wiki/authlib) - Courier Authentication Library  
[courier-unicode (7)](https://github.com/mbhangui/indimail-mta/wiki/courier-unicode) - Courier Unicode Library  
[forgeries (7)](https://github.com/mbhangui/indimail-mta/wiki/forgeries) - how easy it is to forge mail  
[indimail (7)](https://github.com/mbhangui/indimail-mta/wiki/indimail) - A Multi-host distributed Mail Server  
[maildirquota (7)](https://github.com/mbhangui/indimail-mta/wiki/maildirquota) - voluntary Maildir quotas  
[maildropex (7)](https://github.com/mbhangui/indimail-mta/wiki/maildropex) - maildrop filtering language examples  
[maildropfilter (7)](https://github.com/mbhangui/indimail-mta/wiki/maildropfilter) - maildrop's filtering language  
[maildropgdbm (7)](https://github.com/mbhangui/indimail-mta/wiki/maildropgdbm) - GDBM/DB support in maildrop  
[multi-queue (7)](https://github.com/mbhangui/indimail-mta/wiki/multi-queue) - indimail's multi queue architecture  
[qmail (7)](https://github.com/mbhangui/indimail-mta/wiki/qmail) - overview of qmail documentation  
[qmail-limits (7)](https://github.com/mbhangui/indimail-mta/wiki/qmail-limits) - artificial limits in the qmail system  
## Section 3 - Library Functions

[add_of (3)](https://github.com/mbhangui/indimail-mta/wiki/add_of) - add two integers, check for arithmetic overflow  
[alloc (3)](https://github.com/mbhangui/indimail-mta/wiki/alloc) - allocate memory  
[array (3)](https://github.com/mbhangui/indimail-mta/wiki/array) - The array library interface  
[array_allocate (3)](https://github.com/mbhangui/indimail-mta/wiki/array_allocate) - make sure array has at least n elements allocated  
[array_bytes (3)](https://github.com/mbhangui/indimail-mta/wiki/array_bytes) - get number of allocated members in array  
[array_cat (3)](https://github.com/mbhangui/indimail-mta/wiki/array_cat) - append one array to another  
[array_cat0 (3)](https://github.com/mbhangui/indimail-mta/wiki/array_cat0) - append 0 byte to an array  
[array_catb (3)](https://github.com/mbhangui/indimail-mta/wiki/array_catb) - append bytes to an array  
[array_cate (3)](https://github.com/mbhangui/indimail-mta/wiki/array_cate) - append subset of one array to another array  
[array_cats (3)](https://github.com/mbhangui/indimail-mta/wiki/array_cats) - append C string to an array  
[array_cats0 (3)](https://github.com/mbhangui/indimail-mta/wiki/array_cats0) - append C string to an array  
[array_equal (3)](https://github.com/mbhangui/indimail-mta/wiki/array_equal) - compare two arrays for equality  
[array_fail (3)](https://github.com/mbhangui/indimail-mta/wiki/array_fail) - switch array to have failed  
[array_get (3)](https://github.com/mbhangui/indimail-mta/wiki/array_get) - get pointer to nth element in array  
[array_length (3)](https://github.com/mbhangui/indimail-mta/wiki/array_length) - get number of allocated members in array  
[array_reset (3)](https://github.com/mbhangui/indimail-mta/wiki/array_reset) - deallocate array  
[array_start (3)](https://github.com/mbhangui/indimail-mta/wiki/array_start) - get pointer to first element in array  
[array_trunc (3)](https://github.com/mbhangui/indimail-mta/wiki/array_trunc) - reduce number of initialized bytes  
[array_truncate (3)](https://github.com/mbhangui/indimail-mta/wiki/array_truncate) - reduce number of initialized bytes  
[assign (3)](https://github.com/mbhangui/indimail-mta/wiki/assign) - assign an integer value, check for truncation  
[byte (3)](https://github.com/mbhangui/indimail-mta/wiki/byte) - The byte library interface  
[caldate (3)](https://github.com/mbhangui/indimail-mta/wiki/caldate) - calendar dates  
[caldate_mjd (3)](https://github.com/mbhangui/indimail-mta/wiki/caldate_mjd) - manipulate calendar dates  
[caltime (3)](https://github.com/mbhangui/indimail-mta/wiki/caltime) - calendar dates and times  
[caltime_tai (3)](https://github.com/mbhangui/indimail-mta/wiki/caltime_tai) - convert calendar dates and times  
[case (3)](https://github.com/mbhangui/indimail-mta/wiki/case) - convert ASCII uppercase bytes to lowercase  
[cdb (3)](https://github.com/mbhangui/indimail-mta/wiki/cdb) - read from a constant database  
[coe (3)](https://github.com/mbhangui/indimail-mta/wiki/coe) - set close-on-exec flag for a descriptor  
[commands (3)](https://github.com/mbhangui/indimail-mta/wiki/commands) - read and obey n-terminated commands  
[config (3)](https://github.com/mbhangui/indimail-mta/wiki/config) - read optional configuration data  
[constmap (3)](https://github.com/mbhangui/indimail-mta/wiki/constmap) - create, search constant search maps  
[datetime (3)](https://github.com/mbhangui/indimail-mta/wiki/datetime) - convert between TAI labels and seconds  
[direntry (3)](https://github.com/mbhangui/indimail-mta/wiki/direntry) - read directory entries  
[env (3)](https://github.com/mbhangui/indimail-mta/wiki/env) - manage the environment  
[qerror (3)](https://github.com/mbhangui/indimail-mta/wiki/qerror) - syscall error codes  
[error_str (3)](https://github.com/mbhangui/indimail-mta/wiki/error_str) - names for syscall error codes  
[error_temp (3)](https://github.com/mbhangui/indimail-mta/wiki/error_temp) - identify soft syscall error codes  
[fd_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/fd_copy) - duplicate a descriptor  
[fd_move (3)](https://github.com/mbhangui/indimail-mta/wiki/fd_move) - renumber a descriptor  
[fifo_make (3)](https://github.com/mbhangui/indimail-mta/wiki/fifo_make) - create a named pipe  
[fmt_8long (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_8long) - write an octal ASCII representation of an unsigned long integer  
[fmt_asn1derlength (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_asn1derlength) - encode unsigned integer like ASN.1 DER length  
[fmt_asn1dertag (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_asn1dertag) - encode unsigned integer like ASN.1 DER tag  
[fmt_double (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_double) - write an ASCII representation of a double  
[fmt_fill (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_fill) - append spaces to a string  
[fmt_int (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_int) - write an ASCII representation of an integer  
[fmt_long (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_long) - write an ASCII representation of a long integer  
[fmt_minus (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_minus) - write '-' for negative integers  
[fmt_pad (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_pad) - pad a string with spaces.  
[fmt_plusminus (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_plusminus) - write '+' or '-'  
[fmt_ulonglong (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_ulonglong) - write an ASCII representation of an unsigned long long integer  
[fmt_utf8 (3)](https://github.com/mbhangui/indimail-mta/wiki/fmt_utf8) - encode 31-bit unsigned integer using UTF-8 rules  
[getln (3)](https://github.com/mbhangui/indimail-mta/wiki/getln) - read one line of data  
[getln2 (3)](https://github.com/mbhangui/indimail-mta/wiki/getln2) - read one line of data  
[greylist (3)](https://github.com/mbhangui/indimail-mta/wiki/greylist) - query qmail-greyd for greylisted records  
[grpscan (3)](https://github.com/mbhangui/indimail-mta/wiki/grpscan) - return array of groups to which the user belongs  
[iarray_allocate (3)](https://github.com/mbhangui/indimail-mta/wiki/iarray_allocate) - get pointer to nth element in iarray  
[iarray_free (3)](https://github.com/mbhangui/indimail-mta/wiki/iarray_free) - free iarray data structure  
[iarray_get (3)](https://github.com/mbhangui/indimail-mta/wiki/iarray_get) - get pointer to nth element in iarray  
[iarray_init (3)](https://github.com/mbhangui/indimail-mta/wiki/iarray_init) - initialize iarray data structure  
[imult16 (3)](https://github.com/mbhangui/indimail-mta/wiki/imult16) - integer multiplication with overflow checking  
[imult32 (3)](https://github.com/mbhangui/indimail-mta/wiki/imult32) - integer multiplication with overflow checking  
[imult64 (3)](https://github.com/mbhangui/indimail-mta/wiki/imult64) - integer multiplication with overflow checking  
[incrypt (3)](https://github.com/mbhangui/indimail-mta/wiki/incrypt) - command line implementation of crypt(3)  
[leapsecs (3)](https://github.com/mbhangui/indimail-mta/wiki/leapsecs) - handle UTC leap seconds  
[login_tasks (3)](https://github.com/mbhangui/indimail-mta/wiki/login_tasks) - perform set of important tasks on login  
[mess822 (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822) - parse a mail message header in RFC 822 format  
[mess822_addr (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_addr) - extract addresses from an RFC 822 field  
[mess822_date (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_date) - print a timestamp in RFC 822 format  
[mess822_fold (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_fold) - wrap lines in an RFC 822 field  
[mess822_quote (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_quote) - encode mail addresses in an RFC 822 field  
[mess822_token (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_token) - tokenize an RFC 822 field  
[mess822_when (3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_when) - extract a timestamp from an RFC 822 field  
[now (3)](https://github.com/mbhangui/indimail-mta/wiki/now) - get current time, in seconds  
[plugin_init (3)](https://github.com/mbhangui/indimail-mta/wiki/plugin_init) - Template for Dynamic SMTP Plugins  
[qgetgrent (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrent) - get group file entry  
[qgetpwent (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwent) - get password file entry  
[qgetservbyport (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservbyport) - get service entry  
[qgetgrent_r (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrent_r) - get group file entry reentrantly  
[qgetgrnam (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrnam) - get group file entry  
[qgetpwent_r (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwent_r) - get passwd file entry reentrantly  
[qgetpwnam (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwnam) - get password file entry  
[qgetservbyname (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservbyname) - get service entry  
[qgetservbyname_r (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservbyname_r) - get service entry (reentrant)  
[qgetservbyport_r (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservbyport_r) - get service entry (reentrant)  
[qgetservent (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservent) - get service entry  
[qgetservent_r (3)](https://github.com/mbhangui/indimail-mta/wiki/qgetservent_r) - get service entry (reentrant)  
[qtime (3)](https://github.com/mbhangui/indimail-mta/wiki/qtime) - transform date and time to ASCII  
[range_ptrinbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/range_ptrinbuf) - range check pointer in buffer  
[range_str2inbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/range_str2inbuf) - range check for string in buffer  
[range_str4inbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/range_str4inbuf) - range check for string in buffer  
[range_strinbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/range_strinbuf) - range check for string in buffer  
[range_validbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/range_validbuf) - range check buffer  
[rewritehost (3)](https://github.com/mbhangui/indimail-mta/wiki/rewritehost) - make syntactic changes to host names  
[scan_8long (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_8long) - parse an unsigned long integer in octal ASCII representation  
[scan_double (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_double) - parse a floating point number in decimal ASCII representation  
[scan_int (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_int) - parse an integer in decimal ASCII representation  
[scan_long (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_long) - parse an long integer in decimal ASCII representation  
[scan_plusminus (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_plusminus) - parse '+' or '-'  
[scan_uint (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_uint) - parse an unsigned integer in decimal ASCII representation  
[scan_ulong (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_ulong) - parse an unsigned long integer in decimal ASCII representation  
[scan_ulonglong (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_ulonglong) - parse an unsigned long integer in decimal ASCII representation  
[scan_ushort (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_ushort) - parse an unsigned short integer in decimal ASCII representation  
[scan_xlong (3)](https://github.com/mbhangui/indimail-mta/wiki/scan_xlong) - parse an unsigned long integer in hexadecimal ASCII representation  
[setuser_privileges (3)](https://github.com/mbhangui/indimail-mta/wiki/setuser_privileges) - set user identity  
[setuserid (3)](https://github.com/mbhangui/indimail-mta/wiki/setuserid) - set user identity  
[sgetopt (3)](https://github.com/mbhangui/indimail-mta/wiki/sgetopt) - get option character from command line  
[str_chr (3)](https://github.com/mbhangui/indimail-mta/wiki/str_chr) - find character in ASCIIZ string  
[str_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/str_copy) - copy an ASCIIZ string  
[str_diff (3)](https://github.com/mbhangui/indimail-mta/wiki/str_diff) - compare two ASCIIZ strings  
[str_diffn (3)](https://github.com/mbhangui/indimail-mta/wiki/str_diffn) - compare two ASCIIZ strings  
[str_len (3)](https://github.com/mbhangui/indimail-mta/wiki/str_len) - find length of ASCIIZ string  
[str_rchr (3)](https://github.com/mbhangui/indimail-mta/wiki/str_rchr) - find character in ASCIIZ string  
[str_start (3)](https://github.com/mbhangui/indimail-mta/wiki/str_start) - compare prefixes of strings  
[str_str (3)](https://github.com/mbhangui/indimail-mta/wiki/str_str) - locate a substring  
[str_tok (3)](https://github.com/mbhangui/indimail-mta/wiki/str_tok) - extract tokens from strings  
[stralloc (3)](https://github.com/mbhangui/indimail-mta/wiki/stralloc) - dynamically allocated strings  
[sub_of (3)](https://github.com/mbhangui/indimail-mta/wiki/sub_of) - subtract two integers, check for arithmetic overflow  
[subgetopt (3)](https://github.com/mbhangui/indimail-mta/wiki/subgetopt) - get option character from command line  
[substdio (3)](https://github.com/mbhangui/indimail-mta/wiki/substdio) - the Sub-Standard Input/Output Library  
[substdio_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/substdio_copy) - copy an entire input to output  
[substdio_in (3)](https://github.com/mbhangui/indimail-mta/wiki/substdio_in) - substdio input routines  
[substdio_out (3)](https://github.com/mbhangui/indimail-mta/wiki/substdio_out) - substdio output routines  
[tai (3)](https://github.com/mbhangui/indimail-mta/wiki/tai) - manipulate times with 1-second precision  
[tai_add (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_add) - add two struct tai  
[tai_approx (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_approx) - return double-precision approximation  
[tai_less (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_less) - compare two struct tai  
[tai_now (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_now) - get current time, with 1-second precision  
[tai_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_pack) - convert TAI64 labels to external format  
[tai_sub (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_sub) - subtract two struct tai  
[tai_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/tai_unpack) - convert to external TAI64 format  
[taia (3)](https://github.com/mbhangui/indimail-mta/wiki/taia) - manipulate times with 1-attosecond precision  
[taia_addsec (3)](https://github.com/mbhangui/indimail-mta/wiki/taia_addsec) - add n seconds to a struct taia  
[taia_now (3)](https://github.com/mbhangui/indimail-mta/wiki/taia_now) - get current time, with 1-attosecond precision  
[taia_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/taia_pack) - convert TAI64NA labels to external format  
[taia_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/taia_unpack) - convert to external TAI64NA format  
[tlsacheck (3)](https://github.com/mbhangui/indimail-mta/wiki/tlsacheck) - query qmail-daned for TLSA domain verification  
[uint16_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_pack) - write an unsigned little-endian 16-bit integer  
[uint16_pack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_pack_big) - write an unsigned big-endian 16-bit integer  
[uint16_read (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_read) - read an unsigned little-endian 16-bit integer  
[uint16_read_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_read_big) - read an unsigned big-endian 16-bit integer  
[uint16_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_unpack) - read an unsigned little-endian 16-bit integer  
[uint16_unpack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint16_unpack_big) - read an unsigned big-endian 16-bit integer  
[uint32_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_pack) - write an unsigned little-endian 32-bit integer  
[uint32_pack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_pack_big) - write an unsigned big-endian 32-bit integer  
[uint32_read (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_read) - read an unsigned little-endian 32-bit integer  
[uint32_read_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_read_big) - read an unsigned big-endian 32-bit integer  
[uint32_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_unpack) - read an unsigned little-endian 32-bit integer  
[uint32_unpack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint32_unpack_big) - read an unsigned big-endian 32-bit integer  
[uint64_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_pack) - write an unsigned little-endian 64-bit integer  
[uint64_pack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_pack_big) - write an unsigned big-endian 64-bit integer  
[uint64_read (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_read) - read an unsigned little-endian 64-bit integer  
[uint64_read_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_read_big) - read an unsigned big-endian 64-bit integer  
[uint64_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_unpack) - read an unsigned little-endian 64-bit integer  
[uint64_unpack_big (3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_unpack_big) - read an unsigned big-endian 64-bit integer  
[umult16 (3)](https://github.com/mbhangui/indimail-mta/wiki/umult16) - integer multiplication with overflow checking  
[umult32 (3)](https://github.com/mbhangui/indimail-mta/wiki/umult32) - integer multiplication with overflow checking  
[umult64 (3)](https://github.com/mbhangui/indimail-mta/wiki/umult64) - integer multiplication with overflow checking  
[wait (3)](https://github.com/mbhangui/indimail-mta/wiki/wait) - check child process status  
