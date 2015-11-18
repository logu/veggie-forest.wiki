

# Application
* Manage the sub applications
* Plays the role of mediator for those sub applications
* Has a layout to enable the use of modules common to multiple sub applications
* Has access to the entities (data manager)
* Has access to the services (singleton modules providing common functionalities which doesn’t rely on instantiated classes)
* Communicates with its sub applications through the application channel

# Sub application
* Manages its modules
* Plays the role of mediator for those modules
* Has a layout
* Has a router
* Communicates with the application through the application channel
* Communicates with its modules through it’s own subApp channel

# Communication
* The descendant communication can use radio channels for global actions (i.e. : logged).
* Or direct method calls on “child” elements.
* The ascendant communication should always be based on radio channels. This will help us avoid tight coupling.
