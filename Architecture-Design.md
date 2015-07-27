## Option 1 - HTTP-only

* RESTfully-inspired, though no need to be pure REST.
* PHP MVC framework

### Advantages
All familiar with the kind of stack involved.
We can get coding quickly.

### Disadvantages
Not utilising more modern/efficient architectures for the problem.
Potentially limits any success beyond a pet-project this may have.

## Option 2 - A modularised, service-oriented architecture

![](https://docs.google.com/drawings/d/1ybT8wQQkWCi3SNtmSDilSX15GWARp_PQPBHI08QwLTw/pub?w=986&h=611)

* The domain model is responsible for the application logic. Its control would receive events from the gateways which would affect the model. The model would in return raise any necessary events to be received by the controller and dispatched to any attached gateway servers.
* The gateway servers would manage connections from the outside world, and signal to the domain model controller when a client requests an action (such as submitting a message) or data (get me all messages for a chat room).
* Authentication and user records would be managed by the domain model, but it would not maintain any knowledge of connected user state etc.
The HTTP and WS gateways in the diagram are an example, we could only implement one of these, or more.
* I imagine the gateway servers would have some logic in them themselves, filtering events from the domain model to make sure the relevant users received the message.
* Domain model itself would be pure PHP. We wouldn’t need an MVC framework, just components, persistence libraries etc.
* Communication between the model and gateways would be cross-process, possibly using something like [RabbitMQ](https://www.rabbitmq.com/tutorials/tutorial-one-php.html) or [ZeroMQ](http://zeromq.org/).
* The domain model controller could be a daemon process written in whatever language (PHP: React, JS: NodeJS), which forks PHP scripts when it receives a request from a gateway. The PHP script will run the domain model and do the work, returning responses to the initiating controller daemon. The controller becomes a CGI-like process, playing a role similar to php-fpm in standard HTTP web-server/fpm stacks.

### Advantages 
Solution allows for experimentation, new technologies.
Separation of model allows us to use chat-appropiate protocols for client/server communication.

### Disadvantages
(Overly?) complex is too much for a small starter project?
A lot of architecture concerns, rather than a focus on the code itself. Although these kind of architectural constraints may force us to reason about code design choices in interesting ways.