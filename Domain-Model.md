

### Users
### Rooms
### Messages

### Sessions
The domain model will track a user session (kind of; need a better name). This will be an abstract connection to the chat server, identified by a unique ID generated when a user authenticates with the session. The domain model will raise notification to attached gateways under the context of a session. This will be to encapsulate logic of which users should get updates to their chat in the domain model, rather than implemented in the gateways themselves. A simple example:
* User A, B and C are all connected and chatting in room X.
* User D is connected, but not in room X.
* User B sends a message. This arrives at the gateway, which notifies the domain controller with a request containing the "new message" operation, user B's current session ID, the room it was sent in, and the chat message itself.
* The domain controller dispatches this to the domain model, which in turn persists the message, and determines that it needs to raise events for the controller to consume. There will be three events

 Session ID | Header        | Other
------------|---------------|----------------
User A      | "new message" | message content
User B      | "new message" | message content
User C      | "new message" | message content

* Note that an event containing User D's session ID is not triggered, as they are not in the room; this determination is the responsibility of the domain model.
* The gateways receiving these three events can simple route the event to the appropriate clients based on the session ID in the message.