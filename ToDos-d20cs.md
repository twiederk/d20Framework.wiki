# Requirements
## Business



## Technical



# ToDos
* send Know-How links to OnlineKnowHowList project
* move ideas to backlog (C:\Daten\projects\DnDFramework\Projektmanagement\d20cs_Backlog.docx)
* update versions (history.html)
* upload and CHECK homepage!!!




# Know-How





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

