As asterisk and the sip card need SSL and if you don't have your external ports open on your router one way to enable SSL for internal IP is to use a rewrite. This means when you are on your home network and you go to your external duckdns address it is redirected to your internal IP. 

The easiest way is to install adguard addon and go to rewrite and put in a config like this. Basically your external duckdns address rewrites to your internal HA ip address with no ports.

![](https://cdn.discordapp.com/attachments/927579367855521812/938207201732997130/unknown.png)