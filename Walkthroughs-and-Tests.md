# Walkthroughs and Tests

## Table of Contents

* [0. Testing Setup](#0-testing-setup)
* [1. ls/LIST](#1-lslist)
* [2. get/RETR](#2-getretr)
* [3. put/STOR](#3-putstor)
* [4. Seeing the .enc and .comp files](#4-seeing-the-enc-and-comp-files)
* [5. Seeing packet activity on Wireshark](#5-seeing-packet-activity-on-wireshark)


## 0. Testing Setup

1. In one terminal, start the server:

```
cd ec-ftp/
cd bin/ecftpserver/
./ecftpserver <listen-port>
```

For example:

```
./ecftpserver 45678
```

2. In another terminal, start the client:

```
cd ec-ftp/
cd bin/ecftpclient/
./ecftpclient <server-ip> <server-listen-port>
```

For example: (make sure you run the server first)

```
./ecftpclient 127.0.0.1 45678
```

If your ecftpclient says its connection was denied, make sure you entered the
same port for both your ecftpserver and ecftpclient. If you did, try a different
port. You will interface with the server through the client, you cannot run any
commands on the server side, but you will see some output that might be
helpful. section, and also you may need to copy a variety of files into both
your `ec-ftp/bin/ecftpserver/` directory (for the client to access) and into your
`ec-ftp/bin/ecftpclient/` directory (for the client to put). Once this is all
done, you are ready to perform any of the other tests described on this page.

## 1. ls/LIST

1. From your `ecftpclient` terminal, type `ls` at the `ecftpclient` prompt and hit
   enter to see what files the server has.
2. Your `ecftpclient` terminal should receive list of all the files in the
   current directory of the server.

## 2. get/RETR

1. From your `ecftpclient` terminal, type `ls` at the `ecftpclient` prompt and hit
   enter to see what files the server has.
2. To retrieve a file from the server, type `get <filename>` and wait to
   receive the file.
3. It should appear (byte for byte identical to the original on the server, in
   content and name) in your `ec-ftp/bin/ecftpclient` directory!

## 3. put/STOR

1. If you are running the `ecftpclient`, press Ctrl+C to kill the process. From
   your `ec-ftp/bin/ecftpclient` directory, run the shell
   command `ls` to see what files your client has access to. Then startup the
   client again with the command: `./ecftpclient <server-ip>
   <server-listen-port>`
2. From your `ecftpclient` terminal, type `ls` at the prompt and hit enter to see
   what files the server has (we don't want to overwrite any of them!)
3. To put a file from the server, type `get <local-filename>` (where
   `<local-filename>` is  one of the filenames printed by the shell command
   `ls` in step 1) and wait to receive the file.
4. It should appear (byte for byte identical to the original on the server, in
   content and name) in your `ec-ftp/bin/ecftpclient` directory!

## 4. Seeing the .enc and .comp files

1. Press Ctrl+C in both your `ecftpclient` terminal and your `ecftpserver` terminal
   if they are running.
1. Edit `src/ec-ftp.h` and change `KEEP_TEMP_ENC_FILES` to `1` and
   `KEEP_TEMP_COMP_FILES` to `1` as well.
2. Now compile the project again (`cd src` followed by `make`), and start
   `ecftpserver` in one terminal and `ecftpclient` in another as explained
   in the "Running the code" above.
3. Now when you PUT or GET (from the `ecftpclient` prompt:`put <filename>` or
   `get <filename>, respectively) a file, the temporary .comp-XXXXXX and
   .comp.enc-XXXXXX files on both the server and client won't be cleaned up so
   you can see them!

## 5. Seeing packet activity on Wireshark

1. Open up wireshark and select "Loopback: lo" as the interface you want to
   capture on
2. In the filter bar, type "tcp"
3. From your ecftpclient terminal (assuming you are running an `ecftpserver` in one
   terminal and have a connected `ecftpclient` in another), type `ls` at the
   `ecftpclient` prompt and hit enter.
4. You should see a sudden burst of about 20-30 packets that represent that
   request and its response by the server.
5. Similarly, at the `ecftpclient` prompt we can request a file from the server
   with `get <filename>` (make sure you have put a file for testing in your
   `bin/ecftpserver/` directory!). If we look at Wireshark, we should first see a
   20-30 packet burst from the original request, followed by a brief pause as
   the server compresses the requested file, then encrypts it. Following that
   pause, we should see many (depends on the filesize) packets being sent (this
   is the file being transferred over the network), then another pause as the
   receiver decrypts and then uncompresses the file at which point we see one
   last tiny set of packets which are the receiver telling the sender they
   received the file successfully.
