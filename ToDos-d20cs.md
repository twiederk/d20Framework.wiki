# Requirements
+ analyse use of ARG
+ analyse character creator of DnDv35, Pathfinder and other apps
+ develop mockup for own [character creation](files/CharacterCreator.pdf "Mockup of Character Creator")
- implement one additional fragment using MAD Skills - Navigation
+ Know-How  
  - Navigation Getting Started - https://developer.android.com/guide/navigation/navigation-getting-started
  - Sample Donut App - https://github.com/android/architecture-components-samples/tree/main/MADSkillsNavigationSample
  - Test your fragments (https://developer.android.com/guide/fragments/test)
  - MAD Skills - Navigation (https://www.youtube.com/watch?v=fiQiMy0HzsY&list=PLWz5rJ2EKKc9VpBMZUS9geQtc5RJ2RsUd)
  - Navigating navigation by Ian Lake (https://www.youtube.com/watch?v=09qjn706ITA&t=3s)
  - Single activity: Why, when, and how by Ian Lake (https://www.youtube.com/watch?v=2k8x8V77CrU&feature=youtu.be)
  - Fragments: Past, present, and future (Android Dev Summit '19) by Ian Lake (https://youtu.be/RS1IACnZLy4)



# ToDos
- ask Mike and Simone for help (review)
- analyse character creation in d20cs
- implement **one** additional fragment using MAD Skills - Navigation
  - arrange create and next button in first_fragment.xml
  - create ability scores fragment reusing second_fragment.xml
  - fragments should have same size in all steps of the character creator
  - where to handle toolbar (activity or fragments)?
  - where to handle create-button (activity or fragments)?
  - check handling of back button in character creator
  - rename and move all code copied from NavBasicActivity to d20cs
  - use ScrollView for content of fragments?
- install Balsamiq on Laptop
- Know-How
  - see Q&A video


# Ideas
- add character generator
## 5th Edition app
  - step 1: manual or generator
    - add decision between manual and generator supported character creation
  - step 2: select race and class
    - race
    - subrace
    - class
    - background
  - step 3 ability scores
    - display abilities
    - display racial ability bonus
    - select ability score generation: custom, simple, point buy, roll
  - step 4 select skills
  - step 5 select cleric archetype
    - display bonus spells and cantrips
  - step 6 hit points
    - display hit points
    - display con and misc modifier
    - select hit point generation: max, avg, roll
  - step 7 equipment
    - hand weapon
    - armor
    - ranged weapon (simple weapon)
    - goods
  - step 8 finish creation

## DnDv35 player handbook
1. roll attribute values(4d6, drop lowest result)
2. select class and race
3. assign die roll results from step 1 to attributes, add racial bonus, display modifier, remember imporant attributes of choosen class
4. review/assing starter package containing feats, skills and equipment
5. select race and class abilities
5. add ranks to skills
6. select feat
7. add description
8. add equipment (starter package or roll gold and buy equipment)
9. calculate hit points, armor class, initative, attacks, saves
10. details: gender, alignment, age, appearance

## Pathfinder core rule book
Step 1 - Determine Ability Scores
- roll dice according to method mentioned below
  - standard
  - classic
  - heroic
  - dice pool
  - purchase

Step 2 - Pick your race
- select race
- ability modifiers
- racial traits
- languages

Step 3 - Pick your class
- select class

Step 4 - Pick Skills and Select Feats
- determine ranks
- spend ranks on skills

Step 5 - Buy Equipment

- amount of gold to buy equipment

Step 6 - Finishing details
- hit points
- armor class
- saves
- initative
- attacks
- name
- alignment
- appearance
- age
- personality traits


## Pathfinder - Beginner Box
1. choose your race
2. choose your class
3. think about the ability scores
4. roll your six ability scores
5. figure out your ability modifiers
6. choose an alignment
7. choose a character name and gender
8. write your racial traits
9. write your class features
10. either pick the suggested skills
11. either pick the suggested feats
12. either pick the suggested equipment
13. do the finishing touches
14. if you are a cleric or wizard, pick which spells you prepare

- implement character generator using MAD-Skills
  - starting with Navigation

      
    
