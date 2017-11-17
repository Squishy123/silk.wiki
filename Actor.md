# Actor
> @author Christian Wang
@version 1.0

## Actor
A DOM object with it's own layer of interactivity


| Method     | Method & Description  |
| ------------- |:-------------:|
|constructor()|Creates a new Actor with a div element|
|bindElement(element)|Set this object's element to a new given element and recalculate the new bounds and removes the old element|
|start(updateTicksPerSecond, renderTicksPerSecond)|Starts the update and or render loops of this actor. If there is no render or update function, an error is thrown|
|stop()|Stops the update and or render loops of this actor. If there is no render or update function, an error is thrown|
|addObject(actor)|Adds a child object to this actor|
|removeObject(actor)|Removes a child object from this actor|
|getObjects()|Returns all the child objects in this actor's scope|
|init()|function that is called once the actor has started|
|update()|function that is called every rupdate tick|
|render()|function that is called every render tick|
