# Requirements
## Business
* add spells to DnD5e 
  * add bard spells
  * add cleric spells
  * add druid spells
  * add paladin spells
  * add ranger spells
  * add sorcerer spells
  * add warlock spells
  * add wizard spells
  * update of rules in SpellService and RuleService



## Technical
* [DONE] update Dependencies



# ToDos
* convert spells of Belvador to DnD5e game system and check it with unit tests
  * Wizard level: 5
  * Intelligence: 18 (+4)
  * Proficiency Bonus: +3
  * spells in spell book: 23 (learned through adventuring)
  * number of prepared spells from spell book: 9 (list of prepared spells)
    * Intelligence modifier + your wizard level (minimum of one spell)
    * spells up to level 3 (see spells per day table)
  * Known cantrips: 4 
  * Spell Slots (depend on spells per day table of class)
    * 1st level: 4
    * 2nd level: 3
    * 3rd level: 2
  * spell selection of spell slot contain all spells up to the level of the spell slot

* write tests for
  * [DONE] RuleService.getMaxSpellLevel
  * [DONE] RuleService.getNumberOfKnownSpells
  * [DONE] RuleService.calculateSpellSlots
  * [DONE] RuleService.getSpellcasterLevel
  * [DONE] RuleService.getSpellSaveDifficultyClass
  * **RuleService.getSpellSelection**
    * fix tests for multi-class character
    * add tests for add level
    * add tests for remove level
  * RuleService.rest

* SQL scripts
  * copy dnd5e_phb_spell.sql to d20cs app
  * create update script for DnD5e
    * with content of dnd5e_phb_spell.sql in d20cs app
    * update ability table
      * Cleric: id: 63, name: Spellcasting - Cleric => classname: SpelllistAbility
      * Druid: id: 77, name: Spellcasting - Druid => classname: SpelllistAbility
      * Paladin: id: 141, name: Spellcasting - Paladin => classname: SpelllistAbility
      * Wizard: id: 260, name: Spellcasting - Wizard => classname: SpelllistAbility
    * update ability_property table

* How to handle cantrips? They can be cast unlimited times
* check display of spells containing tables in description

# Know-How



# Ideas
* DnD5e: support sub classes which have spell abilities
* DnD5e: support spell book containing all spells known by the spell caster
* DnD5e: support list of prepared spells. This contains only spells allowed to prepare out of the spell book
* DnD5e: fill spell slots of Kyra, Miraculix and Pala (charakter_known_spell, charakter_spell_slot, charakter_spell_slot_ability)
* Add all magical items which are available for import to game systems



