# ec-ftp Process Flows

# Table of Contents

* [Overall](#overall)
* [Compression](#compression)
* [Encryption](#encryption)

## Overall

When an `ecftpclient` and `ecftpserver` connect and a RETR or STOR command is
issued, the big-picture process flow looks like this:

1. The client issues a RETR command to the server to retrieve a file (or 
   a STOR command to send a file to the server - either way, one party will
   receive a file that the other party will send).
2. The sender takes the original file and compresses it, resulting in a `.comp`
   file which is stored as a temporary file.
3. The sender then takes that temporary `.comp` file and encrypts it, creating
   a `.comp.enc` file which is also stored as a temporary file. The sender also
   deletes the temporary `.comp` file as it is no longer needed.
4. The sender sends this temporary `.comp.enc` file to the receiver, who
   creates their own `.comp.enc` temp file to receive it.
5. Once the receiver has received the file, the sender deletes the temporary
   `.comp.enc` file as it is no longer needed.
6. The receiver then decrypts the received file, creating a temporary `.comp`
   file for the decrypted file which still has to be uncompressed. The receiver
   also deletes the temporary `.comp.enc` file as it is no longer needed.
7. The receiver then uncompresses the file, leaving them with the original
   file, deleting the temporary `.comp` file in the process.


## Compression

When an `ecftpclient` or `ecftpserver` compress a file the process looks like so:

1. The size of the file to be compressed (i.e., the input file) is checked. The
   size is then used to determine how many batches (i.e., how many
   multithreaded iterations) will be necessary to compress this file.
2. The process does the following for as many batches as necessary:
    1. Determine the number of threads needed for this batch. This is the
       maximum number of threads compression is allowed to make use of (as
       specified in `comp.h`) unless this is this the last batch needed, in
       which case one thread working on an input data of the maximum size
       allowed for one thread (as specified in `comp.h`) is created until all
       the input data has been assigned to a thread.
    2. Each thread in the batch has its arguments set. This includes assigning
       it a filestream that is positioned to read the part of the file that that
       thread is responsible for, as well as allocating space for a input buffer
       to store data read from the file, and an output buffer to store the
       data once compressed.
    3. One thread is created for the number of threads in the batch - 1, each
       set the task of compressing their input data, storing the result in
       their output buffer. The last set of thread arguments is not used in the
       creation of a new thread so that the main thread can act as a thread and
       compress some data as well.
    4. The main thread then waits for the other threads, and once all threads
       have completed their work, the main thread loops through their arguments
       (which they will have modified in doing their work), and for each result
       from a thread, write to the output file:
        1. If the compressed data + length of the LZMA props takes the same
           amount of bytes to store as the uncompressed data, then set the
           compressed field in the EC header =0, set the orig_size field in the
           EC header to the size of the uncompressed data, and write the
           uncompressed data.
        2. If the compressed data + length of the LZMA props takes less space
           than the uncompressed data, then set the compressed field in the EC
           header =1, set the orig_size field in the EC header to the size of
           the uncompressed data, set the proc_size field in the EC header to
           the size of the compressed data, and write the compressed data.
3. The file is now compressed!

It's worth noting that the threads must work together in batches, only writing
once they have all finished since the work of a thread working on a given chunk
of bytes from the input file affects the position at which all threads working
on following bytes of data from the input file would write their output data.


## Encryption

(Coming in the future)
