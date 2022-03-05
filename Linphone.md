## Linphone

Linphone is a SIP client app for mobile.

## Configuration

WIP

## PUSH
To improve battery life you can use a PUSH message to wake up and register the Linphone app.
You can send a PUSH message trough the Home Assisant companion app. Here is how to do it.

First you need to know when you are getting called. This can be done with the Asterisk integration or with a webhook like this example:

```
exten => 8003,1,Set(CURL_RESULT=${SHELL(curl -X POST http://localhost:8123/api/webhook/push_sip)%7D)
exten => 8003,n,Wait(4)
exten => 8003,n,Dial(SIP/8003,30,rt)
```

Then you can make a automation to send the message to the Linphone app.

Example:

```
- alias: Send push to activate app
  initial_state: 'on'
  trigger:
    - platform: webhook
      webhook_id: "push_sip" 
  action:
  - service: !secret notify_ha_fabio
    data:
      message: command_activity
      data:
        channel: com.basip.app
        tag: android.intent.action.MAIN
        #intent_class_name: org.linphone.LinphoneLauncherActivity
        intent_class_name: org.linphone.CallActivity
        priority: high
        ttl: 0
```