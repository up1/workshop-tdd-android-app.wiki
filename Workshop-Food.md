# Instructions

## 1. Working with Network (Problem)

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

## 2. Working with RecyclerView (Problem)

File /app/build.gradle
```
dependencies {
   androidTestImplementation ('com.android.support.test.espresso:espresso-contrib:3.0.2') {
        exclude group: 'com.android.support', module: 'appcompat'
        exclude group: 'com.android.support', module: 'support-v4'
        exclude module: 'recyclerview-v7'
    }
   androidTestImplementation 'com.android.support.test.espresso:espresso-web:3.0.2'
}
```

Click first item in RecyclerView
```
onView(withId(R.id.list))
            .perform(RecyclerViewActions.actionOnItemAtPosition<RecipeAdapter.ViewHolder>(0, click()))

```

Click on fav button in RecyclerView
```
onView(withId(R.id.list))
            .perform(RecyclerViewActions
                .actionOnItemAtPosition<RecipeAdapter.ViewHolder>
                    (0, MyRecyclerViewAction.clickChildViewWithId(R.id.favButton)))
```

File MyRecyclerViewAction.kt
```
object MyRecyclerViewAction {

    fun clickChildViewWithId(id: Int): ViewAction {
        return object : ViewAction {
            override fun getConstraints(): Matcher<View>? {
                return null
            }

            override fun getDescription(): String {
                return "Click on a child view with specified id."
            }

            override fun perform(uiController: UiController, view: View) {
                val v = view.findViewById<View>(id)
                v.performClick()
            }
        }
    }

}
```

## 3. Working with Mockito

Repository testing
```
class FoodRepositoryTest {
    private lateinit var spyRepository: FoodRepository
    private lateinit var sharedPreferences: SharedPreferences
    private lateinit var sharedPreferencesEditor: SharedPreferences.Editor

    @Before
    fun setup() {
        sharedPreferences = mock()
        sharedPreferencesEditor = mock()
        whenever(sharedPreferences.edit()).thenReturn(sharedPreferencesEditor)
        spyRepository = spy(FoodRepositoryReal(sharedPreferences))
    }

    @Test
    fun addFavorite_withEmptyFood_savesJson() {
        // Arrange
        doReturn(emptyList<Food>()).whenever(spyRepository).getFavoriteFoods()
        val food = Food("id", "title", "imageUrl", "sourceUrl", false)

        // Action
        spyRepository.addFavorite(food)

        // Assert
        val jsonString: String = Gson().toJson(listOf(food))
        verify(sharedPreferencesEditor).putString(any(), eq(jsonString))
        verify(sharedPreferencesEditor).apply()
    }
}
```

SearchResultTest.kt
```
import com.example.workshoptesting.api.Food
import com.example.workshoptesting.api.FoodRepository
import com.example.workshoptesting.api.RepositoryCallback
import com.nhaarman.mockito_kotlin.*
import org.junit.Assert.assertTrue
import org.junit.Before
import org.junit.Test

class SearchResultsTest {

    private lateinit var repository: FoodRepository
    private lateinit var presenter: SearchResultsPresenter
    private lateinit var view: SearchResultsPresenter.View

    @Before
    fun setup() {
        repository = mock()
        view = mock()
        presenter = SearchResultsPresenter(repository)
        presenter.attachView(view)
    }

    @Test
    fun search_callsShowLoading() {
        // Action
        presenter.search("eggs")

        // Assert
        verify(view).showLoading()
    }

    @Test
    fun search_calls_getFoods() {
        // Action
        presenter.search("eggs")

        // Assert
        verify(repository).getFoods(eq("eggs"), any())
    }

    @Test
    fun search_withRepositoryHavingRecipes_callsShowRecipes() {
        val food = Food("id", "title", "imageUrl", "sourceUrl", false)
        val foods = listOf(food)

        doAnswer {
            val callback: RepositoryCallback<List<Food>> = it.getArgument(1)
            callback.onSuccess(foods)
        }.whenever(repository).getFoods(eq("eggs"), any())

        // Action
        presenter.search("eggs")

        // Assert
        verify(view).showRecipes(eq(foods))
    }

    @Test
    fun addFavorite_shouldUpdateRecipeStatus() {
        val recipe = Food("id", "title", "imageUrl", "sourceUrl", false)

        // Action
        presenter.addFavorite(recipe)

        // Assert
        assertTrue(recipe.isFavorited)
    }
}
```