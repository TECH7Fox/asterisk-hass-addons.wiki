# How to accept calls from a doorbell

If you have your SIP doorbell connected to the add-on, you need to choose and configure a dialplan to send the call to the right place.
This could be complicated depending on if you have a 24/7 registered extension.

The dialplan is set in `extensions.conf`.

## Registered

If you do have a device which is always registered to accept incoming calls, you can use the normal _**Dial**_ way.

The add-on already has a default dialplan extension that calls the extension your trying to reach.

### Dial

This code calls 101 when 777 is called.
`60` is timeout.
```
exten => 777,1,Dial(SIP/101,60)
```

More info about Dial [here](https://wiki.asterisk.org/wiki/display/AST/Asterisk+13+Application_Dial).

### Dial Group

If you have multiple registered devices you can call multiple and connect to the first one that accept's the call.

This code calls 101 when 777 is called.
`60` is timeout.
```
exten => 777,1,Dial(SIP/101&SIP/102&SIP/103,60)
```

## Unregistered

When you don't have a device that's registered 24/7, you can't call it directly. Then you can let HA send a message and register a device manually, to get the incoming call or call a extension to retrieve the call.

The [HA-SIP](https://github.com/TECH7Fox/HA-SIP) card can _autocall_ a number from a [notification action](https://companion.home-assistant.io/docs/notifications/actionable-notifications/). Set `?url=<NUMBER>` behind the URL.

### Parking

With parking, the doorbell parks itself and wait for the other to retrieve the call.
[The add-on includes parking by default.](https://github.com/TECH7Fox/Asterisk-add-on/wiki/parking)

The parking space is configured in `res_parking.conf`.
```
[default]
parkext => 700
parkpos => 701-703
context => parkedcalls
parkingtime => 60
comebacktoorigin = no
comebackcontext = parkedcallstimeout
parkedmusicclass = default
```

```
; for doorbell
exten => 777,1,Park(,s)

; for other user. 701 is the parking position.
exten => 888,1,ParkedCall(default,701)
```

[Here](https://wiki.asterisk.org/wiki/display/AST/Asterisk+16+Configuration_res_parking) are all the options for parking.
### Conference

By using a conference the doorbell also waits for someone else to join the conference room.
For this you also need to configure a conference room and users in `confbridge.conf`.

```
[admin_user]
type=user
marked=yes
admin=yes
music_on_hold_when_empty=yes
quiet=yes

[default_user]
type=user
wait_marked=yes
end_marked=yes
music_on_hold_when_empty=yes
quiet=yes

[myconferenceroom]
type=bridge
max_members=10
```

Then call the room with the correct user from the dialplan.
```
; for the doorbell
exten => 777,1,Progress()
exten => 777,2,Wait(1)
exten => 777,3,ConfBridge(1,myconferenceroom,default_user)

; for the other user
exten => 888,1,Progress()
exten => 888,2,Wait(1)
exten => 888,3,ConfBridge(1,myconferenceroom,admin_user)
```

Look [here](https://wiki.asterisk.org/wiki/display/AST/ConfBridge+Configuration) for all the conference settings.

### Redial

You can also try to redial until someone picks up. But this could give a lot of missed calls.

- `wait.wav` is the waiting music. 
- `4` is the seconds between each try.
- `10` is the amount of tries.

```
exten => 777,1,Progress()
exten => 777,n,RetryDial(wait.wav,4,10,SIP/100&SIP/8002&SIP/101) 
```

### Queue

WIP (I have no clue what a queue is)
[Queues](https://wiki.asterisk.org/wiki/display/AST/Building+Queues)