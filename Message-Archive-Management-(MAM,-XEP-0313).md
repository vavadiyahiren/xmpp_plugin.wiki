### For request message from MAM with applying filters.

    await flutterXmpp.requestMamMessages(String userJid, String requestSince, String requestBefore, String limit);

Parameters:
1. `userJid` - Requested messages user JID
2. `requestSince` - Limit results since (date and time in milliseconds)
3. `requestBefore` - Limit results before (date and time in milliseconds)
4. `limit` - Result page size to

- User can receive message on listener with applied filter for MAM

About MAM
----------
It is a common desire for users of XMPP to want to store their messages in a central archive on their server. This feature allows them to record conversations that take place on clients that do not support local history storage, to synchronise conversation history seamlessly between multiple clients, to read the history of a MUC room, or to view old items in a pubsub node.
[Message Archive Management](https://xmpp.org/extensions/xep-0313.html)


MAM query builder arguments:
[MamQueryArgs](http://download.igniterealtime.org/smack/docs/4.3.3/javadoc/org/jivesoftware/smackx/mam/MamManager.MamQueryArgs.Builder.html)
