# Requirements
## Business
* add spells to DnD5e 
  * [DONE] add bard spells
  * [DONE] add cleric spells
  * [DONE] add druid spells
  * [DONE] add paladin spells
  * add ranger spells
  * add sorcerer spells
  * add warlock spells
  * [DONE] add wizard spells
  * [DONE] update of rules in SpellService and RuleService



## Technical
* [DONE] update Dependencies



# ToDos
* add ranger spells
* add sorcerer spells
* write tests for
  * [DONE] RuleService.getMaxSpellLevel
  * [DONE] RuleService.getNumberOfKnownSpells
  * [DONE] RuleService.calculateSpellSlots
  * [DONE] RuleService.getSpellcasterLevel
  * [DONE] RuleService.getSpellSaveDifficultyClass
  * [DONE] RuleService.getSpellSelection
  * [DONE] RuleService.rest
* SQL scripts
  * copy dnd5e_phb_spell.sql to d20cs app
  * create update script for DnD5e
    * with content of dnd5e_phb_spell.sql in d20cs app
    * update ability table
      * Bard: id: 48, name: Spellcasting - Bard => classname: SpelllistAbility
      * Cleric: id: 63, name: Spellcasting - Cleric => classname: SpelllistAbility
      * Druid: id: 77, name: Spellcasting - Druid => classname: SpelllistAbility
      * Paladin: id: 141, name: Spellcasting - Paladin => classname: SpelllistAbility
      * Ranger: id: 157, name: Spellcasting - Ranger => classname: SpelllistAbility
      * Wizard: id: 260, name: Spellcasting - Wizard => classname: SpelllistAbility
    * update ability_property table
* check display of spells containing tables in description

# Know-How



# Ideas
* DnD5e: support sub classes which have spell abilities
* DnD5e: support spell book containing all spells known by the spell caster
* DnD5e: support list of prepared spells. This contains only spells allowed to prepare out of the spell book
* DnD5e: fill spell slots of Kyra, Miraculix and Pala (charakter_known_spell, charakter_spell_slot, charakter_spell_slot_ability)
* Add all magical items which are available for import to game systems



