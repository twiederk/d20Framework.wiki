# Requirements
## Business
- add equipment to character creator

## Technical
+ update dependencies
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")


# ToDos
- implement equipment packs
  - equipment packs contain item groups
- store equipment packs (https://open5e.com/sections/equipment-packs)
- answer email from Mike
- define way how to store starter packs (data tables)
  - some selections contain default values
- rename StarterPackBoxOption => StarterPackBox
- remove data clumps with itemService, allWeapons, allArmor, allGoods, allPacks
- implement
  - ItemService.filterWeaponsByType
  - ItemService.filterArmorByType
  - ItemService.filterGoodByType
  - ItemService.getEquipmentPackById
- javadoc
  - ClassDao.getStarterPackBoxes
  - ItemService.filterWeaponsByType
  - ItemService.filterArmorByType
  - ItemService.filterGoodByType
  - ItemService.getEquipmentPackById
- update mockup in Balsamique
- implement creation of equipment (ItemGroups) for new character in CharacterCreatorService.createCharacter/addEquipment
- delete tabs starter_pack and starter_pack_old from DnD5e.xlsx
- add starter and equipment packs to database schema (create_database.sql)
- add starter and equipment packs to all game systems (sql)
  - DnD5e
    - Barbarian
    - Bard
    - Cleric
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
    - CREATE TABLE class_starter_pack_box_option ...
    - CREATE TABLE equipment_pack
  - dndv35_phb_data.sql
    - INSERT INTO class_starter_pack_box VALUES ...
    - INSERT INTO class_starter_pack_box_option VALUES ...
    - INSERT INTO equipment_pack VALUES ...
  - DnD5e
  - DnDv35
  - Pathfinder



# Kow-How



# Ideas
