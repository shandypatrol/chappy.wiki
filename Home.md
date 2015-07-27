Welcome to the yummy-guacamole wiki!!

## Basic Domain Model

### Users
### Rooms
### Messages

### Sessions
The domain model will track a user session (kind of; need a better name). This will be an abstract connection to the chat server, identified by a unique ID generated when a user authenticates with the session. The domain model will raise notification to attached gateways under the context of a session. This will be to encapsulate logic of which users should get updates to their chat in the domain model, rather than implemented in the gateways themselves. An simple example:
* User A, B and C are all connected and chatting in room X.
* User D is connected, but not in room X.
* User B sends a message. This arrives at the gateway, which notifies the domain controller with a request containing the "new message" operation, user B's current session ID, the room it was sent in, and the chat message itself.
* The domain controller dispatches this to the domain model, which in turn persists the message, and determines that it needs to raise events for the controller to consume. There will be three events

1. User A's session ID, a "new message" header, and the message content.
2. User B's session ID, a "new message" header, and the message content.
3. User C's session ID, a "new message" header, and the message content.

* Note that an event containing User D's session ID is not triggered, as they are not in the room.
* The gateways receiving these three events can simple route the event to the appropriate clients based on the session ID in the message.

## Libraries

* [Doctrine](http://www.doctrine-project.org/)

## Patterns

* [Specification Pattern](https://docs.google.com/presentation/d/1-t4dU9jumNdq2BSmK-sbbJBqeq9FPcD86t3KWPxGahM/edit#slide=id.p)

## Tools

* [Vagrant](https://www.vagrantup.com)