Глава 1. Execution Trace — как Qwik реально работает в браузере

«Qwik не запускает приложение. Он запускает только то, что потребовалось прямо сейчас.»

⸻

🧭 Пролог

До этого мы рассматривали:

* QRL как единицу исполнения
* $() как границу компиляции
* component$ как split point
* signals как локальную реактивность

⸻

Теперь вопрос:

что реально происходит в браузере при первом открытии страницы?

⸻

1. Шаг 0 — сервер

SSR generates HTML + QRL metadata

⸻

На сервере происходит:

* рендер HTML
* вставка QRL ссылок
* сериализация state
* НИКАКОГО JS исполнения

⸻

👉 это ключевой момент

⸻

2. Шаг 1 — загрузка страницы

Browser receives static HTML

⸻

Что важно:

* DOM уже готов
* нет hydration
* нет React-like boot
* нет component execution

⸻

👉 страница “живая визуально”, но не “запущенная”

⸻

3. Шаг 2 — пользователь ничего не делает

0 JS execution happens

⸻

Это фундамент Qwik:

idle cost = 0

⸻

4. Шаг 3 — происходит событие

Например:

User clicks button

⸻

Но обработчика нет в памяти.

Есть только:

<button q:click="./chunk.js#handler" />

⸻

👉 это не function — это QRL reference

⸻

5. Шаг 4 — QRL resolver

event → QRL lookup

⸻

Runtime делает:

* читает QRL metadata
* понимает какой chunk нужен
* запускает loader

⸻

6. Шаг 5 — загрузка кода

chunk.js is fetched lazily

⸻

Важно:

* не загружается весь app
* только нужный кусок
* только для конкретного события

⸻

7. Шаг 6 — восстановление функции

QRL → function reconstruction

⸻

Происходит:

* восстановление symbol
* восстановление capture context
* привязка runtime environment

⸻

👉 только сейчас функция становится “живой”

⸻

8. Шаг 7 — выполнение

handler executes

⸻

И только здесь:

* signal updates
* DOM bindings trigger updates
* side effects run

⸻

9. Шаг 8 — DOM update

signal → binding → DOM patch

⸻

Важно:

* нет re-render
* нет virtual DOM diff
* только точечное обновление

⸻

🧠 Полная цепочка Qwik

SSR
 ↓
HTML + QRL metadata
 ↓
Idle state (no JS)
 ↓
Event occurs
 ↓
QRL resolution
 ↓
Lazy chunk load
 ↓
Function reconstruction
 ↓
Execution
 ↓
Signal → DOM update

⸻

10. Главное отличие от React

React:

load → hydrate → render tree → keep runtime alive

⸻

Qwik:

load → nothing → event → load only what is needed

⸻

11. Ключевая идея главы

Qwik runtime =

event-driven execution engine over serialized code graph

⸻

12. Где здесь “приложение”?

В React:

приложение = runtime process

⸻

В Qwik:

приложение = data structure (execution graph)

⸻

13. Самый важный senior insight

Qwik переносит:

React	Qwik
startup cost	event-time cost
hydration	QRL resolution
runtime graph	serialized graph

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* нет app boot
* нет hydration phase
* нет global runtime
* есть event-driven execution system
* всё начинается только по событию

⸻

🚀 Переход дальше

Следующая глава:

👉 02-lazy-loading-model.md

Там мы разберём:

* как Qwik делит код на chunks
* как compiler решает границы загрузки
* почему QRL ≠ обычный dynamic import
* как строится dependency graph

⸻