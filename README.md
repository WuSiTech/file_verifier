# file_verifier

This is a CLI tool that can calculate MD5, SHA-1/SHA-256, and CRC checksums and compare a file against a hash.

I suggest copying the .exe to C:\Windows or adding its directory to the system PATH so you can use it anywhere. :)

Sorry for being careless with the code; I can't find the original source code on my PC. :(

Anyway, it's just a simple tool—just use it.

#SEE RELEASES

Usage:

  v file
    
  v -md5|-sha1|-sha256|-crc file
    
  v <file> "string"
  
  v -algo file "string"
  
  v -algo "string" file

    string = file_hash
    file is file . :D
