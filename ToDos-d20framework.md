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
* add tests for known spell tables (DnD5eSpellTest)
* add tests for spells per day tables (DnD5eSpellTest)

* convert spells of Belvador to DnD5e game system and check it with unit tests
  * Known-Spells => List of prepared spells
    * Spells to prepare = caster level + attribute modifier
  * available spell slots depend on spell table of class
  * spell selection of spell slot contain all spells up to the level of the spell slot

* tables to fill
  * known_spells_table
  * known_spells_level
  * spells_per_day_table
  * spells_per_day_level
  * ability
    * update column classname with SpelllistAbility
    * bard
    * cleric
    * druid
    * ranger
    * paladin
    * sorcerer
    * warlock
    * wizard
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
      * Wizard: id: 260, name: Spellcasting - Wizard => classname: SpelllistAbility

* How to handle cantrips? They can be cast unlimited times
* check display of spells containing tables in description

# Know-How



# Ideas
* DnD5e: support sub classes which have spell abilities
* Add all magical items which are available for import to game systems

