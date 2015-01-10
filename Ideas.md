
Opinions on component entity systems designed in rust, with a focus on concurrency. I have given some thought to how to design this in rust, and come to hang on a few ideas. 

### to mutex or not ###

One possible design is to provide an arc of a pre-allocated array. Inside is the Entity struct containing two mutexes, one for unique id (a 64 or 32 bit integer that changes if the entity itself changes) and the other is a vector of Components (probably as an enum). 

The unique id can either be a rolling increment of entities, eventually wrapping around to 1 again, or a random number generated. As an entity is 'added' a marked open index in the array (found on a Manager for the entities) is then altered to reflect the new uid and components for that entity, and the index is removed from the 'open indices' section of the Manager. This behavior will likely stick for either mutex or messaging designs implemented.

When a System is created, the arc of entities is cloned and passed in during construction. The System will spin off as its own thread. When a System needs access to the Entity, it uses the Eid (Entity Id) consisting of the index and unique id, and reads/writes using the mutex lock. This assumes the lock does not have to be made for the array itself. 

When a new Entity is created/assigned the Systems that subscribe to those same Components will receive the Eid, this prevents having to traverse and check the main Entity array each frame cycle.