# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
- set up funnels to track use of character creator



# ToDos
- store equipment packs (https://open5e.com/sections/equipment-packs)
- define way how to store starter packs (data tables)
  - define categories of equipment in starter packs
  - starter packs contain selections of item groups of categories weapon, armor and equipment pack
  - some selections contain default values
  - some selections contain groups of specific items like all martial melee weapons or all simple weapons
  - how to implement two items like
    - cleric:  (a) a light crossbow and 20 bolts or (b) any simple weapon
    - fighter: (a) a martial weapon and a shield or (b) two martial weapons
  - does a selection require a name?



# Know-How



# Ideas
- decide which feature to implement next

| Feature       | Character Creator    | DnD5e |
| ------------- |:--------------------:|:-----:|
| class images  | *                    |       |
| attack        |                      | *     |
| saves         |                      | *     |

- remove one deprecation warning per release
