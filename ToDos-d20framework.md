# Requirements
- DnD5e
- reduced findings for spelling by 50
- store inspections noXMLandSQL in project src/test/resources/analysis



# ToDos
- books of DnD5e should be only part of framework and not copied to d20cs
  - => use hierachical structure for DnD5e books
  - => load books from framework (classpath) in d20cs
- add race abilites
  - Dwarf
  - Elf
  - Gnome
  - Half-Elf
  - Half-Orc
  - Halfling
  - Tiefling



# Kow-How
- [SRD-OGL_V5.1](files/DnD5e/books/SRD-OGL_V5.1.pdf)
- [Excel](files/DnD5e/DnD5e.xlsx)
- https://5thsrd.org/
- http://5e.d20srd.org/
- https://www.5esrd.com/
- https://dnd.wizards.com/articles/features/systems-reference-document-srd
- https://roll20.net/compendium/dnd5e/Character%20Advancement#content



# Ideas
- review all automatic conversions from Java to Kotlin
  - use JUnit5
  - use AssertJ
  - apply Triple A
    - CharacterTest
    - ImportCharacterV1XmlTest
    - ImportFactoryTest
    - CharacterServiceTest
    - DnDv35RuleServiceAmorClassTest
    - DnDv35RuleServiceFeatTest
    - DnDv35RuleServiceItemTest
    - DnDv35RuleServiceMoneyTest
    - DnDv35RuleServiceRollTest
    - DnDv35RuleServiceSavingThrowTest
    - DnDv35RuleServiceSkillTest
    - DnDv35RuleServiceSpelllistTest
    - DnDv35RuleServiceStatsTest
    - DnDv35RuleServiceTestCase
    - DnDv35RuleServiceWeaponAttackTest
    - ExportImportServiceTest
    - PathfinderRuleServiceSkillTest
    - PathfinderRuleServiceSpelllistTest
    - PathfinderRuleServiceTestCase
    - RaceServiceTest
    - RuleServiceTestCase
    - XpServiceTest
- avoid inheritance in TestCase use composition instead

- DnD5e
  - add content of player handbook
  - release step by step (check release notes of old versions)
  - check functionality of 5th edition character cpp
  - What about archetypes?
  - What about background
  - What about initial equipment?
  - implement DnD5eRuleService
  - Rules
    - skills have no Rank, they have proficiency instead
    - advantage/disadvantage roll two dice and choose one
    - saves are based on abilities and class. This requires additional column in class table
  - d20cs
    - switch game system
    - display message in empty tabs (coming soon)
    - LayoutService for different GameSystems like RuleService
  - apply Interface Segregation Principle in RuleService
    - Which methods are required by DnD5eRuleServiceImpl from AbstractRuleService, RuleService
    - narrow RuleService step by step
    - move calculateProficiencyBonus from RuleService to DnD5eRuleServie
  - missing data
    - subrace, also missing on paper sheet
    - background
    - racial bonus for attributes
    - skills (ordered by attribute)
    - fighting style
    - hit dice
    - save per attribute

