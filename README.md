# FTB Quest Translator
Client‑side web application for translating FTB Quest .snbt files
Клиентское веб‑приложение для перевода .snbt файлов квестов FTB

---

🇬🇧 English

Overview

FTB Quest Translator is a standalone, client‑side tool that translates text fields inside FTB Quest .snbt files. It runs entirely in your browser – no server, no installation, no API key required. The app uses the free Google Translate API to convert quest titles, descriptions, task names, lore, hover texts and more into any of 10+ languages.

All processing is done locally; only the text segments to be translated are sent to Google Translate. Your files never leave your computer.

🔗 Live demo / use directly: open the index.html file in your browser (Chromium‑based recommended).

---

✨ Features

· Full client‑side – works offline after first load (except translation requests).
· No server, no API key – uses public Google Translate endpoint.
· Smart field detection – translates title, subtitle, description, tasks[].title, display.Name, Lore[], hover texts.
· Preserves SNBT structure – leaves all technical data, NBT, item IDs untouched.
· Preserves format codes – &a, &l, §6 etc. are kept intact.
· Skips already translated text (Cyrillic detection) and technical IDs (colons, slashes, no spaces).
· Highly configurable – toggle each field, adjust concurrency, enable/disable cache, choose output path behaviour.
· Multilingual UI – interface available in English, Русский, Español (easily extensible).
· Caching – repeated identical translations are reused (can be disabled).
· ZIP download – all translated files are packed with original folder structure, chapters → chapters-translate.

---

📦 How to use (step by step)

1. Locate your FTB quest folder
      Usually found in:
      config/ftbquests/quests/chapters
      (inside your Minecraft instance directory).
2. Open the translator in your browser
      Simply open the index.html file.
      ⚠️ Use Chrome, Edge, or another Chromium‑based browser – Firefox does not support webkitdirectory.
3. Select the quest folder
      Click “Select quest folder” and choose the chapters folder (or any folder containing .snbt files).
4. Adjust settings (optional)
   · Choose which fields to translate.
   · Set translation rules (skip technical IDs, preserve format codes, etc.).
   · Change performance options (concurrent requests, cache).
   · Customise ZIP filename prefix.
5. Select target language
      From the dropdown, pick the language you want your quests to be translated into.
6. Translate & download
      Press the big “TRANSLATE AND DOWNLOAD ZIP” button.
      Progress is shown in real time; all .snbt files are processed.
7. Replace the folder
      Extract the downloaded ZIP. Inside you’ll find a folder named chapters-translate.
      Rename it to chapters and replace the original folder in your Minecraft instance.

✅ Your quests are now translated! Reload the game / server to see the changes.

---

🧪 Technical details

· Translation engine: Google Translate API (public) – no key required, but subject to rate limits (typically fine for quest files).
· File processing: Pure JavaScript, regex‑based parsing designed specifically for FTB Quest SNBT format.
· ZIP generation: JSZip + FileSaver.js (included via CDN).
· Browser compatibility: Requires webkitdirectory for folder selection → Chromium browsers only (Chrome, Edge, Opera, Brave). Firefox and Safari not supported for folder input, but you can select multiple files individually (not recommended for many files).

---

❓ FAQ / Troubleshooting

Q: My translated quests show weird characters or broken formatting.
A: Make sure “Preserve format codes” is enabled. Also check that the original file uses valid SNBT syntax.

Q: I get a “translation error” in the log.
A: This is usually a temporary network issue. The app falls back to the original text. Try again later or reduce concurrent requests.

Q: Can I translate quests from other mods?
A: This tool is optimised for FTB Quest .snbt files. It may work on similar structured files, but no guarantees.

Q: Is there a server version?
A: No, this is intentionally client‑side to keep your files private.

---

📄 License

This project is open source and available under the MIT License.
Feel free to modify, distribute, and use it for any purpose.

---

🙌 Credits

· Google Translate for the free API.
· JSZip and FileSaver.js – excellent libraries.

---

🇷🇺 Русский

Обзор

FTB Quest Translator – это полностью клиентское веб‑приложение для перевода текстовых полей в файлах квестов FTB (формат .snbt). Всё работает прямо в вашем браузере – не требуется сервер, установка или API‑ключ. Приложение использует бесплатный API Google Translate для перевода заголовков, описаний, названий заданий, лура, текстов при наведении и других полей на любой из 10+ языков.

Все операции выполняются локально; на Google Translate отправляются только сами текстовые фрагменты. Ваши файлы никогда не покидают ваш компьютер.

🔗 Использовать сразу: откройте файл index.html в браузере (рекомендуется на базе Chromium).

---

✨ Возможности

· Полностью на стороне клиента – работает без интернета после первой загрузки (кроме запросов перевода).
· Не требует сервера и ключей – использует публичный endpoint Google Translate.
· Умное определение полей – переводит title, subtitle, description, tasks[].title, display.Name, Lore[], hover.
· Сохраняет структуру SNBT – не трогает технические данные, NBT, ID предметов.
· Сохраняет коды форматирования – &a, &l, §6 и т.п. остаются нетронутыми.
· Пропускает уже переведённый текст (определение кириллицы) и технические ID (двоеточия, слеши, без пробелов).
· Гибкая настройка – можно включать/выключать перевод каждого типа полей, регулировать количество одновременных запросов, кэш, поведение выходных путей.
· Многоязычный интерфейс – доступен на английском, русском, испанском (легко расширить).
· Кэширование – повторяющиеся фразы переводятся один раз (можно отключить).
· Скачивание ZIP – все переведённые файлы упаковываются в архив с сохранением структуры папок, chapters → chapters-translate.

---

📦 Как использовать (по шагам)

1. Найдите папку с квестами FTB
      Обычно находится по пути:
      config/ftbquests/quests/chapters
      (внутри папки вашего экземпляра Minecraft).
2. Откройте переводчик в браузере
      Просто откройте файл index.html.
      ⚠️ Используйте Chrome, Edge или другой браузер на Chromium – Firefox не поддерживает webkitdirectory.
3. Выберите папку с квестами
      Нажмите «Выбрать папку с квестами» и укажите папку chapters (или любую папку, содержащую .snbt файлы).
4. Настройте параметры (по желанию)
   · Выберите, какие поля переводить.
   · Установите правила перевода (пропускать технические ID, сохранять коды форматирования и т.д.).
   · Измените параметры производительности (количество одновременных запросов, кэш).
   · Настройте префикс имени ZIP‑файла.
5. Выберите язык перевода
      Из выпадающего списка укажите язык, на который нужно перевести квесты.
6. Переведите и скачайте
      Нажмите большую кнопку «ПЕРЕВЕСТИ И СКАЧАТЬ ZIP».
      Ход выполнения отображается в реальном времени; все .snbt файлы будут обработаны.
7. Замените папку
      Распакуйте скачанный ZIP‑архив. Внутри вы найдёте папку chapters-translate.
      Переименуйте её в chapters и замените оригинальную папку в вашем экземпляре Minecraft.

✅ Ваши квесты переведены! Перезапустите игру / сервер, чтобы изменения вступили в силу.

---

🧪 Технические детали

· Движок перевода: Публичный API Google Translate – без ключа, но с ограничениями по частоте (обычно хватает для квестов).
· Обработка файлов: чистый JavaScript, парсинг на основе регулярных выражений, заточенный под формат SNBT от FTB Quest.
· Создание ZIP: JSZip + FileSaver.js (подключаются через CDN).
· Совместимость: для выбора папки требуется webkitdirectory → только браузеры на Chromium (Chrome, Edge, Opera, Brave). Firefox и Safari не поддерживают выбор папки, но можно выбрать файлы по одному (неудобно при большом количестве).

---

❓ Часто задаваемые вопросы

В: После перевода в квестах появляются странные символы или ломается форматирование.
О: Убедитесь, что опция «Сохранять коды форматирования» включена. Также проверьте, что исходный файл имеет корректный SNBT синтаксис.

В: В логе появляется «translation error».
О: Обычно это временная сетевая проблема. Приложение оставляет оригинальный текст. Попробуйте позже или уменьшите количество одновременных запросов.

В: Можно ли переводить квесты из других модов?
О: Инструмент оптимизирован для FTB Quest .snbt. Он может работать с похожими файлами, но гарантий нет.

В: Есть серверная версия?
О: Нет, это осознанное решение – всё остаётся на вашем компьютере.

---

📄 Лицензия

Проект распространяется под лицензией MIT.
Вы можете свободно изменять, распространять и использовать его в любых целях.

---

🙌 Благодарности

· Google Translate за бесплатный API.
· JSZip и FileSaver.js – отличные библиотеки.

---

Enjoy your translated quests! / Приятных квестов!