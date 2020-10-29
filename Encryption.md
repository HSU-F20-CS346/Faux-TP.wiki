# Encryption
### Documentation
In our data port, we take an authentication key created in the login phase and use that to encrypt and decrypt the data sent and received as it is being sent and received with a simple function.  We take in a byte array along with the previously mentioned key, loop through our message, randomly change it, and return it.  This is done as data is being sent.

The same function is used to decrypt our data, and is done whenever a RECV flag is received as data is being read.