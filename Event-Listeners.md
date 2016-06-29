# Event Listener
  Event Listener is a base class for classes used to event handling. It's capable of some type of events, determined by the overridable ``isInterestedIn`` method. By default, there is an event-id-based event filter implemented.
## Components
  It can only be used with one Component. Component calls the 'handle' method on a listener, that is interested in some event.