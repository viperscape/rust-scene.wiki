
Opinions on component entity systems designed in rust, with a focus on concurrency. I have given some thought to how to design this in rust, and come to hang on a few ideas. 

### To Mutex or not ###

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

        chs.send(true); //release main thread with some random data
        
    });
    

    chr.recv(); //wait on spawned thread
    assert_eq!(*aes[0].uid.read().unwrap(), 2);
    assert_eq!(aes[0].comps.read().unwrap()[0], Comp::Collision); 
```

When a new Entity is created/assigned the Systems that subscribe to those same Components will receive the Eid, this prevents having to traverse and check the main Entity array each frame cycle. Instead the System knows what Entities it's interested in and uses Eid information to fetch the specific entities during frame-cycle. In a mutex design, it'd be best to abstract away the lower level locks, something such as Alter and View.



### Messaging and propagation ###

Alternative to the mutex and shared references design, Components could exist solely within Systems and be synced over some span of time via channels. This has some improvements, such as not needing to coordinate access via mutex, the Thread's stack contains all the data it will be working on, and data in general is compartmentalized. When two Systems are set to include the same Component(s) then either one System should be marked as read-only for that Component, or the Components should be synced between the two said Systems. At first this design made the most sense to me but became hard to reason with, and unwieldy; I realized communication would drive the Systems and ultimately the Entities. This eventually consistent model might be fine for some programming models, but in such a tight-loop as a game frame is, this might not be a good fit.

Syncing Components between Systems is a matter of communicating either the Component data as a whole, or the delta/change of the data as perhaps a function or some way to commute the value's change. As a whole the value would simply be overwritten when the Component is synced between Systems. In a Component marked read-only in one System and marked read-write in another, this is not a problem to simply overwrite the value in the read-only Component when it comes from the other System. Some Systems may only ever want the read value of a Component, so this is where this would shine.

```rust
enum Comm {
    AddEnt(Entity),
    AddComp(Eid,Comp), //ent add comp 
    Update(Eid,Comp),
    
    RemoveComp(Eid,Comp), //ent remove comp
    RemoveEnt(Eid),
    Shutdown(String), //shutdown system, as called by the world-manager

    Tick, //render tick, triggers next cycle for system
}

impl SystemManager {
    /// updater is called by the world-manager when the System is spawned, it then listens to changes that occur in the Entity listing
    pub fn updater (mut self, vs: Vec<Sys>) { //  vs is an immutable list of all the Systems, to communicate with
        let mut chr = self.ch.recv();
        while chr.is_ok() {
            let comm = chr.unwrap();
            match comm {
                Comm::Update(eid,comp) => {
                    self.with_ent(eid, |&:mut e| e.update_comp(comp)); //for now just swap the component out
                    // todo: consider commuting component updates, impl callback for customization
                },
            }
         }
    }
}
```

Messaging as the only means of managing Components becomes complicated when you expect Components to be written to from differing Systems. Which System's value is more pertinent, what if the value is stale in comparison to the current game's frame, this represents potentially lost data. As well, it becomes special-case territory when you need to handle a case such as Collision System pushing an Entity back from another collidable. I lean away from this design lately, and even away from a hybrid of Mutex and Messaging where messaging is a means to update Components in some way. Perhaps a more appropriate method for Component updates would be commuting the value's change.

```rust
// an additional Communication enum
enum Comm {
    Commute(Eid,Comp), // where comp is a Component with only the changed amount, not the current
}

impl SystemManager {
    /// signal other sys that are interested in similar comps
    fn signal_others (&self, eid: Eid, c: &Comp, vs: &Vec<Sys>) {
        for sys in vs.iter() {
            'this_sys: for syscomp in sys.get_comps().iter() {
                if syscomp.is(c) {
                    sys.update(Comm::Commute(eid,c.clone()));
                    break 'this_sys;
                }
            }
        }
    }

// and handled by the System with something like...
    fn change_health (&mut self, change: u8, vs: &Vec<Sys>) { // where change is something like -5 (like a damage hit)
        self.with_ent(eid, |&:mut e| { 
            let new_health = {if let Comp::Health(h) = e.get_comp(Comp::Health(_)) { h + change_health }}
            e.update_comp(Comp::Health(new_health)));
        }


        self.signal_others(eid,Comp::Health(change_health),vs);
    }
}
```