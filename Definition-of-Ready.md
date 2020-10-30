# Definition of Ready

## d20 framework
* create branch for next release
* version
  * update version with -SNAPSHOT in pom.xml
* commit
* push to GitHub

## d20 character sheet app
* create branch for next release
* version
  * update versionName with *SNAPSHOT in build.gradle(app)
  * update versionCode in build.gradle(app)
* database
  * res/raw add files:
    * dndv35_upgrade_<old version>_to_<new version>.sql
    * pathfinder_upgrade_<old version>_to_<new version>.sql
  * GameSystemType add constants
    * Pathfinder.UPDATE_SCRIPTS
    * DnDv35.UPDATE_SCRIPTS
* release notes
  * strings.xml: add new string resource to end of Release Notes list
  * ReleaseNotes.kt: add new entry to releaseNotes array
  * ReleaseNotesKoinTest.kt: increase oldVersion in act of test
* push to GitHub