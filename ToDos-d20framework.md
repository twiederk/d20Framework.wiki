# Requirements
- DnD5e
- fix maven build
- reduced findings for spelling by 200



# ToDos
- fix tests
  - DnDv35RuleServiceSpelllistTest
  - DnDv35RuleServiceWeaponAttackTest
- remove @JvmField
- remove !!
- fix all IntelliJ warnings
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
- try to remove src-path settings in pom.xml
- refactorExportImportServiceTest.testImportEquipment
- fix
  [WARNING] E:\projects\DnDFramework\Technik\workspace\d20Framework\src\test\java\com\d20charactersheet\framework\boc\service\ExportImportServiceTest.kt: (325, 9) Visibility modifiers are redundant in getter
  [WARNING] E:\projects\DnDFramework\Technik\workspace\d20Framework\src\test\java\com\d20charactersheet\framework\boc\service\RaceServiceTest.kt: (74, 9) Visibility modifiers are redundant in getter

- Serio should use id:2, because id:1 is required by Belvador
- books of DnD5e should be only part of framework and not copied to d20cs
  => use hierachical structure for DnD5e books
  => load books from framework (classpath) in d20cs
- missing data
  - subrace, also missing on paper sheet
  - background
  - racial bonus for attributes
  - skills (ordered by attribute)
  - fighting style
  - proficiency
  - hit dice
  - save per attribute
- ignore missing DnD5e rules



# Kow-How
- [SRD-OGL_V5.1](files/DnD5e/books/SRD-OGL_V5.1.pdf)
- [Excel](files/DnD5e/DnD5e.xlsx)
- https://5thsrd.org/
- http://5e.d20srd.org/
- https://www.5esrd.com/
- https://dnd.wizards.com/articles/features/systems-reference-document-srd



# Ideas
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
    - saves are based on abilities
  - d20cs
    - switch game system
    - display message in empty tabs (coming soon)
    - LayoutService for different GameSystems like RuleService

