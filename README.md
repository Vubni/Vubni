<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/night-shift.svg">
  <img src="assets/morning-shift.svg" width="1200" alt="Vubni · Егор · Backend и SRE. За окном город, на столе редактор кода и кот на стопке книг">
</picture>

<p align="center">
  <a href="#lotty"><b>LOTTY</b></a> ·
  <a href="#t-cash"><b>T-Cash</b></a> ·
  <a href="#jarvis"><b>Jarvis</b></a> ·
  <a href="#more">Ещё</a> ·
  <a href="#en">EN</a>
</p>

# Привет, я Егор!

Учусь на первом курсе **Центрального университета**. Пишу бэкенд на Python, делаю приложения на C++ и Qt, участвую в хакатонах. В финале **PROD 2026** сделал свою платформу для A/B-тестов, а в команде работал над сервисом кэшбэка.

Сейчас увлёкся **SRE**. Мне интересно, как по логам понять, почему у пользователя [вместо приложения пустой экран](#neighbors), и как [безопасно повторить запрос](#t-cash), если ответ сервера потерялся.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-code.svg">
    <img src="assets/stack-code-light.svg" width="394" alt="Python, C++, Go, Qt">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-ops.svg">
    <img src="assets/stack-ops-light.svg" width="394" alt="PostgreSQL, Docker, Linux, Git">
  </picture>
</p>

## Три задачи из моих проектов

<a name="lotty"></a>

<a href="https://github.com/Vubni/A-B-platform-PROD-final-2026">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lotty.svg">
    <img src="assets/lotty-light.svg" width="1200" alt="01 · LOTTY · Открыть репозиторий платформы A/B-тестов">
  </picture>
</a>

**Платформа для A/B-тестов** · Индивидуальный этап финала PROD 2026

Я спроектировал таблицы в PostgreSQL и написал основную логику LOTTY. Сервис выбирает, какой вариант показать пользователю, и связывает с этим решением последующие события.

Я добавил **автоматическую остановку теста**. Для каждой защитной метрики можно задать порог и период расчёта. Если метрика превышает порог, LOTTY записывает причину и в зависимости от настроек ставит тест на паузу или возвращает контрольный вариант.

[Выбор варианта](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/backend/functions/decide.py) · [Метрики](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/backend/functions/guardrails.py#L141-L169) · [Тесты API](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/tests/test_decide_api.py)

<a name="t-cash"></a>

<a href="https://github.com/Vubni/T-Cash-PROD-FINAL-2026">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/t-cash.svg">
    <img src="assets/t-cash-light.svg" width="1200" alt="02 · T-Cash · Открыть репозиторий сервиса кэшбэка">
  </picture>
</a>

**Выбор категорий кэшбэка** · Командный этап финала PROD 2026

Сервер уже сохранил выбор, а на телефоне пропала связь. Пользователь снова нажимает «Подтвердить». Я отвечал за то, чтобы **в базе не появилась вторая запись**.

Я добавил в API `Idempotency-Key` и написал тесты. При повторе с тем же ключом сервер возвращает сохранённый ответ. Если с тем же ключом пришли другие категории, API отвечает `409 Conflict`.

На случай, когда оба запроса приходят одновременно, я добавил транзакционную блокировку в PostgreSQL. Теперь второй запрос ждёт, пока завершится первый.

[Мой коммит](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/commit/f3cd44b7dca1872df47879051b41c0077bdc6975) · [Блокировка и запись](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/blob/dev/functions/selection.py#L182-L236) · [Тесты](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/blob/dev/tests/unit/test_selection.py)

<a name="jarvis"></a>

<a href="https://github.com/Vubni/jarvis-voice_user">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/jarvis.svg">
    <img src="assets/jarvis-light.svg" width="1200" alt="03 · Jarvis · Открыть репозиторий голосового клиента">
  </picture>
</a>

**Голосовой помощник для Windows** · Личный проект

В 2022 году я начал писать Jarvis на Python. В 2025-м взялся переписывать клиент на C++ и Qt.

**Как научить Джарвиса не перебивать меня?** Если я говорю «Джарвис» и замолкаю, он здоровается. А когда прошу «Джарвис, открой браузер», приветствие мешает. Поэтому я отложил его на [350 мс](https://github.com/Vubni/jarvis-voice_user/blob/main/scripts/speech_recognition.cpp#L228-L253). Если за это время Vosk распознаёт продолжение фразы, клиент отменяет приветствие.

Клиент пока экспериментальный. Речь он распознаёт локально. На сервере я ищу похожую команду пользователя в PostgreSQL и только для новых команд обращаюсь к языковой модели.

[Клиент на C++](https://github.com/Vubni/jarvis-voice_user/blob/main/scripts/speech_recognition.cpp) · [Сервер](https://github.com/Vubni/jarvis-voice_server) · [Поиск команды](https://github.com/Vubni/jarvis-voice_server/blob/main/functions/commands.py#L62-L103)

## От «Школы+» до PROD

Для бэкенда я собрал [свой шаблон](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/README.md?plain=1#L394-L413). Дорабатывал его от проекта к проекту и в итоге взял с собой в финал PROD.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/backend.svg">
  <img src="assets/backend-light.svg" width="1200" alt="В api/ я держу HTTP-обработчики, в functions/ пишу логику сервиса, в database/ работаю с базой данных">
</picture>

В [«Школе+»](https://github.com/Vubni/School-hub) я написал функцию, которая [собирает расписание на день](https://github.com/Vubni/School-hub/blob/main/functions/schedule.py#L15-L49). Она берёт обычное расписание класса на неделю, учитывает замены уроков и поправки в расписании звонков.

На буткемпе ЦУ я делал бэкенд [«Поступишки»](https://github.com/Vubni/postupishka). В той же папке `functions/` лежит [профориентационный опрос для абитуриентов](https://github.com/Vubni/postupishka/blob/main/functions/specialization.py).

<a name="more"></a>

## Ещё проекты

<a name="neighbors"></a>

**[Соседи · Диск](https://github.com/Vubni/diskcu-neighbors)** · Telegram Mini App для поиска соседей по общежитию

Чтобы найти причину пустого экрана, я [связал события клиента и сервера](https://github.com/Vubni/diskcu-neighbors/commit/1e17dfb83e60a4d20cb5ccc968fd8fa7bbb9c49e) одним идентификатором. По нему видно, загрузилась ли страница, запустился ли JavaScript и что ответил API. [Проверка запуска](https://github.com/Vubni/diskcu-neighbors/blob/main/deploy/smoke.py)

**[Redirect Verdict](https://github.com/Vubni/redirect-verdict)** · [Открыть демо](https://redirect-verdict-vubni.vercel.app/)

Я написал общий модуль для браузера и MCP-сервера. Он сравнивает две выгрузки коротких ссылок и показывает, какие ссылки пропали, сменили адрес назначения или потеряли UTM-метки.

<details>
<summary><strong>Ещё четыре проекта</strong> · Telegram, Wi-Fi, тестирование и CLI</summary>

- **[Jarvis в Telegram](https://github.com/Vubni/Jarvis_in_chat)**. Модульный помощник на aiogram и Telethon с переводом сообщений.
- **[Wi-Fi по комнатам](https://github.com/Vubni/wifi-room-check)**. Утилита на Swift для сравнения уровня сигнала, задержки и потерь пакетов до роутера.
- **[Site Check Lab](https://github.com/Vubni/site-check-lab)**. Четыре учебных стенда, на которых можно воспроизвести сбои форм в Chromium и WebKit.
- **[Subnet Contract Check](https://github.com/Vubni/subnet-contract-check)**. Утилита на Python сравнивает два снимка каталога Chutes и проверяет, остались ли модели с нужными функциями и ценой.

</details>

<a name="en"></a>

## About me

I'm Egor, a first-year student at Central University. I build Python backends and desktop apps in C++ and Qt. I'm interested in site reliability, especially how to trace a failed request and make retries safe.

For the 2026 PROD finals, I designed the database and wrote the core logic for [LOTTY](#lotty), an A/B testing platform. On the [T-Cash](#t-cash) team, I made cashback category selection idempotent and wrote tests for retries. I started [Jarvis](#jarvis), my voice assistant, in Python in 2022 and began rewriting the Windows client in C++ and Qt in 2025.
