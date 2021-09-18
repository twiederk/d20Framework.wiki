# Requirements
## Business
* [DONE] support weapon attack for DnD5e



## Technical
* implement DSL for setting up gameSystem and character



# ToDos
* implement DSL for setting up gameSystem and character
  * val gameSystem: GameSystem = mock()
  * val character = Character().apply
    * val character = Character().apply {
            classLevels = listOf(
                ClassLevel(CharacterClass(), 4), //
                ClassLevel(CharacterClass(), 4), //
                ClassLevel(CharacterClass(), 1)
            )
        }
    * val character = Character().apply { equipment.goods = goods }
    * val character = Character().apply { id = 1 }
    * val character = Character().apply {
            race = Race().apply { name = "myRace" }
            classLevels = listOf(ClassLevel(CharacterClass().apply { name = "myClass"; classAbilities = listOf() }))
        }
    *  val character = Character().apply {
            race = Race().apply { name = "myRace" }
            classLevels = listOf(
                ClassLevel(CharacterClass().apply { name = "myFirstClass"; classAbilities = listOf() }, 1),
                ClassLevel(CharacterClass().apply { name = "mySecondClass"; classAbilities = listOf() }, 2)
            )
        }
* DoD
* Release




# Kow-How




# Ideas
* change image of Gnome and dwarf in DnD5e
* number of attacks: Support Extra Attack ability
