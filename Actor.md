# Actor
> @author Christian Wang
@version 1.0

## Actor
A DOM object with it's own layer of interactivity


| Method     | Method & Description  |
| ------------- |:-------------:|
|constructor()|Creates a new Actor with a div element|
|bindElement(element)|Set this object's element to a new given element and recalculate the new bounds and removes the old element|
|preload()|function that is called once the actor is added to the stage|
|update()|function that is called every rupdate tick|
|render()|function that is called every render tick|
|destroy()|function that is called once the actor is removed from the stage|
