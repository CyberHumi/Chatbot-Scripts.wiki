Q:\
I you got "not supported between instances of 'float' and 'NoneType'" messages\
\
![NAEC_SLCB_CLIENT](https://github.com/CyberHumi/Documents/blob/master/images/python37%235.png)
\
A:\
There is currently (version 0.51.0) a bug in the python [websocket-client]( https://github.com/websocket-client/websocket-client) package ([https://github.com/websocket-client/websocket-client/issues/466](https://github.com/websocket-client/websocket-client/issues/466)). Downgrade the websocket-client (C:\Python36\Scripts\pip install -Iv websocket-client==0.48.0)