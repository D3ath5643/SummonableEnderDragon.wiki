## **What is SummonableEnderDragon?**

SummonableEnderDragon is a bukkit plugin that allows the Ender Dragon to be respawned. To do so you need to throw a splash potion of regeneration on an armor stand with a wither skull in the helmet slot. This is the default way to summon the Ender Dragon. However, the potion effect can be changed in the config.yml. This plugin also generates the end portal similar to how it will generate in 1.9. So, this plugin can be used to as a way to emulate some of the 1.9 Ender Dragon mechanics is minecraft version pre-1.9.

## **Permissions**
* **SummonableEnderDragon.*** - All the permissions for this plugin in.

* **SummonableEnderDragon.summon** - Permission to summon the Ender Dragon.

## **Config**
* **summonableOutsideEnd** -bool- If true, the dragon can be spawned in all dimensions. Otherwise, the Ender Dragon can only be spawned in the End.

* **preventDragonGrief** -bool- If true, the dragon cannot change any block to air. Otherwise, the dragon can set water source block to air.

* **summonLimit** -int- the amount of dragon that can be summoned with one regeneration potion. If the value is zero, then there is not limit to how many can be summoned.

* **dropEgg** -bool- If true, a dragon egg will drop each time a ender dragon is killed. Otherwise, only the exp will drop.

* **summonPotionEffect** -PotionEffectType- the type of potion effect a splash potion must have in order to summon the Ender Dragon.