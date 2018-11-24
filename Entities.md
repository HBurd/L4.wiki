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

Notice that there is nothing special about each component. Components are just pieces of data associated with an entity. 