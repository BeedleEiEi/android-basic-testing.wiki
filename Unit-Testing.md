Android Studio มี Unit Test ให้ใช้โดยต้องเข้าไป config ใน build.gradle ในส่วนของ app
โดย มีองค์ประกอบหลักคือ
1. ClassTest
2.TestCase
ใน TestCase ประกอบไปด้วย Arrange , Act, Assert


รันใน Terminal ของ Android Studio
$gradlew <TaskName> ex:TestCoverageReport
$gradlew tasks
$gradlew testDebugUnitTest

โดยจะแสดงเป็น Report

Monkey Test
$ adb shell monkey -p cc.somkiat.basicunittesting -s 500
