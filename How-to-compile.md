# The files included<br/>
The included files are compiled for MinGW w64.<br/>
## Using another compiler<br/>
If you use another compiler you need to compile the files yourself. For ZMQ go [here](http://wiki.zeromq.org/build:_start), for Botan go [here](https://botan.randombit.net/handbook/building.html).<br/>
Once compiled put the files in the correct directories:<br/>
\\ -Root folder<br/>
\- \\ -External<br/>
\- | \\ -Botan<br/>
\- |  | \\ -include<br/>
\- |  | - \\ -botan<br/>
\- |  | - - \\ ->**All .h files from Botan**<br/>
\- | \\ -lib<br/>
\- | - \\ ->**libbotan-2.a**<br/>
\- \\ -ZMQ<br/>
\- - | \\ -include<br/>
\- - | - \\ ->**All .h files from ZMQ**<br/>
\- - | \\ -lib<br/>
\- - - - \\ ->**libzmq.a**<br/>
