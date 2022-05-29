# The server<br/>
The server waits for incoming messages, 'LennyIndustries|LIES_Server|', here you can request some data:<br/>
- Encrypt / Decrypt: encrypt or decrypt data.<br/>
- Key: the public RSA key of the server.<br/>
- UUID: a new UUID.<br/>
- Ping: the server repies with 'LennyIndustries|LIES_Pong', use this to check if the server is online.<br/>
## Encrypt / Decrypt<br/>
To encrypt or decrypt data the server will need and request additional data. The first message sent (Encrypt/Decrypt) **must** have '|UUID' attached to it where 'UUID' is a UUID previously requested from the server. Then the server will send the info requests back to this UUID as follows 'LennyIndustries|LIES_Client_UUID|Data' where UUID is the client's UUID and Data is well data, the server will now **only** listen to 'LennyIndustries|LIES_Server_UUID|Data' where UUID is the client's UUID and Data is still data.<br/>
The server will request the key used to encrypt data sent, the key must be encrypted using the server's public key. After this it will request text, image, and passwd, it does not need all this, based on what it gets it will try to run a command or send an error back.<br/>
**All the data EXCEPT the key and the prefix 'LennyIndustries|LIES_Server_UUID|' is expected to be encrypted using the key, the key itself is expected to be encrypted using the server's public key! The server will encrypt any data sent back using the key EXCEPT the prefix 'LennyIndustries|LIES_Client_UUID|'.<br/> _NEVER ENCRYPT THE PREFIX_, this will lead to messages not being received!**<br/>
## Encryption used<br/>
To encrypt and decrypt messages and the text if requested (full encryption/dectyption & encryption/decryption of text), Botan is used. to generate the RSA key set the server uses `Botan::RSA_PrivateKey` of size bits if provided. The keys are encoded using `Botan::PKCS8::PEM_encode` -private, `Botan::X509::PEM_encode` -public. The other encryption is based on a symmetric key: `pbkdf_iterations` with 100000 iterations, this is password-based, **Do not use salt/tweak, the server does not expect this and decryption WILL fail!** pbkdf is created as follows: `pbkdf(Botan::PBKDF::create("PBKDF2(SHA-256)"))`. To encrypt `Botan::Cipher_Mode::create("AES-256/SIV", Botan::ENCRYPTION)` is used, for decryption, `Botan::Cipher_Mode::create("AES-256/SIV", Botan::DECRYPTION);`<br/>
Have a look at the code for precise operations.<br/>
## Diagram<br/>
![Untitled Document](https://user-images.githubusercontent.com/10868197/170879922-e7a7a722-e982-43bf-b496-3ff4f388f8aa.png)

