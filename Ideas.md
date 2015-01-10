
Opinions on component entity systems designed in rust, with a focus on concurrency. I have given some thought to how to design this in rust, and come to hang on a few ideas. 

### to mutex or not ###

One possible design is to provide an arc of a pre-allocated array. Inside is the Entity struct containing two mutexes, one for unique id (a 64 or 32 bit integer that changes if the entity itself changes) and the other is a vector of Components (probably as an enum).