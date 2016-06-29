h1. Component
   Component is a base class for all entities in the Scene. They do not accomplish much in themselves, but they act as containers for Properties, which add all their real functionality. Some good examples are things like particle systems, meshes and textures, colliders. They are scriptable as well. You can add event listeners to them and trigger events on them. 
   Components are identified by their tags. You can add them, remove and check whether a component has one. 

h2. Children
   Components are organised in a composite. Each component is capable of having children - there is no Parent type. You can get children with a given tag and search for some property. Event broadcasting on the whole composite is possible as well. 