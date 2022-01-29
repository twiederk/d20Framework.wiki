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
    * [IN PROGRESS] RuleService.calculateSpellSlots
      * **add SpellcastingAbility for Durid and Paladin, including ability_property table**
      * implement test for each class Druid and Paladin
    * RuleService.getSpellcasterLevel
    * RuleService.getSpellSaveDifficultyClass
    * RuleService.getSpellSelection
    * RuleService.rest


* tables to fill
  * known_spells_table
  * known_spells_level
  * spells_per_day_table
  * spells_per_day_level
  * ability
    * update column classname with SpelllistAbility
    * bard
    * [DONE] cleric
    * druid
    * ranger
    * paladin
    * sorcerer
    * warlock
    * [DONE] wizard
  * ability_property
    * spell_attribute_id
    * casting_type_id
    * spell_source_id
    * spells_known_table_id
    * spells_per_day_table_id
    * attribute_bonus_spell_slots
    * school_id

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
* Add all magical items which are available for import to game systems


