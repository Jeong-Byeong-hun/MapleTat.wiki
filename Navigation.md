# Navigation


```
@Composable
fun Navigation() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = Screen.MainScreen.route) {
        composable(route = Screen.MainScreen.route) {
            MainView(navController = navController)
        }

        composable(
            route = Screen.SearchScreen.route,
            arguments = listOf(navArgument(name = "searchId") {
                type = NavType.StringType
            })
        ) {
            ParallaxEffect(
                navigateBack = {
                    navController.popBackStack()
                },
                id = it.arguments?.getString("searchId", ""),
            )
        }

        composable(route = Screen.LikeScreen.route) {
            LikeCharacterView(navController = navController, navigateBack = {
                navController.popBackStack()
            })
        }

        composable(route = Screen.RecentSearchScreen.route) {
            RecentSearchView(
                navController = navController,
                navigateBack = { navController.popBackStack() }
            )
        }
    }
}
```


Compose는 XML과 달리 따로 페이지가 있지 않아서 화면을 등록하는 방법이 기존의 Navigation과 약간 상이합니다.

```
sealed class Screen(val route: String) {
    object MainScreen : Screen("main_screen")
    object SearchScreen : Screen("search_screen/{searchId}") {
        fun searchCharacter(searchId: String) = "search_screen/$searchId"
    }

    object StatScreen : Screen("stat_screen")

    object LikeScreen : Screen("like_screen")

    object RecentSearchScreen : Screen("recentSearch_screen")

}
```


각 화면들을 sealed class에 정의를 해준 뒤 첫 이미지처럼 가져다 쓰면 됩니다. 


몇 가지 이동하는 방식의 예입니다.


```
MainTextView(text = "최근 검색 기록", onTextClick = {navController.navigate(Screen.RecentSearchScreen.route)})
```


TextView를 클릭하면 navController가 RecentSearchScreen으로 화면을 이동하게 됩니다.


Parameter를 가지고 이동하는 방식도 있습니다.


```
 MainTextField(
                value = id.text.toString(),
                onValueChange = { s -> id = TextFieldValue(s) },
                ...(중략)
                keyboardActionsClick = {
                    if (id.text.isEmpty() && snackbarHostState.currentSnackbarData == null) {
                        coroutineScope.launch() {
                            snackbarHostState.showSnackbar(
                                message = "아이디를 입력해주세요.",
                                actionLabel = "닫기",
                                duration = SnackbarDuration.Short
                            ).let {

                            }
                        }
                    } else if (id.text.isNotEmpty()) {
                        navController.navigate(Screen.SearchScreen.searchCharacter(id.text.toString()))
                    }
                }
            )
```



TextField에서 enter같은 키보드 액션이 들어왔을 때 id가 있으면 id를 가지고 캐릭터를 찾는 페이지로 넘어가게 됩니다.

이 때 
```
Screen.SearchScreen.searchCharacter(id.text.toString())
```


```
 object SearchScreen : Screen("search_screen/{searchId}") {
        fun searchCharacter(searchId: String) = "search_screen/$searchId"
    }
```


아까 위에 sealed class에 정의해둔 fun searchCharacter 이걸 사용해서 화면이 이동하게 됩니다. 


해당 화면은 searchId라는 값을 이용해서 API 호출을 할 수 있게 됩니다.


[자세한 내용은 velog에!](https://velog.io/@darby-_-/Android-Compose-Navigation)