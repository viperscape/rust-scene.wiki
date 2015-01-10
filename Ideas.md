
Opinions on component entity systems designed in rust, with a focus on concurrency. I have given some thought to how to design this in rust, and come to hang on a few ideas. 

### to mutex or not ###

One possible design is to provide an arc of a pre-allocated array. Inside is the Entity struct containing two mutexes (well, most likely RwLock), one for unique id (a 64 or 32 bit integer that changes if the entity itself changes) and the other is a vector of Components (probably as an enum).

```rust
struct Ent {
    comps: RwLock<Vec<Comp>>,
    uid: RwLock<u32>,
}

struct Ents {
    ents: Arc<[Ent;MAX_ENT]>,
    empty: Vec<u32>,
}
``` 

The unique id can either be a rolling increment of entities, eventually wrapping around to 1 again, or a random number generated. As an entity is 'added' a marked open index in the array (found on a Manager for the entities) is then altered to reflect the new uid and components for that entity, and the index is removed from the 'open indices' section of the Manager. This behavior will likely stick for either mutex or messaging designs implemented.

When a System is created, the arc of entities is cloned and passed in during construction. The System will spin off as its own thread. When a System needs access to the Entity, it uses the Eid (Entity Id) consisting of the index and unique id, and reads/writes using the mutex lock. This assumes the lock does not have to be made for the array itself.

```rust 
    let mut e = Ent { comps: RwLock::new(vec!()),
                      uid: RwLock::new(1), };

    let mut es = [e];

    let aes =  Arc::new(es);
    let aes2 = aes.clone();
    
    let (chs,chr) = channel(); //channel to easily halt main thread

    Thread::spawn(move || {
        let mut inner = aes2[0].uid.write().unwrap();
         *inner = 2u32;
        let mut inner = &mut aes2[0].comps.write().unwrap(); //&mut required here
         inner.push(Comp::Collision);

        chs.send(1u8); //release main thread
        
    });
    

    chr.recv(); //wait on spawned thread
    assert_eq!(*aes[0].uid.read().unwrap(), 2);
    assert_eq!(aes[0].comps.read().unwrap()[0], Comp::Collision); 
```

When a new Entity is created/assigned the Systems that subscribe to those same Components will receive the Eid, this prevents having to traverse and check the main Entity array each frame cycle. Instead the System knows what Entities it's interested in and uses Eid information to fetch the specific entities. In a mutex design, it'd be best to abstract away the lower level locks, something such as Alter and View.