![Vubni · Егор · Backend и SRE. Ночной город, редактор кода и кот на подоконнике](assets/night-shift.svg)

# Привет, я Егор!

Учусь на первом курсе **Центрального университета**. Пишу бэкенд на Python, делаю приложения на C++ и Qt, участвую в хакатонах. В финале **PROD 2026** работал над двумя проектами — своей платформой для A/B-тестов и командным сервисом кэшбэка.

В 2022 году я начал писать голосового помощника Jarvis на Python. В 2025-м взялся переписывать клиент на C++ и столкнулся с забавной задачей. **Как научить помощника не перебивать меня?** Разница между «Джарвис» и «Джарвис, открой браузер» в моём коде — пауза в [350 миллисекунд](https://github.com/Vubni/jarvis-voice_user/blob/main/scripts/speech_recognition.cpp#L228-L253).

Сейчас меня особенно интересует **SRE**. Хочу уметь по логам одного запроса понять, где сломался сервис, и спроектировать API так, чтобы потерянный ответ не оборачивался повторной записью в базе.

<p align="center">
  <img src="assets/stack-code.svg" width="394" alt="Python, C++, Go, Qt">
  <img src="assets/stack-ops.svg" width="394" alt="PostgreSQL, Docker, Linux, Git">
</p>

## Как я пишу бэкенд

У меня есть [свой шаблон проекта](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/README.md?plain=1#L394-L413). Я дорабатывал его от проекта к проекту. В `api/` держу HTTP-обработчики, в `functions/` — правила сервиса, а в `database/` — работу с базой.

В [«Школе+»](https://github.com/Vubni/School-hub) я реализовал расчёт [расписания на конкретный день](https://github.com/Vubni/School-hub/blob/main/functions/schedule.py#L15-L49). К обычной неделе нужно было применить замены уроков и учесть изменения в расписании звонков. В [«Поступишке»](https://github.com/Vubni/postupishka) на буткемпе ЦУ делал бэкенд для абитуриентов с [профориентационным опросом](https://github.com/Vubni/postupishka/blob/main/functions/specialization.py). Ту же структуру я взял с собой в финал PROD.

## Три проекта изнутри

[![01 · LOTTY · Открыть репозиторий платформы A/B-тестов](assets/lotty.svg)](https://github.com/Vubni/A-B-platform-PROD-final-2026)

**Платформа A/B-тестов** · Индивидуальный этап финала PROD 2026

Я спроектировал таблицы PostgreSQL и написал основную логику сервиса. API выбирает вариант эксперимента для пользователя, сохраняет решение и связывает с ним последующие события.

Ещё я реализовал **автоматическую остановку эксперимента**. Для каждой защитной метрики можно задать интервал, порог и действие. Если значение превышает порог, платформа фиксирует причину и ставит эксперимент на паузу или возвращает контрольный вариант.

[Выбор варианта](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/backend/functions/decide.py) · [Проверка метрик](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/backend/functions/guardrails.py#L141-L169) · [Тесты API](https://github.com/Vubni/A-B-platform-PROD-final-2026/blob/main/tests/test_decide_api.py)

[![02 · T-Cash · Открыть репозиторий сервиса кэшбэка](assets/t-cash.svg)](https://github.com/Vubni/T-Cash-PROD-FINAL-2026)

**Выбор категорий кэшбэка** · Командный этап финала PROD 2026

Представь, что ты выбрал категории, нажал «Подтвердить» и в этот момент пропала связь. На сервере выбор уже сохранён. Что произойдёт, если нажать ещё раз?

Я добавил в API поддержку `Idempotency-Key` и написал тесты. Чтобы два запроса одного пользователя не обрабатывались одновременно, использовал транзакционную блокировку в PostgreSQL. Если запрос повторился, возвращаю сохранённый ответ. Если с тем же ключом пришёл другой список категорий, API отвечает `409 Conflict`.

[Мой коммит](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/commit/f3cd44b7dca1872df47879051b41c0077bdc6975) · [Транзакция](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/blob/dev/functions/selection.py#L182-L236) · [Тесты повторных запросов](https://github.com/Vubni/T-Cash-PROD-FINAL-2026/blob/dev/tests/unit/test_selection.py)

[![03 · Jarvis · Открыть репозиторий голосового клиента](assets/jarvis.svg)](https://github.com/Vubni/jarvis-voice_user)

**Голосовой помощник для Windows** · C++ / Qt / Vosk / Python

Если просто позвать «Джарвис» и замолчать, помощник поздоровается. Если сразу продолжить «Джарвис, открой браузер», приветствие помешает. Поэтому я откладываю его на 350 мс и отменяю, если за это время распознаватель уже услышал продолжение.

Клиент распознаёт речь локально через Vosk. На сервере я сначала ищу похожую команду этого пользователя в PostgreSQL. Если подходящей записи нет, передаю фразу языковой модели. Клиент остался экспериментальным.

[Распознавание речи](https://github.com/Vubni/jarvis-voice_user/blob/main/scripts/speech_recognition.cpp) · [Сервер на Python](https://github.com/Vubni/jarvis-voice_server) · [Поиск команды](https://github.com/Vubni/jarvis-voice_server/blob/main/functions/commands.py#L62-L103)

## Что ещё можно посмотреть

**[Соседи · Диск](https://github.com/Vubni/diskcu-neighbors)** — Telegram Mini App для поиска соседей по общежитию. Чтобы разобраться с пустым экраном при запуске, я [связал события клиента и сервера](https://github.com/Vubni/diskcu-neighbors/commit/1e17dfb83e60a4d20cb5ccc968fd8fa7bbb9c49e) одним идентификатором. По нему можно увидеть, загрузилась ли страница, запустился ли JavaScript и что ответил API. [Проверка запуска](https://github.com/Vubni/diskcu-neighbors/blob/main/deploy/smoke.py)

**[Redirect Verdict](https://github.com/Vubni/redirect-verdict)** — написал общий модуль для браузера и MCP-сервера. Он сравнивает две выгрузки коротких ссылок и находит пропавшие адреса, смену назначения и потерянные UTM-метки. [Открыть демо](https://redirect-verdict-vubni.vercel.app/)

<details>
<summary><strong>Ещё четыре проекта</strong> · Telegram, сети, тестирование и CLI</summary>

- [Jarvis в Telegram](https://github.com/Vubni/Jarvis_in_chat) — модульный ассистент на aiogram и Telethon с переводом сообщений.
- [Wi-Fi по комнатам](https://github.com/Vubni/wifi-room-check) — утилита на Swift для сравнения уровня сигнала, задержки и потерь до роутера.
- [Site Check Lab](https://github.com/Vubni/site-check-lab) — четыре учебных стенда для воспроизведения сбоев форм и проверки в Chromium и WebKit.
- [Subnet Contract Check](https://github.com/Vubni/subnet-contract-check) — Python CLI, который сравнивает два снимка каталога Chutes и проверяет, остались ли модели с нужными функциями и ценой.

</details>

<details>
<summary><strong>About me in English</strong></summary>

I'm Egor, a first-year student at Central University. I build Python backends and desktop apps in C++ and Qt. I’m especially interested in how services handle retries and how to trace a failed request across a client and a server.

For the 2026 PROD finals, I designed the database and wrote the core logic of an A/B testing platform. On the T-Cash team, I implemented idempotent cashback category selection. My longest-running personal experiment is Jarvis, a voice assistant I started in Python and later began rewriting in C++.

</details>
