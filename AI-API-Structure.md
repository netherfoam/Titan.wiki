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
  .unique(new UniqueSlotFilter())
  .limit(3)
  .acquirer()
  .run()
```