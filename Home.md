Welcome to the Test_Artifact01 wiki!

1. Install IntelliJ
2. Install Git https://git-scm.com/download/win
3. Download plugins for "ignorefile" - https://plugins.jetbrains.com/plugin/7495?pr=idea
(IntelliJ File>Settings>Plugins>Install plugin from disk )
4. Good article -http://greggigon.com/2012/07/17/testng-ng-next-generation-of-a-runner-for-testng/
(Note :Do not use "apply plugin: 'testngng' " in your gradle file)
5. You can specify which testng suites to execute in a test task inside gradle using the following:
test {
     useTestNG {
         suites 'src/main/resources/testng.xml'
     }
 }

6. IntelliJ to Gradle to Junit to Git tut  -https://www.youtube.com/watch?v=krJCtAZ_to8
7. IntlliJ to Maven to WebDriver https://www.youtube.com/watch?v=VZxpv5l5JvY



