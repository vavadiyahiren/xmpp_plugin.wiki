### For update user presence type and mode.

    await flutterXmpp.changePresenceType(String presenceType, String presenceMode);

Parameters:
1. `presenceType` - [Presence type](http://javadox.com/org.igniterealtime.smack/smack-core/4.1.1/org/jivesoftware/smack/packet/Presence.Type.html)
2. `presenceMode` - [Presence mode type](http://javadox.com/org.igniterealtime.smack/smack-core/4.1.1/org/jivesoftware/smack/packet/Presence.Mode.html)

### Receiving other user presence.
1. `type` = "presence"
2. `from` = "userJid"
3. `presenceType` = "user presence type"
4. `presenceMode` = "user presence mode"

About Presence
----------
[Presence XEP-0045](https://xmpp.org/extensions/xep-0045.html#bizrules-presence)

Presence mode types:
[Presence.Mode](http://javadox.com/org.igniterealtime.smack/smack-core/4.1.1/org/jivesoftware/smack/packet/Presence.Mode.html)

Presence types:
[Presence.Type](http://javadox.com/org.igniterealtime.smack/smack-core/4.1.1/org/jivesoftware/smack/packet/Presence.Type.html)