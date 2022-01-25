### Update chat state for start and stop on typing status.

    await flutterXmpp.changeTypingStatus(String userJid, String typingStatus);

Parameters:
1. `userJid` - Updated user JID
2. `typingStatus` - [Chat state types](http://javadox.com/org.littleshoot/smack-xmpp/1.0.3/org/jivesoftware/smackx/ChatState.html)

### Receive user chat state notification.
`chatStateType` = "user chat state type"

About Chat State
----------
This document defines an XMPP protocol extension for communicating the status of a user in a chat session, thus indicating whether a chat partner is actively engaged in the chat, composing a message, temporarily paused, inactive, or gone.
[Chat State Notifications](https://xmpp.org/extensions/xep-0085.html)

Chat state types:
[ChatState](http://javadox.com/org.littleshoot/smack-xmpp/1.0.3/org/jivesoftware/smackx/ChatState.html)
