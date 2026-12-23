# rattle-ecs

ABA-safe generational `EntityAllocator`, $O(1)$ swap-remove `SparseSet<T>` & multi-component ECS `join2` — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_ecs`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_ecs_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
