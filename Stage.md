# Stage
> @author Christian Wang
@version 1.0

## Stage
An DOM object that houses actors and manages their runtime states


| Method     | Method & Description  |
| ------------- |:-------------:|
|constructor(element)|Creates a new Stage with a given element|
|start()|Creates a new QuadTree and sets it to the current bounds|
|stop()|Stops the actors in this stage from looping|
|addObject(actor)|Adds an actor to this stage|
|removeObject(actor)|Removes an object from this stage|
|getObjects()|Returns all the child objects in this stage|
|checkCollision(object1, object2)|Returns true if 2 objects are colliding according to SAT algorithm|
|checkCollision(object1)|Return a list of objects colliding with the given objects. Uses SAT algorithm.|
