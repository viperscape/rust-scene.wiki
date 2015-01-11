Components are containers of data to be manipulated by Systems, which contain the logic necessary to do so.

A component could be defined as a set of enums

```rust
#[derive(Show, PartialEq)]
pub enum Comp {
    Collect, //flag marking the Entity as collectable
    Health(u8), //health amount
    Collision,
}
```

This is very straight forward in design however becomes cumbersome during runtime where reflection is required. It is also cumbersome where the designer must keep track of Components designed and provide a means to match them. PartialEq is not our friend here, because that checks data that is bound with the enum: Health(100) != Health(99), where we only want to determine if two Components match the same enum.

```rust
impl Comp {
    /// determine if two components match on a general level, not by the data they may contain
    pub fn is(&self, other: &Comp) -> bool {
        match (self, other) {
            (&Comp::Health(_), &Comp::Health(_)) => true, // note the use of specifically matching anonymous health components if they contain data
            _ => self == other, // use partialeq for flags (non-data binding enums)
        }
    }
}

assert_eq!(Comp::Health(5).is(&Comp::Health(0)), true);
```