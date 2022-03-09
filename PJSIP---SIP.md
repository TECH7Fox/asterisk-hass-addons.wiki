This page is WIP

# Migrate to PJSIP
The add-on now uses pjsip instead of chan_sip.

Here is how to migrate your sip.conf configuration to pjsip.
[Migrate from chan_sip to res_pjsip](https://wiki.asterisk.org/wiki/display/AST/Migrating+from+chan_sip+to+res_pjsip).

# How to enable chan_sip

WIP

Chan_sip was replaced by pjsip. But if you still want to use it, do the following.

`modules.conf`

Remove this line:
```
noload => chan_sip
```

Change the port to 5160 or another unused port.
You don't want to disable pjsip if you are using the auto generated webrtc extensions.
