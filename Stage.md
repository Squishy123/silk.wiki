# Stage
> @author Christian Wang
@version 1.0

## Stage
An DOM object that houses actors and manages their runtime states


| Method     | Method & Description  |
| ------------- |:-------------:|
|constructor(element)|Creates a new Stage with a given element|
|start(renderTicks, updateTicks)|Starts render and update loops at certain ticks|
|stop()|Stops render and update loops|
|addActor(actor, bounds)|Adds an actor to this stage with a given bounds|
|removeActor(actor)|Removes an object from this stage|
|update()|Called every updateTick|
|render()|Called every renderTick|
