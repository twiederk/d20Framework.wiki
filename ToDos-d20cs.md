## Requirements
- DnD5e
  - read rules about saves, feats, skills, spell casting (wizard) and weapon attacks
  + add feats
- Technical
  - replace AbilityScoresFragment with AbilityScoresComposeFragment
  - update dependencies  



## ToDos
- rewrite all Espresso tests for CharacterCreator
  - check code of createAndroidComposeRule
    - Is is it possible to influence he launching/starting point of the activity
  - TRY:
    - Start AbilityScoresScreen with same paramater as the AbilityScoresComposeFragement does
      - Is Koin started?
      - Does it behave the exactly the same as if started within the CharacterCreatorActivity?
        - If not, is it possible to configure/mock Koin properly?
      - Test to createCharacter and check if CharacterSheetActivity is called
  - display AbilityScoresComposeFragment
  - create character from AbilityScoresComposeFragment
  - add assert for display of modifier
- add unit tests to CharacterCreatorViewModel
  - onRollDice
  - assert displayModifier in tests
- update CharacterCreator.adoc



# Know-How
- AideDD (https://www.aidedd.org/en/)
  - very nice character builder (https://www.aidedd.org/dnd-builder)
  - feats (https://www.aidedd.org/dnd-filters/feats.php)
- feats https://jsigvard.com/dnd/Feats.html
- http://dnd5e.wikidot.com/
- Architecture in Jetpack Compose — MVP, MVVM, & MVI (https://proandroiddev.com/architecture-in-jetpack-compose-mvp-mvvm-mvi-17d8170a13fd)
- Big Query Docs (https://cloud.google.com/bigquery/docs)
- Big Query Sandbox (https://cloud.google.com/bigquery/docs/sandbox)
- Big Query Quickstart (https://cloud.google.com/bigquery/docs/quickstarts/quickstart-web-ui)
- Koin & Jetpack Compose: https://insert-koin.io/docs/reference/koin-android/compose/
- Navigating with Jetpack Compose (https://medium.com/swlh/navigating-with-jetpack-compose-ddaab05054d2)
  - Source (https://github.com/franciscobarrios/NavCompose)
- Jetpack Compose: State (https://developer.android.com/jetpack/compose/state)
- Jetpack Compose: State (https://www.youtube.com/watch?v=mymWGMy9pYI)
- Testing cheatsheet (https://developer.android.com/jetpack/compose/testing-cheatsheet)



# Ideas
- use Material Design (green and blue)
- support light and dark mode
- replace RaceAndClassFragment with RaceAndClassComposeFragment
- implement what I need to plays with my kids
  - combat values (INI, HP) and weapon attacks on one PageFragment (Combat/Battle)
  - Easy way to add and sub hit points
- allow to order PageFragments
- allow to hide PageFragments
- firebase analyics
  - What game system is selected?
  - What is done before the app is removed?
- add all subclasses of Player's Handbook, but they're not part of the OGL
- add Bruenor to dnd5e_character.sql
- feat = optional rule: earn a feed instead of an attribute bonus
  - requires rules and content change
- saves
  - save = attribute bonus + proficiency bonus depending on class
  - requires rules and database change
- skills = attribute bonus + proficiency bonus depending on class
  - requires rules, content and database change
- archetype/subclass
  - table: ARCHETYPE: Id, class_id, ability_id
  - based on archetype enable and disable charakter_ability
  - subclasses in DnD5e only add abilities
  - archetypes in Pathfinder add and replace abilities
- install newest version on Kindle
- AbilityScoresScreen
  - AttributeRow should align to baseline


