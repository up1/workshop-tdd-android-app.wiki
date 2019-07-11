# Instructions

## Working with Network (Problem)

File /app/build.gradle
```
dependencies {
   implementation 'com.squareup.okhttp3:okhttp:4.0.0'

   androidTestImplementation('com.jakewharton.espresso:okhttp3-idling-resource:1.0.0') {
        exclude group: 'com.android.support'
    }
}
```

Create file OkHttp
```
interface OkHttp {

    companion object {
        val instance: OkHttpClient by lazy {
            OkHttpClient.Builder()
                .readTimeout(5, TimeUnit.SECONDS)
                .connectTimeout(5, TimeUnit.SECONDS)
                .build()
        }
    }
}
```

Add to FoodAPI
```
val retrofit = Retrofit.Builder()
                .baseUrl("https://food2fork.com/api/")
                .addConverterFactory(GsonConverterFactory.create(gson))
                .client(OkHttp.instance)
                .build()
```

**Add in test section**

OkHttpIdlingResourceRule.kt
```
class OkHttpIdlingResourceRule : TestRule {
    override fun apply(base: Statement, description: Description): Statement {
        return object : Statement() {
            @Throws(Throwable::class)
            override fun evaluate() {
                val idlingResource = OkHttp3IdlingResource.create(
                    "okhttp", OkHttp.instance
                )
                IdlingRegistry.getInstance().register(idlingResource)

                base.evaluate()

                IdlingRegistry.getInstance().unregister(idlingResource)
            }
        }
    }
}
```

Create test case
```
class SearchDataSuccessTest {
    @get:Rule
    var okHttpIdlingResourceRule = OkHttpIdlingResourceRule()
```