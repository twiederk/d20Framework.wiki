# Requirements
- DnD5e
- fix maven build
- reduced findings for spelling by 200



# ToDos
- fix tests
  - CharacterClassServiceTest
  - DnDv35RuleServiceSpelllistTest
  - DnDv35RuleServiceWeaponAttackTest
- review all automatic conversions from Java to Kotlin
  - use JUnit5
  - use AssertJ
  - apply Triple A
  - CharacterTest.kt
  - ImportCharacterV1XmlTest.kt
  - ImportFactoryTest.kt
  - CharacterClassServiceTest.kt
  - CharacterServiceTest.kt
  - DnDv35RuleServiceAmorClassTest.kt
  - DnDv35RuleServiceFeatTest.kt
  - DnDv35RuleServiceItemTest.kt
  - DnDv35RuleServiceMoneyTest.kt
  - DnDv35RuleServiceRollTest.kt
  - DnDv35RuleServiceSavingThrowTest.kt
  - DnDv35RuleServiceSkillTest.kt
  - DnDv35RuleServiceSpelllistTest.kt
  - DnDv35RuleServiceStatsTest.kt
  - DnDv35RuleServiceTestCase.kt
  - DnDv35RuleServiceWeaponAttackTest.kt
  - ExportImportServiceTest.kt
  - PathfinderRuleServiceSkillTest.kt
  - PathfinderRuleServiceSpelllistTest.kt
  - PathfinderRuleServiceTestCase.kt
  - RaceServiceTest.kt
  - RuleServiceTestCase.kt
  - XpServiceTest.kt
- remove @JvmField
- remove !!
- fix all IntelliJ warnings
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

