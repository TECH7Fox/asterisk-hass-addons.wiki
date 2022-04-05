
# How to configure the Dahua VTO doorbell with the Asterisk addon

## VTO

### Network settings
![](https://user-images.githubusercontent.com/29582865/148691410-64faf7a3-78b5-4931-8149-c66d1c4209f7.png)

1. Disabled
2. DSS Express/DSS Pro
3. Your HA IP
4. 5060
5. The username you configured in the extension (sip_custom.conf)
6. The password you configured in the extension (sip_custom.conf)
7. I think it does not matter but I left the default VDP
8. You can leave it empty, but it does not matter
9. You can leave it empty, but it does not matter
10. You can leave it empty, but it does not matter
11. You can leave it empty, but it does not matter
12. You can leave it empty, but it does not matter
13. You can leave it empty, but it does not matter
14. Disabled

### Local settings
![](https://user-images.githubusercontent.com/29582865/148691564-cf0ccfc2-c533-492f-a6a7-15e431d5f345.png)

1. The number which the doorbell will call. Use 444 if you want to park the call until you answer. That way you don't need a 24/7 registered extension. More info [here](https://github.com/TECH7Fox/asterisk-hass-addons/wiki/parking).
2. The number of the doorbell, make sure you created an extension for it in `/config/asterisk/pjsip_custom.conf`.

## Asterisk add-on
Example `/config/asterisk/pjsip_custom.conf`

```
; Place your own extensions here.

[8001]
type=friend
host=dynamic
context=default
transport=udp
username=8001
secret=1234
callerid="doorbell" <8001>
```