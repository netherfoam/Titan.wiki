An Item-Finding API Like:
```java
brain.item()
  .name("* Pickaxe")
  .name("Gold|Iron|Steel|Rune|Bronze *")
  .wearable()
  .best(new PickaxeComparator())
  .acquirer()
  .run()

brain.item()
  .wearable()
  .maxValue(50000)
  .sort(new BonusComparator().bias(Bonus.MAGIC_ATTACK, 3).bias(Bonus.RANGE_DEFENCE, 2))
  .distinct(new DistinctSlotFilter())
  .limit(3)
  .acquirer()
  .run()
```

A path finding API like:
```java
PathConfig.builder()
  .dimensions(1, 1) // Creature dimensions
  .sight(target)
  .build()

PathConfig.builder()
  .dimensions(1, 1)
  .inside(target) // Inside the target, eg an Area
  .beside(target) // On the boundary of the target, touching it, but not inside it
  .infront(target) // On the boundary of the target, touching it, but not inside it, where the front of the target is facing. Eg for a furnace
  .sight(target, 10) // Can range or magic attack the target within 10 tiles
  .build()

PathConfig.builder()
  .depth(0) // There are no obstacles in the way
  .depth(5) // Simple path finding, don't try too hard
  .depth(25) // Heavy duty path finding, try hard
  .depth(100) // Insane path finding, try very hard
  .depth(250) // Freeze the server trying to find a path
```

A new travelling API like:
```

```