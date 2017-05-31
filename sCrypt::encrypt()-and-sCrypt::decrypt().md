# Simple Crypt.
### This library was created for a simple encryption to occult the content of the files to the simple users.

`bool encrypt = sCrypt::encrypt("configToEncrypt.cfg", "outPutFileName.bin");`
`if(encrypt)`
`{`
`cout << "Crypted." << endl;`
`}`

`bool decrypt = sCrypt::decrypt("fileToDecrypt.bin", "outConfigFileName.cfg");`

`if(decrypt)`
`{`
`cout << "File saved, content decrypted." << endl;`
`}`
