# Entities

## Entity Classes

Entities can be many things, in the case of EasyRogue an entity is one of two things:

* An **actor**, meaning an entity that can interact with the world. This is split into two further types that inherit the actor class:

  * A **fighter**, meaning an entity that can engage in combat.

  * An **AI fighter**, meaning a non-player controlled entity that can engage in combat.


* An **item**, meaning an entity that can be interacted with to produce an effect.

The reason for the separation of fighter and AI fighter is to utilize class checking to check which action has been performed by the player (for easier statistics collection among other things).

Both the actor and item classes inherit the parent class Entity, providing some important core functionality that all entities share.

## Entity Methods, Properties, and Variables

### Entity

The class entity contains the following method:

* _set_pos_: which takes in an x and y coordinate to set as the entity's new position.

The class contains the following property:

* _pos_: which returns the object's current x and y coordinates.

The class contains the following variables:

* _name_: A string which simply gives the object a name.

* _char_: A string which gives the object a character representation when shown on screen.

* _blocks_movement_: A bool which determines whether actors can walk through the entity.

### Actors

The actor entities have a few methods that we care about:

* _damage_: Calculates damage taken to the actor and checks if actor has died.

* _die_: Prints a rudimentary death message.

* _is_dead_: Checks if actor is dead.

* _move_ 

# Entity Factories