# EasyDevKit Demo

![EasyDevKit 0.2.0 — приборы для Compose Multiplatform](EasyDevKit-020-Habr.jpg)

Демо EasyDevKit 0.2.0 для Compose Multiplatform. Вкладка «Эффекты» показывает рамки и эффекты текста, вкладка «Приборы» — термометры, индикаторы, часы, компас, счётчик и ваттметр. Проект подключает `ru.avicorp:easydevkit:0.2.0` из Maven Central.

- **Android** — откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Запустите модуль `demo`.
- **Desktop** — с JDK 17 выполните `./gradlew :demo:run` из корня проекта. В Windows используйте `gradlew.bat :demo:run`.
- **iOS** — на macOS с JDK 17 откройте `iosApp/EasyDevKit.xcodeproj` в Xcode, выберите схему `EasyDevKit` и запустите её на симуляторе.

## Статья и документация

- [Первая часть на Хабре — как устроены эффекты EasyDevKit](https://habr.com/ru/articles/1119100/)
- [Документация EasyDevKit 0.2.0 на avicorp.ru](https://www.avicorp.ru/index.php/ru?view=article&id=37:easydevkit-ru&catid=2)
