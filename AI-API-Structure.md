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
  .best(new BonusComparator().bias(Bonus.MAGIC_ATTACK, 3).bias(Bonus.RANGE_DEFENCE, 2))
  .acquirer()
  .run()
```