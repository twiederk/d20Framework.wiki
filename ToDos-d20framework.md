# Requirements
## Business
* add skills to DnD 5e


## Technical
* [DONE} update dependencies



# ToDos
* implement business logic for skills
  * skills have no Rank, they have proficiency instead
    * idea: use rank field as flag for proficiency
  * skills (ordered by attribute)
  * RuleService
    * getMaxClassSkillRank
    * getMaxCrossClassSkillRank
    * getSkillModifier
    * getSkillPoints
    * getSpendSkillPoints
    * isClassSkill
    * isTrained
    * rollSkill
* store skills in existing tables
  * charakter_skill
    * skill_id
    * character_id
    * rank
    * misc_modifier
    * favorite
* copy dnd5e_phb_data.sql to app project
* create and copy update script for app project



# Know-How



# Ideas
