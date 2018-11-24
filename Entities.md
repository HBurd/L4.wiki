The concept of an entity is central to this game engine, but it does not refer to one specific structure. An entity is an object in the game world, but this is an abstract notion; an arbitrary object can have many different behaviours, and have many different pieces of data associated with it. So with this in mind, an "Entity" is merely a collection of components.These components are stored in a struct-of-array format, in `EntityList` structures:

    struct EntityList
    {
        size_t size;

        uint32_t supported_components;   // bitfield indicating which components this list contains

        std::vector<Physics> physics_list;
        std::vector<MeshId> mesh_list;
        std::vector<PlayerControl> player_control_list;
        // ...
    };

Notice that there is nothing special about each component. Components are just pieces of data associated with an entity. In fact, a component can be a purely logical thing with no data associated with it, in which case implementing the component only means that the corresponding bit is set in the bitfield.

Each entity list can only store one type of entity, which means that every entity in the list implements exactly the same components. This way, the lists within each `EntityList` will either be empty, or be the size of the number of entities in the list. This means that to index an entity (i.e. a collection of components), one needs only to know the list and the index into the list.

There are some complications with storing the index into the list. Entities may be deleted or moved within the list, the index of any entity has the potential to become out of date. This is solved by storing `EntityHandles` instead of entity indices, and having an extra layer of indirection for looking up an entity. Each `EntityHandle` looks like this:

    struct EntityHandle
    {
        uint32_t version;
        size_t idx;
    };

The `idx` member stores the index of the index into an array of `EntityTableEntry`:

    struct EntityHandle
    {
        uint32_t version;
        size_t list_idx;
        size_t entity_idx;
    };

Looking up the corresponding entry in this table will give the location of the list and entity. Now, when an entity is moved or deleted, this table entry can be updated so that any new references to the entity will be able to find it, or know it was deleted. When looking up an entity with an `EntityHandle`, the `version` field must be checked to match that of the handle. If it does not match, the referenced entity has been deleted and the handle is no longer valid.