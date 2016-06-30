# Event Listener
  Event Listener is a base class for classes used to event handling. It's capable of handling some type of events, determined by the overridable ``isInterestedIn`` method. By default, there are two event filtering strategies implemented - by a type name and by a type class.
## Components
  It can only be used with one Component. Component calls the 'handle' method on a listener, that is interested in some event.
## Simple Listener
  Simple listener allows creating listener from anonymous function (handler).