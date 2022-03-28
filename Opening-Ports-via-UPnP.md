***This feature requires autobet version 1.4.0 or higher***

## Description
If you don't want to manually open the ports required for the web server to access the web ui from outside your network and your internet modem supports [Universal Plug and Play (UPnP)](https://en.wikipedia.org/wiki/Universal_Plug_and_Play), you can allow autobet to open the ports automatically.

### How it works
* Your router gets discovered on your local network
* If the router was found, a request to open up the required ports will be sent to the router
* The ports will stay open for an hour, after that, if
    * autobet is still running, the request will be refreshed to keep the ports opened
    * autobet or its web server was stopped, the router will automatically close the ports
* Once autobet or its web server is stopped, a request to close the ports will be sent to your router

## Enable UPnP
1. Enable UPnP in your router's configuration (you may find guides for your specific model online)
2. Stop the web server inside autobet
3. Enable UPnP support inside autobet by checking the switch for that:

![Screenshot 2022-03-28 124033](https://user-images.githubusercontent.com/28785953/160381309-fc65f75c-e33f-42f0-8384-305649b694e2.png)

4. Re-start the web server. Notice that the startup now takes longer as the ports must be opened before the server is started.
