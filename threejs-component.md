# Summary
ThreeJSView is an exploration into creating a simple, generic Meteor threejs component that is usable both in Meteor's Blaze and Meteor's React template modes.  The component is built using react and the associated react-template-helper.
# Dependencies
See the .meteor/packages file
# Usage
hello.html shows how to embed the component into a blaze template: "hello":
---  
    <div>{{> React component=ThreeJSViewContainer userId=_id}}</div>
---  
We use the react methodology of wrapping the actual component, ThreeJSView with a container, ThreeJSViewContainer which allows the ThreeJSView part to be application independent while any application specific initialization is done in ThreeJSContainer.
# Theory
The ThreeJSView component differs from a traditional Meteor react component because while it uses the react paradigm to allow it to be defined and inserted without an associated .html template, it does not utilize the virtual dom aspect of react for updating the view.
## Rationale
ThreeJS is itself a very complex view system with its own input mechanisms and high performance javascript based animation paradigm using the RAF.
## Semantic Separation
* Being a novice at both Meteor and React, I attempt to follow a basic cookbook approach to control of the view from external stimuli.  
* External stimuli are input to the component using MeteorFlux and are characterized as typed events that the ThreeJSViewActionStore accepts.  
* Any semantic interpolations of those events are done in the store to generate an ActionState and a generic backend event is emitted to the ThreeJSViewContainer which is a listener for that event.
* The listener will do call ThreeJSViewActionStore.getAll() to retrieve the state update and then do a setState().  
* From there the event bubbles via react mechanisms and the shouldComponentUpdate() method receives the state and calls a plugin.handleAction() with the new action in the state and modifies the view accordingly using threejs specific methods.  

## Application Specific Actions versus Generic ThreeJS Actions
* A plugin approach is used to allow the component to be tailored to specific application uses without having to modify the core ThreeJSView component.  
* In ThreeJSView.componentDidMount(), a call to plugin.setContext() is made, passing the scene, camera and renderer which are threejs specific items.
* In this example component the plugin is defined in ThreeJSViewPlugin.js and specified in the state.plugin attribute which can be set via ThreeJSViewActionStore.setPlugin().  
* The only caveat is that the store defines the actions and the plugin must match the actions event api.  The ThreeJSView component knows nothing and just proxies the Action events from store to plugin.  Stores and plugins are expected to be strongly coupled at the event api level.  

# Architecture
# Implementation
# Use cases
# Examples