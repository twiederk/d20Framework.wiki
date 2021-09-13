# Requirements
## Business
* support weapon attack for DnD5e



## Technical
* implement DSL for setting up gameSystem and character



# ToDos
https://open5e.com/combat/attacking
* number of attacks
* Two-Weapon Fighting
  * When you take the Attack action and attack with a light melee weapon that you’re holding in one hand, you can use a bonus action to attack with a different light melee weapon that you’re holding in the other hand. You don’t add your ability modifier to the damage of the bonus attack, unless that modifier is negative.

If either weapon has the thrown property, you can throw the weapon, instead of making a melee attack with it.
* rolling 1 or 20
  * 1 always a fail => white die
  * 20 only value for critical => red die
* critical hit is 2x dice, but only plus 1x damage bonus


//        weaponAttack.attackBonuses = getAttackBonuses(character, weaponAttack)
//        weaponAttack.damageBonus =
//            getDamageBonus(weaponAttack, getAttributeModifier(character, Attribute.STRENGTH), character.characterFeats)
//        return weaponAttack

//        val weapon = weaponAttack.weapon
//        val baseAttackBonus = getBaseAttackBonus(character)
//        val attributeBonus = calculateAttributeModifier(character, weapon)
//        val enhancementBonus = getAttackEnhancementBonus(weapon)
//        val featBonus = getFeatAttackBonus(character, weaponAttack)
//        val attackBonusModifier = weaponAttack.attackBonusModifier

# Kow-How



# Ideas
* change image of Gnome and dwarf in DnD5e
