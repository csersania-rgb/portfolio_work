Шаг 1: C:\Users\rdrsm>mkdir license-audit && cd license-audit npm init -y: {
  "name": "license-audit",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "type": "commonjs"
}

C:\Users\rdrsm\license-audit>npm install lodash express better-sqlite3
npm error code ECONNRESET
npm error syscall read
npm error errno ECONNRESET
npm error network Invalid response body while trying to fetch https://registry.npmjs.org/better-sqlite3: read ECONNRESET
npm error network This is a problem related to network connectivity.
npm error network In most cases you are behind a proxy or have bad network settings.
npm error network
npm error network If you are behind a proxy, please make sure that the 'proxy' config is set properly.  See: 'npm help config'
npm error A complete log of this run can be found in: C:\Users\rdrsm\AppData\Local\npm-cache\_logs\2026-12-09T06_23_02_182Z-debug-0.log

Шаг 2:

C:\Users\rdrsm\license-audit>cat node_modules/lodash/package.json | grep license
"cat" не является внутренней или внешней
командой, исполняемой программой или пакетным файлом.

C:\Users\rdrsm\license-audit>head -20 node_modules/express/LICENSE
"head" не является внутренней или внешней
командой, исполняемой программой или пакетным файлом.

Шаг 3:

Встречаются MIT, ISC, Apache-2.0,BlueOak-1.0.0, BSD-3-Clause, BSD-2-Clause, CC-BY-3.0, CC0-1.0, (MIT AND CC-BY-3.0).

Почему в списке почти всегда преобладает MIT?
MIT состоит всего из одного короткого абзаца, понятного разработчику без юр. образования и обладает максимальной совместимостью

Шаг 4:

lodash	MIT	Пермиссивное Низкий: разрешено коммерческое использование и закрытие кода при сохранении copyright и текста лицензии.
express	MIT	Пермиссивное Низкий: свободное использование в коммерции при условии сохранения уведомления об авторских правах.
better-sqlite3	MIT	Пермиссивное Низкий: актуальные версии распространяются под MIT (при проверке файла LICENSE важно убедиться, что сохранены копирайты автора).
accepts MIT	Пермиссивное Низкий: требуется только атрибуция (сохранение текста лицензии).
cookie-signature MIT Пермиссивное Низкий: минимальные требования по атрибуции.
inherits ISC Пермиссивное Низкий: функциональный аналог MIT, ограничений для коммерции нет.
spdx-license-ids CC0-1.0 Общественное достояние / пермиссивное	Минимальный: автор отказался от имущественных прав в пользу общественного достояния.
ajv / json-schema MIT / (AFL-2.1 OR BSD-3-Clause)	Пермиссивное (двойная лицензия)	Низкий: можно выбрать вариант BSD-3-Clause, разрешающий коммерческое использование с атрибуцией.

Шаг 5:

1. MIT-приложение + GPL-библиотека:
Нет, распространять под MIT нельзя. Объединение кодов создаёт производное произведение и весь итоговый проект должен быть открыт.
2. SaaS-сервис с AGPL-пакетом:
Обязывает владельца сервиса раскрыть исходный код всего проекта пользователям. Из-за «сетевой оговорки» взаимодействие пользователя с программой по сети через браузер приравнивается к её распространению.
3. Коммерческий проект с пакетом UNLICENSED:
Использование в коммерции запрещено. До релиза нужно проверить, если прав нет — запросить лицензию у автора или заменить/удалить пакет.

Шаг 6:
1.Хотите ли вы, чтобы производные работы оставались свободными? 
Нет, для учебного проекта не требуется принуждать других разработчиков открывать их код.
2. Планируете ли коммерческое использование? 
Неа.
3. Это библиотека/пакет или законченное приложение? 
Небольшое учебный репозиторий, который могут брать за основу другие студенты или разработчики.
4. Требуют ли работодатели/заказчик конкретной лицензии? 
Нет, жёстких корпоративных требований нет.

Итоговый выбор: MIT License — самая простая, понятная и совместимая пермиссивная лицензия.
