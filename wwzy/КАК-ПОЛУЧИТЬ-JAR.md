# Как получить готовый jar без установки программ

1. Зарегистрируйся на github.com (бесплатно).
2. Нажми "+" > New repository, имя beautymod, затем Create repository.
3. Распакуй архив на компьютере.
4. На странице репозитория нажми "uploading an existing file", перетащи ВСЁ содержимое
   распакованной папки (src, .github и остальные файлы) и нажми Commit changes.
5. Открой вкладку Actions и дождись зелёной галочки (несколько минут).
   Если запусков нет: Add file > Create new file, имя .github/workflows/build.yml,
   вставь туда содержимое этого файла из архива и нажми Commit changes.
6. Открой этот запуск, внизу в Artifacts скачай beautymod-jar и распакуй.
7. Установи Fabric Loader для 1.21.1 (fabricmc.net/use/installer).
8. Положи beautymod-1.0.0.jar и Fabric API для 1.21.1 (modrinth.com/mod/fabric-api)
   в папку .minecraft/mods.

Если вместо галочки красный крестик: открой запуск, скопируй строки с ошибкой и пришли их.
