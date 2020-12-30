# Click-Through-Test
- Manual, Version and Open Gaming Licence
  - Check version number
  - Open menu and select Manual
  - Open Open Gaming Licence

- Set background
  - Open preferences menu
  - Choose background color: yellow
  - Check background of character
  - Open preferences menu
  - Choose background image
  - Check background of character

- Pathfinder
  - Switch game system to Pathfinder
  - Open character
  - Switch game system to DnD v.3.5

- XP Tables
  - Switch to Pathfinder
  - Change XP Table
  - Check color of XP
  - Switch to DnD v.3.5
  
- Create Character
  - Create Character using favorite action button
  - Enter name: Test Name
  - Enter player: Test Player
  - Choose class: Barbarian
  - Create Character

- Backup & Restore
  - Open Backup & Restore
  - Backup DnD v.3.5 to file
  - Restore database from last version
  - Uninstall d20cs: adb uninstall com.android.ash.charactersheet
  - Install d20cs: adb install E:\projects\DnDFramework\Projektmanagement\Deployment\Version_3.1.5\CharacterSheetAndroidClient.apk
  - Restore database from file
  - Check created character
  
- Export/Imprt
  - Open Export
  - Export character
  - Export equipment
  - Delete exported character
  - Open Import
  - Import character
  - Check imported character


Character Sheet
===============

- Open Testcharacter

- Appearance
  - Add Bard Level: 1
  - Set XP to 1000
   
- Attribute
  - STR 10, DEX 11, CON 12, INT 13, WIS 14, CHA 15
  - Check Attribute Roll
   
- Combat
  - HP 1, max. HP 2, AC 3, Ini 4, CMB 5, CMD 6
  - Check Combat Roll

- Save
  - Fortitude 1, Reflex 2, Will 3
  - Check Save Roll
   
- Money
  - Platinum 1, Gold 2, Silver 3, Copper 4
   
- Add image

- Add thumbnail

- Attacks
  - Open Character (Barbarian (1), Human)
  - Open Attacks
  
  - Create Attack: Name: Quarterstaff, Wield: Two-Handed, Description: Desc
    => AB +1, Damage: 1D6, Critical: 20/x2, Description: Desc
  - Roll Attack
  - Roll Damage
  - Roll Critical
  - Edit Attack: Misc Attack Mod: +1, Misc Damage Mod: +2, Description: Description
    => AB +2, Damage: 1D6+2, Critical: 20/x2, Description: Description
  - Delete Attack
      
  - Create Attack: Name: Crossbow, light, Wield: One-Handed, Ammunition: 10, Description: Desc
    => AB +1, Damage: 1D8, Critical: 19/x2, Range: 80, Description: Desc
  - Roll Attack => decrease Ammunition
  - Click Ammunition => increase Ammunition
  
  - Edit Attack: Name: Crossbow, Wield: Two-Handed, Ammunition: 20, Description: Description
    => AB +1, Damage: 1D8, Critical 19/x2, Description: Description
    
  - Set Barbarian Level to 11
    => AB +11 / +6 / +1, Damage: 1D8, Critical 19/x2, Description: Description

- Skills
  - Appraise: Rank 1, Misc Modifier 1
  - Balance: Rank 2, Misc Modifier 2
  - Bluff: Rank 0, Misc Modifier -1
  - Climb: Rank 0, Misc Modifier -2
  - Check skills in All tab
  - Add Appraise und Balance to favorites
  - Check skill roll
  - Show description

- Skills Pathfinder calculation
  - Switch to Pathfinder
  - Create new character (Fighter, 1.Level, All attribute values are 10)
  - Open skills and edit them
  - Add 1 rank to Acrobatics
  - Add 1 rank to Climb
  - Add Acrobatics and Climb to favorite skills
  - Check Acrobatics skill value (+1)
  - Check Climb skill value (+4)
  - Switch to DnD v.3.5

- Race Abilities
  - Check Race Abilities
  - Show description

- Class Abilities
  - Create character (Barbarian (1), Human)
  - Check class abilities: Fast Movement - Barbarian, Illiteracy, Rage
  - Show description of abilities
  
  - Add new class Fighter
  - Check class abilities: Bonus Feats - Fighter, Fast Movement - Barbarian, Illiteracy, Rage
  
  - Remove class Fighter
  - Check class abilities: Fast Movement - Barbarian, Illiteracy, Rage
  
  - Increase level of class barbarian
  - Check class abilities: Fast Movement - Barbarian, Illiteracy, Rage, Uncanny Dodge
  
  - Decrease level of class barbarian
  - Check class abilities: Fast Movement - Barbarian, Illiteracy, Rage
  
  - Uncheck Illiteracy
  - Check class abilities: Fast Movement - Barbarian, Rage
  - Check "Show all abilities", check Illiteracy and uncheck "Show all abilities"
  - Check class abilities: Fast Movement - Barbarian, Illiteracy, Rage
  
  - Open character class administration
  - Open class Barbarian
  - Add ability A Thousand Faces
  - Check abilities of character: A Thousand Faces, Fast Movement - Barbarian, Illiteracy, Rage
  
  - Remove ability A Thousand Faces from class Barbarian
  - Check abilities of character: Fast Movement - Barbarian, Illiteracy, Rage

- Feats
 - Add Acrobatic, Brew Potion and Empower Spell to character
 - Show description

- Equip
  - Add weapon
  - Show description
  - Change count of weapon
  - Remove weapon
  - Add magic weapon and magic armor
  - Filter magic items

- Notes
  - Create first note
  - Create second note
  - Filter notes
  - Edit first note
  - Delete second note
  
- Spell preparation
  - Create new character: Name: Test Spell, Player: Test Player, Race: Human, Sex: Male, Align: Lawful Good, Class: Wizard
  - Check Tab Known Spells: All spells of spell list Wizard are shown
  - Select spells
    - 0-Level: Acid Splash, Arcane Mark
    - 1-Level: Alarm, Animate Rope
  - Close character
  - Reopen character
  - Check Tab Known Spells: Display spells Acid Splash, Arcane Mark, Alarm, Animate Rope
  
  - Check Spell Slots: 
    - 0-Level: 3x Spells - Wizard, 9x-Specialization
    - 1-Level: 1x Spells - Wizard, 9x-Specialization
  - Touch Spell-Slot: 0-Level, Conjuration - School
    - Spell Selection contains: EMPTY-SPELL, Acid Splash
  - Select Spell Acid Splash
  - Touch Spell-Slot: 1-Level, Spells - Wizard
    - Spell Selection contains: EMPTY-SPELL, Alarm, Animate Rope
    - Select spell Alarm
  
  - Set stats: STR: 10, DEX: 10, CON: 10, INT: 16, WIS: 10, CHA: 10
  - Check Spell Slots: 
    - 0-Level: 3x Spells - Wizard, 9x-Specialization
    - 1-Level: 2x Spells - Wizard, 9x-Specialization

  - Remove Abilties: Abjuration, Conjuration, Divination, Enchantment, Evocation, Illusion, Necromancy, Transmutation, Universal - School
  - Check Spell Slots: 
    - 0-Level: 3x Spells - Wizard
    - 1-Level: 2x Spells - Wizard
  - Add Ability: Conjuration - School
  - Check Spell Slots: 
    - 0-Level: 3x Spells - Wizard, 1x Conjuration - School
    - 1-Level: 2x Spells - Wizard, 1x Conjuration - School

  - Increase level (Wizard (3))
  - Check Spell Slots: 
    - 0-Level: 4x Spells - Wizard, 1x Conjuration - School
    - 1-Level: 3x Spells - Wizard, 1x Conjuration - School
    - 2-Level: 2x Spells - Wizard, 1x Conjuration - School

  - Add Known Spell Acid Arrow
  - Select Spell-Slot: 2-Level, Spells - Wizard
    - Spell Selection contains: EMPTY-SPELL, Acid Arrow
    - Select spell Acid Arrow
    
  - Decrease level (Wizard (1))
  - Check Spell Slots: 
    - 0-Level: 3x Spells - Wizard, 1x Conjuration - School
    - 1-Level: 2x Spells - Wizard, 1x Conjuration - School

  - Add class Sorcerer (1)
  - Check Tab Known Spells: Spell lists Wizard and Sorcerer are shown
  - Set stats: STR: 10, DEX: 10, CON: 10, INT: 16, WIS: 10, CHA: 14
  
  - Check Sorcerer Known Spells: 0-Level: [0 / 4], 1-Level: [0 / 2]
  - Select Sorcerer Spells: Dancing Lights, Daze, Burning Hands, Cause Fear
  
  - Check Spell Slots tabs for Wizard and Sorcerer are shown
  - Check Spell Slots Sorcerer
    - 0-Level: 5x Spells - Sorcerer
    - 1-Level: 4x Spells - Sorcerer
  - Select Spell Slot: 0-Level, Spells - Sorcerer
    - Spell Selection contains: EMPTY-SPELL, Dancing Lights, Daze
    - Select spell Dancing Lights
  - Select Spell Slot: 1-Level, Spells - Sorcerer
    - Spell Selection contains: EMPTY-SPELL, Burning Hands, Cause Fear
    - Select spell Burning Hands
    
  - Remove class Sorcerer
    - Check Known Spells: Spell list Wizard is shown
    - Check Spell Slots tab Wizard is shown

  - Add feat Extend Spell
  - Select Spell Slot: 0-Level, Spells - Wizard
  - Select spell Acid Splash
  - Check Extend Spell (1)
    - Message is shown
  - Select Spell Slot: 1-Level, Spells - Wizard
  - Select spell Alarm
  - Check Extend Spell (1)
  - Select Acid Splash
  - Extend Spell is shown in Spell Slot

  - Open Character Class Administration
    - Add Ability "Spells - Bard" to class Wizard
    - Open character Testspell Wizard(1)
    - Check Known Spells tabs for Wizard and Bard are shown
    - Bard: 0-Level: [0 / 4]
    - Select Spells:
      - 0. Level: Dancing Lights, Daze
      
    - Check Spell Slots ONLY Wizard tab is shown
      - 0-Level: 3x Spells - Wizard, 1x Conjuration - School, 2x Spells - Bard
      - 1-Level: 2x Spells - Wizard, 1x Conjuration - School
      - Touch Spell Slot: 0-Level, Spells - Bard
      - Spell Selection contains: Dancing Lights, Daze
      - Select Spell: Dancing Lights
      
  - Open Character Class Administration
    - Remove Ability "Spells - Bard" from class Wizard
    - Open character Testspell Wizard(1)
    - Check Known Spells tab: Wizard is shown
    - Check Spell Slots tab: Wizard is shown
      - 0-Level: 3x Spells - Wizard, 1x Conjuration - School
      - 1-Level: 2x Spells - Wizard, 1x Conjuration - School

- Backgroud behavior
  - Send d20cs to background (Home Button)
  - Start other app
  - Send other app to background
  - Start d20cs again, last active activity is shown
  
- destory CharacterSheetActivity
  - open app
  - open character
  - press home button
  - adb shell am kill com.android.ash.charactersheet
  - recall app from background
  => character is shown in CharacterSheetActivity on proper fragment
  - press back button
  => CharacterListActivity is shown



Administration
==============
- Create Race
  - Name: Test, Size: Medium, Speed: 30, Class: Any, Abilities: A Thousand Faces
  - Check Race in Race Administration
  - Assign Race to Character
  - Check Race Abilities

- Edit Race
  - Name: Test Race, Size: Large (tall), Speed: 50, Class: Barbarian, Abilities: A Thousand Faces, Extra Feat
  - Check race in Race Administration
  - Check race in Character
  - Check Race Abilities

- Create Class
  - Name: Test, Alignment: none good, HD: 12, BAB: poor, Saves: Fortify, Will; Abilities: A Thousand Faces (1), Skill points/Level: 6, Skills: Appraise, Bluff
  - Check class in class administration
  - Assign class to character
  - Check class abilities

- Edit Class
  - Name: Test Class, Alignment: only good, HD: 4, BAB: good, Saves: Reflex; Abilities: A Thousand Faces (1), Ability Boost (1), Skill points/Level: 2,  Skill:
  - Check class in class administration
  - Check class abilities of character

- Create Ability
  - Create Description Ability 
    - Name: Test Desc, Type: Extraordinary Ability, Description: Desc
  - Create Extra feats ability
    - Name: Test Feat, Type: Extraordinary Ability, Extra Feat Points: 2, Description: Desc
  - Create Extra skill points ability
    - Name: Test Skill, Type: Extraordinary Ability, Extra Skill Points: 2, Description: Desc
  - Check abilities in list of Ability Administration
  - Assign abilities to Race Test Race
  - Check abilities in Character

- Edit Ability
  - Edit TestDesc Ability 
    - Name: TestDescTest, Type: Natural Ability, Description: Description
  - Edit TestFeat ability
    - Name: TestFeatTest, Type: Natural Ability, Extra Feat Points: 5, Description: Description
  - Edit TestSkill ability
    - Name: TestSkillTest, Type: Natural Ability, Extra Skill Points: 5, Description: Description
  - Check abilities in list of Ability Administration
  - Check abilities in Character

- Create Skill & Feat
  - Create skill: Name: test, Ability: Dexterity, Untrained: true, Description: Desc
  - Check skill list
  - Create feat: Name: test, Type: Item Creation, Benefit: test, Prequisit: test, Additional spell levels: 0,  Fighter Bonus Feat: true, Do not stack: false, Do stack: true
  - Check feat list
  - Check character

- Edit Skill & Feat
  - Edit Skill Test: Name: test Skill, Ability: Wisdom, Untrained: false, Description: Description
  - Check skill list
  - Edit Feat Test: Name: test Feat, Type: Metamagic, Benefit: testBenefit, Prequisit: testPrequisit, Additional spell levels: 2, Fighter Bonus Feat: false, Do not stack: true, Do stack: false
  - Check feat list
  - Check character
  - Check spell slots
  - Add metamagic feat to spell slot

- Delete Skill & Feat
  - Delete Skill Test Skill
  - Check skill list
  - Delete Feat Test Feat
  - Check feat list
  - Check character

- Create Items
  - Create Weapon: Name: Test, Type: Simple, Cost: 5, Weight: 10, Quality: Normal, Enh. Bonus: 0, Damage: 1D8, Critical: 20/x2, Combat: Melee, Encumbrance: Light Handed, Category: Normal, Family: Unarmed Strike; Range: 0, Description: Desc
  - Check weapon list
  - Create armor: Name: Test, Type: Light Armor, Cost: 5, Weight: 10, Quality: Normal, Bonus: 1, Penalty: -1, Description: Desc
  - Check armor list
  - Create good: Name: Test, Type: Adventuring Gear, Cost: 5, Weight: 10, Quality: Normal, Description: Desc
  - Check good list
  - Assign weapon, armor and good to character

- Edit Items
  - Edit Weapon: Name: Test Weapon, Type: Martial, Cost: 10, Weight: 15, Quality: Magical, Enh. Bonus: 2, Damage: 1D4, Critical: 19/x3, Combat: Ranged, Encumbrance: Two-Handed, Category: Double, Family: Sword, short; Range: 10, Description: Description
  - Check weapon list
  - Filter by magic items
  - Edit Armor: Name: Test Armor, Type: Heavy, Cost: 10, Weight: 15, Quality: Magical, Bonus: 2, Penalty: -2, Description: Description
  - Check armor list
  - Filter by magic items
  - Edit good: Name: Test Good, Type: Special Item, Cost: 10, Weight: 15, Quality: Masterwork, Description: Description
  - Check good list
  - Filter by magic items
  - Check weapon, armor and good of character
  
- Create Spell & Spelllist & SpelllistAbility
  - Create Spell: Name: Test, School: Abjuration, Subschool: None, Descriptor: Acid, Component: Verbal, Casting Time: 1 standart action, Range: Close, Spell Resist: None, Effect: Test, Duration: Test, Saving Throw: Test, Material Comp.: Test, Focus: Test, Short Desc: Test, Desc: Test
  - Check spell in administration list
  - Create spelllist: Name: Test, Short Name: Tst; Domain: false; Min. Level: 0, Max. Level 6
  - Add spells: Aid (0), Test (1), Magic Missile (2)
  - Check in spell list administration
  - Create Spelllist Ability: Name: TestSpelllist, Type: Spell-Like Ability, Spelllist: Test, Attribute: Intelligence, Casting Type: Prepared, Spell Source: Arcane, School: Any School, Known Spells: Unlimited, Spells Per Day: Wizard, Description: Desc
  - Check in Ability administration
  - Assign ability (TestSpellist) to class Test Class
  - Check Character
    - Known Spells: Displays spell lists: Wizard and Test
      - Test: 0-Level: [ 0 / All ], 1-Level [ 0 / All ], 2-Level: [ 0 / None ]
      - Check description of spell: Test
    - Check spell details
    - Spell Slots:
      - 0-Level: 3x TestSpellist
      - 1-Level: 2x TestSpellist

- Edit Spell & Spelllist & SpelllistAbility
  - Edit Spell: Name: Test Spell, School: Conjuration, Subschool: Calling, Descriptor: Air, Component: Somatic, Casting Time: 1 free action, Range: Personal, Spell Resist: No, Effect: Testeffect, Duration: Testdurtion, Saving Throw: Testsave, Material Comp.: Testmaterial, Focus: Testfocus, Short Desc: Testshort, Desc: Testdesc
  - Check spell in administration list
  - Edit spelllist: Name: Testname, Short Name: Tsttst; Domain: false; Min. Level: 0, Max. Level 6
  - Add spells: Aid (0), Test (1), Magic Missile (2), Fireball (3)
  - Check in spell list administration
  - Edit Spelllist Ability: Name: TestSpelllistTest, Type: Spell-Like Ability, Spelllist: Testname, Attribute: Intelligence, Casting Type: Prepared, Spell Source: Arcane, School: Any School, Known Spells: Unlimited, Spells Per Day: Wizard, Description: Description
  - Check in Ability administration
  - Check Character
    - Known Spells: Displays spell lists: Wizard and Test
      - Test: 0-Level: [ 0 / All], 1-Level [ 0 / All], 2-Level: [ 0 / None ]
      - Check description of spell: Testname
    - Check spell details
    - Spell Slots:
      - 0-Level: 3x TestSpellist
      - 1-Level: 2x TestSpellist

- Remove Spell & Spelllist & SpelllistAbility
  - Remove Spell Testname from Spelllist Testname
  - Check character
  - Remove ability: TestSpelllist from class Testname
  - Check character
