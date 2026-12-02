# OpenAugustus Android Fixes

## Что исправлено
- AWT/Swing/JavaFX краши (SystemTray, JavaFX Audio, Swing Console)
- JInput (RawMouseInputThread)
- WatchService (DirectoryWatcher)
- JavaFX Audio
- GL_MAX_TEXTURE_SIZE (TextureUtils, Minecraft.getGLMaximumTextureSize)
- ConcurrentHashMap для текстур
- ClassLoader-фоллбэк для getResourceAsStream("/...")
- System.exit(0) → лог
- ... (полный список из CHANGES-ANDROID-FIXES.md)

## Что НЕ исправлено
- **Assets для 1.8.9**: игра падает с `FileNotFoundException: minecraft:textures/font/ascii.png`, если в папке assets нет ванильных ресурсов.
- **Решение**: скопировать `assets/minecraft` из чистой 1.8.9 в папку версии OpenAugustus (или переустановить версию через лаунчер).

## Как собрать
- JDK 17 для Gradle, JDK 8 для компиляции
- `JAVA_HOME=/path/to/jdk17 ./gradlew clean build`
- Готовый jar: `build/libs/openaugustus-b4.23.3-all.jar`

## Известные ограничения
- ZalithLauncher 2, Android, Java 8, Minecraft 1.8.9
- Не тестировалось на других лаунчерах
