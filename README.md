# Сборка APK без компьютера (через GitHub)

1. Создай аккаунт на github.com и новый репозиторий (Private подойдёт).
2. Загрузи в него содержимое этой папки: Add file → Upload files.
   Если папка `.github` не загрузилась, создай файл вручную: Add file → Create new file,
   в имени пиши `.github/workflows/build.yml` и вставь текст из `build-workflow.yml`.
3. Открой вкладку Actions. Сборка стартует сама после загрузки, занимает около 5 минут.
   Если не стартовала: Build APK → Run workflow.
4. Когда рядом с запуском появится зелёная галочка, открой его и внизу в разделе Artifacts
   скачай `boxing-calendar-apk`. Это zip, внутри `app-debug.apk`.
5. Распакуй, открой APK на телефоне и разреши установку из этого источника.

# Обновления

Новую версию страницы положи в `www/index.html` в репозитории (иконка карандаша → вставить → Commit).
Сборка запустится сама, новый APK ставь поверх старого, отметки сохранятся.

# Сборка на компьютере

Нужны Node.js и Android Studio: `npm install`, `npx cap add android`, добавь в
`android/app/src/main/AndroidManifest.xml` разрешения POST_NOTIFICATIONS и SCHEDULE_EXACT_ALARM,
затем `npx cap sync android`, `npx cap open android`, Build → Build APK(s).

# Уведомления

Планируются на 14 дней вперёд, каждый раз новой фразой. Расписание пересоздаётся при каждом
открытии приложения и любой отметке. В выходные и после отметки дня уведомление не приходит.
