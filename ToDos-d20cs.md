## Requirements
- DnD5e
  - read rules about saves, feats, skills, weapon attacks and spell casting (wizard)
  - add feats
    + add content
    - add feats to characters
    - update RuleService
- Technical
  - replace AbilityScoresFragment with AbilityScoresComposeFragment
  - update dependencies  



## ToDos
- implement DnD5eRuleService.getNumberOfFeats()
- write Expresso Test to display AbilityScoresComposeFragment
- fix error by setting listener



# Know-How
- AideDD (https://www.aidedd.org/en/)
  - very nice character builder (https://www.aidedd.org/dnd-builder)
  - feats (https://www.aidedd.org/dnd-filters/feats.php)
- feats https://jsigvard.com/dnd/Feats.html
- http://dnd5e.wikidot.com/


# Ideas
- create of list of missing class abilities für different archetypes
  - Which subtypes are supported by fifth edition
- add Bruenor to dnd5e_character.sql
- feat = optional rule: earn a feed instead of an attribute bonus
  - requires rules and content change
- saves
  - save = attribute bonus + proficiency bonus depending on class
  - requires rules and database change
- skills = attribute bonus + proficiency bonus depending on class
  - requires rules, content and database change
- archetype/subtype
  - table: ARCHETYPE: Id, class_id, ability_id
  - based on archetype enable and disable charakter_ability

