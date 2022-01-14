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
  * Known-Spells => List of prepared spells
    * Spells to prepare = caster level + attribute modifier
  * available spell slots depend on spell table of class
  * spell selection of splell slot contain all spells up to the level of the spell slot
* tables to fill
  * spell
    * column name convert ' to '' (see Melf's Acid Arrow)
    * column school convert first letter to uppercase
    * column casting_time convert to CastingTime enum
    * column range convert to Range enum
    * column to fill manually: components, range, duration, description, matcomponent
    * column components convert from string (V, S, M) to number
    * What about concentration and ritual?
    * What about empty columns: effect, saving_throw, spellresistance, focus?
  * spelllist
  * spelllist_spell
  * known_spells_table
  * known_spells_level
  * spells_per_day_table
  * spells_per_day_level
  * ability
    * update column classname with SpelllistAbility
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
  * create update script for DnD5e with content of dnd5e_phb_spell.sql in d20cs app


# Know-How



# Ideas
