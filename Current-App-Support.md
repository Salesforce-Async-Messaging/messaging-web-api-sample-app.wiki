# Current App Support
The following enums are currently supported features and/or functionalities in the latest version of the sample app.

## Server-Sent Events 
Refer to [documentation](https://developer.salesforce.com/docs/service/messaging-api/references/about/server-sent-events-structure.html) for more info on server-sent event types.
1. CONVERSATION_MESSAGE
2. CONVERSATION_PARTICIPANT_CHANGED
3. CONVERSATION_ROUTING_RESULT
4. CONVERSATION_DELIVERY_ACKNOWLEDGEMENT
5. CONVERSATION_READ_ACKNOWLEDGEMENT
6. CONVERSATION_TYPING_STARTED_INDICATOR
7. CONVERSATION_TYPING_STOPPED_INDICATOR
8. CONVERSATION_CLOSE_CONVERSATION

## Message Types 
Refer to [documentation](https://developer.salesforce.com/docs/service/messaging-api/references/about/message-types-format-types.html#message-types) for more info on message types.
1. StaticContentMessage

## Message Format Types 
Refer to [documentation](https://developer.salesforce.com/docs/service/messaging-api/references/about/message-types-format-types.html#format-types) for more info on format types.
1. Text

# Feature-specific Support and Limitations
## User Verification / Authenticated Conversations
Only unauthenticated conversations are currently supported. 
User Verification is not yet implemented in the sample app.

## Pre-Chat
1. Pre-Chat UI support is added for all the form field types supported in the Embedded Service Deployment.
2. Pre-Chat support is added to both display frequency configurations i.e. 'Every Conversation' or 'Every Session'.
3. Hidden Pre-Chat support is not implemented in the app.

## Session Continuity 
- App supports session continuity for Messaging Conversations in the same browser tab only, i.e. reloading a page in the same tab should continue an open conversation.
- Read/Delivered acknowledgements are not rendered after reload in the sample app.

