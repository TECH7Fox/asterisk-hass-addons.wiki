# Setup SSL

[HA-SIP](https://github.com/TECH7Fox/HA-SIP) requires SSL for wss. The add-on set's up Asterisk's part of that, but you still need to setup your network/domain to work with it.

## External
WIP

## Internal
If you can't or don't want to forward the necessary ports and only want to use this setup locally, you still need to enable SSL and have a valid certificate.

Because certificates require a domain, you can't have SSL working for a local IP. But there are some ways around this.

### Accept Certificate Manually
You can temporary accept the certificate by going to `https://<YOUR-HA-ADDRESS>:8089/ws`, click continue and accept.
Now your browser accepts this certificate, even if the domain doesn't match.

_**Warning!** This only works for a couple days max. When the certificate changes you have to do this again. This is not a permanent solution!_

### DNS Rewrite
By pointing the domain to the local IP in your DNS, the certificate matches.
This means when you are on your local network and you go to your external HA address it is redirected to your internal IP. 

The easiest way to do this is to install the [Adguard add-on](https://github.com/hassio-addons/addon-adguard-home), go to **rewrite** and configure a DNS rewrite like shown below. Basically your domain rewrites to your internal HA ip address for every port.

![](https://cdn.discordapp.com/attachments/927579367855521812/938207201732997130/unknown.png)