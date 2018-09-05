1. Download the current Streamlabs Chatbot version:\
[https://streamlabs.com/chatbot](https://streamlabs.com/chatbot) 
  
2. Download and install Python 2.7.13 since that's needed for Chatbot and the Script features:\
[https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi](https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi) \
\
![Python 2.7.13 #1](https://github.com/CyberHumi/Documents/blob/master/images/python2713%231.png) \
![Python 2.7.13 #2](https://github.com/CyberHumi/Documents/blob/master/images/python2713%232.png)

3. Open the Streamlabs Chatbot and go to the `Scripts` tab in the left sidebar.\
Click on the cogwheel in the top right and set your Python directory to the `Lib` folder where you installed Python\
(By default it should be `C:\Python27\Lib`).\
\
![Python Lib path](https://github.com/CyberHumi/Documents/blob/master/images/slcb_python.png)

4. Download and install Python 3.6 or newer for nanoleaf interface:\
[https://www.python.org/downloads/](https://www.python.org/downloads/)\
\
![Python 3.7 #1](https://github.com/CyberHumi/Documents/blob/master/images/python37%231.png) \
![Python 3.7 #2](https://github.com/CyberHumi/Documents/blob/master/images/python37%232.png) \
![Python 3.7 #3](https://github.com/CyberHumi/Documents/blob/master/images/python37%233.png) \
\
Open Windows command prompt as administrator\
Download and install nanoleaf interface (`C:\Python37\Scripts\pip install nanoleaf --upgrade`) \
If necessary upgrade pip (`C:\Python37\python -m pip install --upgrade pip`)\
Download and install websocket-client (`C:\Python37\Scripts\pip install websocket-client`)\
\
![Python 3.7 #4](https://github.com/CyberHumi/Documents/blob/master/images/python37%234.png)

5. Get a Nanoleaf Aurora auth. token:\
`Start` &rarr; `Python 3.7` &rarr; `IDLE (Python 3.7 64-bit)`\
\
&gt;&gt;&gt; from nanoleaf import setup\
&gt;&gt;&gt; ipAddressList = setup.find_auroras()\
&gt;&gt;&gt; print(ipAddressList)\
&gt;&gt;&gt; token = setup.generate_auth_token("192.168.x.y")\
&gt;&gt;&gt; print(token)\
\
![NA generate token](https://github.com/CyberHumi/Documents/blob/master/images/nanoleaf_token.png) \
\
Note the IP address and token. You need them later.

6. Import the `NA Effect Changer` script into the SL Chatbot. You can use the Import function via the button on the top right in the `Scripts` tab.\
(By default it should be `C:\Users\<Username>\AppData\Roaming\Streamlabs\Streamlabs Chatbot\Services\Scripts`)

7. Go back to the `Scripts` tab in SL Chatbot and rightclick the background and click `Reload Scripts`.
Afterwards the list of installed scripts should appear and you can start configuring those.

8. Rightclick on the `NA Effect Changer` script and click `Insert API Key`.\
\
![SLCB Scripts](https://github.com/CyberHumi/Documents/blob/master/images/slcb.png)

9. Customize `NA Effect Changer` parameters.\
Insert Nanoleaf Aurora IP and token from step 5.\
Insert Python3 installation directory. (By default it should be `C:\Python37`)\
Configure the Nanoleaf Aurora effects with your Android or iOS app\
Insert effect name and effect duration under the event which should trigger the effect change.\
\
![NAEC Settings #1](https://github.com/CyberHumi/Documents/blob/master/images/slcb_altsmall.png)\
![NAEC Settings #2](https://github.com/CyberHumi/Documents/blob/master/images/config_effects.png)\
Please note: The names are case-sensitive

10. Go back to the `Scripts` tab in Chatbot and rightclick the background and click `Reload Scripts` again.
This generates the file NAEC_SLCB_CLIENT.bat. You can find it in the script folder.

11. Execute NAEC_SLCB_CLIENT.bat while Streamlabs Chatbot is running. Do not close the Command Prompt window.\
\
![NAEC_SLCB_CLIENT](https://github.com/CyberHumi/Documents/blob/master/images/wsclient.png)

For troubleshooting
* [FAQ / Troubleshooting](https://github.com/CyberHumi/Chatbot-Scripts/wiki/FAQ---Troubleshooting)
* [open new issue](https://github.com/CyberHumi/Chatbot-Scripts/issues)
* [Discord #scripts](https://discord.gg/qJb6F4n)