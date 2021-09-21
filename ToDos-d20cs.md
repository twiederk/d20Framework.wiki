# Requirements
## Business



## Technical



# ToDos
* turned requirements into features of version (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Versions.docx)
* send Know-How links to OnlineKnowHowList project
* move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
* update versions (history.html)
* upload and CHECK homepage!!!
* add effort query (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs.mdb)
* update release plan (C:\Daten\projects\DnDFramework\Marketing\Releaseplan.xlsx)
* add new version statistics (C:\Daten\projects\DnDFramework\Vertrieb\Statistik.xlsx)



# Know-How
* [Migrating My App To Android 12](https://medium.com/tech-takeaways/migrating-my-app-to-android-12-7bafba3ed999)
* [Jetpack Compose navigation architecture with ViewModels](https://medium.com/@Syex/jetpack-compose-navigation-architecture-with-viewmodels-1de467f19e1c)




# Ideas
* calculate armor class with character creator
* set up funnels to track use of character creator
* use JUnit5 for tests in Android Studio
  * try `testImplementation "io.insert-koin:koin-test-junit5:$koin_version"`
* replace `@get:Rule    val koinTestRule = KoinTestRule.create { modules(appModule) }` with `@Before fun before() { startKoin { modules(appModule) } }` and `@After fun after() { stopKoin() }`
* try to launch app later in compose tests
@Rule
@JvmField
val rule = object : ActivityTestRule<TestActivity>(TestActivity::class.java, true, false) {
    override fun afterActivityLaunched() {
        super.afterActivityLaunched()
        activity.backgroundExecutor = backgroundExecutor
    }
}

