# Commands:<br/>
**ALL COMMANDS MUST BE PREFIXED WITH '-'**<br/>
**IF A COMMEND TAKES AN ARGUMENT IT MUST BE GIVEN RIGHT AFTER THE COMMAND**<br/>
'[]' -> required.<br/>
'{}' -> only one of all listed options.<br/>
'()' -> optional.<br/>
'--' -> the command takes an argument.<br/><br/>
localhost: you are hosting the broker.<br/>
local: the broker is on the same network as you.<br/>
internet: you connect to the broker over the internet.<br/>
## Server:<br/>
[{localhost}, {local}, {internet}]<br/>
(keyBits --): the amount of bits used to generate the RSA key.<br/>
(log --): the name of the logfile.<br/>
## Client:<br/>
[{localhost}, {local}, {internet}]<br/>
[{encrypt}, {decrypt}]: wheter to encrypt or decrypt.<br/>
(log --): the name of the logfile.<br/>
(image --): the image file.<br/>
(text --): the text file.<br/>
(passwd --): a password used to encrypt.<br/><br/>
**If not enough data is provided the server will send back an error!**<br/>
### Posible combinations:<br/>
Input to client -> _description_ -> _**output**_<br/>
<br/>
Encrypt & Image & Text & Passwd -> _full encryption_ -> _**Image**_<br/>
Encrypt & Image & Text -> _partial encryption_ -> _**Image**_<br/>
Encrypt & Text & Passwd -> _encryption of text only_ -> _**Text**_<br/>
<br/>
Decrypt & Image & Passwd -> _full decryption_ -> _**Text**_<br/>
Decrypt & Image -> _partial decryption_ -> _**Text**_<br/>
Decrypt & Text & Passwd -> _decryption of text only_ -> _**Text**_<br/>
<br/>
Encrypt/Decrypt & Text -> _CRC32 of text_ -> _**CRC32 as hex in text format**_<br/>
Encrypt & Image -> _CRC32 of image_ -> _**CRC32 as hex in text format**_<br/><br/>
A full encryption/decryption will not only put/get the text in/from the image like a partial does but also encrypt the text using a password. Text-only encryption/decryption will encrypt/decrypt the text using a password. CRC32 of text/image will only return the CRC32 of the file, this, for example, can be used to verify the files before decrypting to be sure the file is not tampered with.<br/>
Do note that only if an image is used the encryption will add salt, otherwise only a password is used.<br/><br/>
This is handled by the server, the server selects an option based on data provided, but it is what the client has access to and can send to the server. So you could make a program that only requests CRC32s of the files, but do keep in mind that other data is also requested, [as depicted here](https://github.com/LennyIndustries/LIES/wiki/How-does-it-work#diagram).