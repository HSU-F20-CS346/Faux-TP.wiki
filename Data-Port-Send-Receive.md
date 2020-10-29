# Data Port Send/Receive
### Documentation
Our data port allows for the encoding and decoding of files into bits along with the encryption and decryption of those bits.  We make a connection to a peer and allow for both the sending and receiving of data.  We have a class dedicated to our current working file, which is how we manipulate whatever data is being sent/received. 

We make a number of assumptions in our code, as to what server we will be making a connection to, as well as the flags and file paths sent from the control port.

In the case that we received a SEND flag, we take the available file from the given file path and encode it into UTF8 format, and write the contents to a binary writer.  On the opposite end whenever a RECV flag is received, we read and decode the previously encoded file.