## Requirements
- DnD5e
  - read rules about saves, feats, skills, weapon attacks and spell casting (wizard)
  + add feats
- Technical
  - replace AbilityScoresFragment with AbilityScoresComposeFragment
  - update dependencies  



## ToDos
- replace AbilityScoresFragment with AbilityScoresComposeFragment
  - CharacterCreatorEspressoTest.createCharacter_onAbilityScoresFragment_createNewCharacter enable out commented code
  - CharacterCreatorEspressoTest.navigate_fromRaceAndClassToAbilityScores enable out commented code
- AbilityScoresComposeFragment
  - use full width of screen
  - use barrier to have attributes labels in one line
  - allow to edit the attributes values
- replace RaceAndClassFragment with RaceAndClassComposeFragment
- replace CharacterCreatorFragment with CharacterCreatorComposeFragment
- check codelab Migrating to Jetpack Compose
- update tests to test *ComposeFragment and *ViewModel
- clean up test dependencies
- write Expresso Test to display AbilityScoresComposeFragment
  - Migrating to Jetpack Compose - 11. Testing (https://developer.android.com/codelabs/jetpack-compose-migration?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-migration#10)
  - Using State in Jetpack Compose- 10. Test State in ViewModel (https://developer.android.com/codelabs/jetpack-compose-state?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fcompose%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fjetpack-compose-state#9)
- fix error by setting listener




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


# Ideas
- implement what I need to plays with my kids
  - combat values (INI, HP) and weapon attacks on one PageFragment (Combat/Battle)
  - Easy way to add and sub hit points
- allow to order PageFragments
- allow to hide PageFragments
- firebase analyics
  - What games is selected?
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
- install newest version on Kindle

