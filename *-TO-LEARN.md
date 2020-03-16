* Tech-stack  
   * [Kotlin](https://kotlinlang.org/) \+ [Coroutines](https://kotlinlang.org/docs/reference/coroutines-overview.html) \- perform background operations
   * [Kodein](https://kodein.org/Kodein-DI/) \- dependency injection
   * [Retrofit](https://square.github.io/retrofit/) \- networking
   * [Jetpack](https://developer.android.com/jetpack)  
      * [Navigation](https://developer.android.com/topic/libraries/architecture/navigation/) \- deal with whole in-app navigation
      * [LiveData](https://developer.android.com/topic/libraries/architecture/livedata) \- notify views about database change
      * [Lifecycle](https://developer.android.com/topic/libraries/architecture/lifecycle) \- perform action when lifecycle state changes
      * [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) \- store and manage UI-related data in a lifecycle conscious way
   * [Coil](https://github.com/coil-kt/coil) \- image loading library with Kotlin idiomatic API
   * [Lottie](http://airbnb.io/lottie) \- animation library
   * [Stetho](http://facebook.github.io/stetho/) \- application debugging tool
   * [and more...](https://github.com/igorwojda/android-showcase/blob/master/buildSrc/src/main/kotlin/LibraryDependency.kt)
* Architecture  
   * Clean Architecture (at module level)
   * MVVM + MVI (presentation layer)
   * [Dynamic feature modules](https://developer.android.com/studio/projects/dynamic-delivery)
   * [Android Architecture components](https://developer.android.com/topic/libraries/architecture) ([ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel), [LiveData](https://developer.android.com/topic/libraries/architecture/livedata), [Navigation](https://developer.android.com/jetpack/androidx/releases/navigation), [SafeArgs](https://developer.android.com/guide/navigation/navigation-pass-data#Safe-args) plugin)
* Tests  
   * [Unit Tests](https://en.wikipedia.org/wiki/Unit_testing) ([JUnit](https://junit.org/junit4/))
   * [Mockito](https://github.com/mockito/mockito) \+ [Mockito-Kotlin](https://github.com/nhaarman/mockito-kotlin)
   * [Kluent](https://github.com/MarkusAmshove/Kluent)
* Gradle  
   * [Gradle Kotlin DSL](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
   * Custom tasks
   * Plugins ([Ktlint](https://github.com/JLLeitschuh/ktlint-gradle), [Detekt](https://github.com/arturbosch/detekt#with-gradle), [Versions](https://github.com/ben-manes/gradle-versions-plugin), [SafeArgs](https://developer.android.com/guide/navigation/navigation-pass-data#Safe-args))