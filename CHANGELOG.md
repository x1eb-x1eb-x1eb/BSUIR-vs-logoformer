# История изменений / Гісторыя змяненняў / Changelog
<!-- Формат: заголовок "## версия - дата", затем подразделы "### ru", "### be", "### en" со строками "- ...".
     Программа сама подтягивает этот файл с GitHub и показывает записи новее установленной версии. -->

## 1.0.1 - 2026-12-22
### ru
- Первая версия c доступом для скачивания через Github.
- Понятное к использованию приложение.
- fix: исправлена ошибка, при которой при перезаходе в приложение сбрасывались настройки папок.
### be
- Першая версія з доступам для спампоўвання праз GitHub.
- Зразумелае ў выкарыстанні прыкладанне.
- fix: выпраўлена памылка, пры якой пры перазаходзе ў прыкладанне скідваліся налады папак.
### en
- First version available for download via GitHub.
- Easy-to-use application.
- fix: fixed an issue where folder settings were reset upon restarting the app.


## 1.0.2 - 2026-12-22
### ru
- 
### be
- 
### en
- 


## 1.0.3 - 2026-12-22
### ru
- fix: Поправлено взаимодействие служебных ресурсов с публичной частью программы.
- fix: Обновлена конфигурация сборки для корректной упаковки служебных зависимостей.
- Автоматическая сборка и публикация релизов перенесены в GitHub Actions (режим `release` без необходимости локального Python у пользователей).
### be
- fix: Выпраўлена ўзаемадзеянне службовых рэсурсаў з публічнай часткай праграмы.
- fix: Абноўлена канфігурацыя зборкі для карэктнай упакоўкі службовых залежнасцей PySide6.
- Аўтаматычная зборка і публікацыя рэлізаў перанесены ў GitHub Actions (рэжым `release` без неабходнасці лакальнага Python у карыстальнікаў).
### en
- fix: Fixed interaction between internal resources and the public part of the application.
- fix: Updated the build configuration to properly package internal dependencies.
- Moved automated builds and release publishing to GitHub Actions (`release` mode, no local Python required for users).


## 1.0.4 - 2026-12-22
### ru
- Техническое обновление, не влияющее на стабильность работы программы.
### be
- Тэхнічнае абнаўленне, якое не ўплывае на стабільнасць працы праграмы.
### en
- Technical update that does not affect the stability of the application.э


## 1.0.5 - 2026-12-22
### ru
- Техническое обновление для проверки стабильности работы системы обновлений.
### be
- Тэхнічнае абнаўленне для праверкі стабільнасці працы сістэмы абнаўленняў.
### en
- Technical update to verify the stability of the update system.


## 1.0.6 - 2026-12-22
### ru
- feat: Добавлен экран запроса доступа в сеть при запуске программы для проверки обновлений и ключей.
- feat: Добавлена автоматическая отправка запроса в систему (UAC) на создание правила в Брандмауэре Windows с выводом подтверждения на экран.
- feat: Добавлена возможность отключить автоматическую проверку обновлений прямо в окне запроса (выбор сохраняется в настройках).
### be
- feat: Дададзены экран запыту доступу ў сетку пры запуску праграмы для праверкі абнаўленняў і ключоў.
- feat: Дададзена аўтаматычная адпраўка запыту ў сістэму (UAC) на стварэнне правіла ў Брандмаўэры Windows з вывадам пацвярджэння на экран.
- feat: Дададзена магчымасць адключыць аўтаматычную праверку абнаўленняў прама ў акне запыту (выбар захоўваецца ў наладах).
### en
- feat: Added a network access prompt on startup for checking updates and license keys.
- feat: Added automatic system request (UAC) to create a Windows Firewall rule with on-screen confirmation.
- feat: Added an option to disable automatic update checks directly from the prompt (preference is saved in settings).