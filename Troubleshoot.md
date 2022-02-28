# Common errors

WIP
If you know any errors you can add them here. (Public wiki is enabled)

Here are the most common errors.

## Home Assistant lovelace Card "HA-SIP"

### Cannot read properties... `extension`
This is because it couldn't find any extension with the same person as the one logged in.

Make sure you have a extension with the person you are logged in as.

### Error 9006
Your certificate is not accepted. Check if SSL is working by going to `https://<ASTERISK-IP>:8089/ws`. It should say `Upgrade Required`.

### Requested device not found
The browser can't find your microphone or camera if you enabled video. Make sure that the microphone and camera are set in your browser settings.

### Requested device not available in secure envirement
Either the browser can't find your microphone or camera, or you haven't setup SSL properly.

## Home Assistant Asterisk Integration

TBD

## Home Assistant Asterisk Add-on
### Accessing Asterisk CLI
Install the enhanced SSH & Web terminal addon from the HA community.
Disable protection mode to be able to access the docker host from the command line.

Then run 
```
docker exec -it addon_b35499aa_asterisk asterisk -rvvvvddd
```