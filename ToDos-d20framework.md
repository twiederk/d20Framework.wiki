# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
Eine Query mit EquipmentType.Pack => eine PackOption mit ItemGroups entsprechend den Equipment Pack.

Eine Query ohne Item Name => mehrere ItemOptions mit einer ItemGroup pro gefundenen Item

Eine Query mit Namen => eine ItemOption mit einer ItemGroup

Beispiel:
Box mit zwei Queries
- eine Query mit einer Waffe (Longsword)
- eine Query mit mehreren Waffen (simple Weapons)

Box mit zwei Queries
- eine Query mit einer Rüstung ( Chain Mail)
- eine Query mit mehreren items (Leather, Longbow, Arrow (20)


- StarterPackFactory.createStarterPackOptions(List<StarterPackQuery>, ItemService, allWeapons, allArmor, allGoods, allPacks) => List<StarterPackOptions)
  - implement rules to create proper StarterPackOption
  - execute queries by using itemService and fill StarterPackOptions with it
- implement starter pack box of fighter labeled Armor
  - **improve test: getStarterPack_singleItem_getOneSelectionBoxWithOneSelectionOptionWithOneItemGroup**
  - add test for StarterPackHelper.createStarterPackOption() with one armor and one weapon for one option
- email Mike an ask about adding data for starter pack for pathfinder
- define way how to store starter packs (data tables)
  - define categories of equipment in starter packs
  - starter packs contain selections of item groups of categories weapon, armor and equipment pack
  - some selections contain default values
  - some selections contain groups of specific items like all martial melee weapons or all simple weapons
- rename StarterPackBoxOption => StarterPackBox
- add javadoc to ClassDao.getStarterPackBoxes, ItemService.filterWeaponsByType, ItemService.getEquipmentPackById
- implement equipment packs
  - equipment packs contain item groups
- update mockup in Balsamique
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
- store equipment packs (https://open5e.com/sections/equipment-packs)
- delete tabs starter_pack and starter_pack_old from DnD5e.xlsx
- add starter and equipment packs to database schema (create_database.sql)
- add starter and equipment packs to all game systems (sql)
  - DnD5e
    + Barbarian
    + Bard
    + Cleric
    - Druid
    - Fighter
    - Monk
    - Paladin
    - Ranger
    - Rogue
    - Sorcerer
    - Warlock
    - Wizard
  - DnDv35
    + Fighter
  - Pathfinder
- update existing database with update scripts
  - create_database.sql
    - CREATE TABLE class_starter_pack_box ...
  - dndv35_phb_data.sql
    - INSERT INTO class_starter_pack_box VALUES ...
  - DnD5e
  - DnDv35
  - Pathfinder



# Kow-How



# Ideas
