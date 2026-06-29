Глава 2. Lazy Loading Model — как Qwik решает, что и когда загружать

«Qwik не грузит приложение. Он грузит последствия событий.»

⸻

🧭 Пролог

В обычных SPA:

* bundle загружается целиком или по route
* код уже “готов к жизни”
* runtime сам решает, что выполнять

⸻

В Qwik всё наоборот:

код не существует как целое приложение в браузере

⸻

1. Главная идея Qwik lazy model

load only what is required for current event

⸻

Не:

* компонент
* страница
* модуль

⸻

А:

конкретная функция исполнения (QRL)

⸻

2. Что компилятор делает заранее

На build-time Qwik:

1. Разрезает код

app → QRL graph

⸻

2. Определяет boundaries

* component$
* $
* event handlers
* tasks

⸻

3. Создаёт chunks

QRL → chunk mapping

⸻

3. Как выглядит runtime модель

event → QRL → chunk → execution

⸻

👉 это уже не SPA model

⸻

4. Ключевая разница с dynamic import

React / Vite:

import('./feature')

* developer решает split point

⸻

Qwik:

compiler decides split points automatically

⸻

👉 это критично

⸻

5. Lazy loading в Qwik ≠ route splitting

В React:

* lazy = page-level

⸻

В Qwik:

* lazy = function-level

⸻

function granularity = smallest possible execution unit

⸻

6. Execution-driven loading

Qwik грузит код не потому что:

* страница открылась

⸻

А потому что:

* произошло событие

⸻

click → resolve QRL → load only handler chunk

⸻

7. Почему это возможно

Потому что:

* execution graph сериализован
* все функции имеют metadata
* нет hidden runtime dependencies

⸻

8. Compiler role (ключевой момент)

Компилятор:

делает 3 вещи:

⸻

1. Finds boundaries

component$ / $ / useTask$

⸻

2. Extracts execution units

function → QRL node

⸻

3. Builds dependency map

QRL → chunk → capture context

⸻

9. Что происходит при клике

1. event fired
2. QRL identified
3. chunk requested
4. function reconstructed
5. executed

⸻

👉 всё это происходит per-event

⸻

10. Почему нет “bundle loading upfront”

Потому что:

Qwik assumes most code will never execute

⸻

Это ключевой assumption архитектуры

⸻

11. Senior mental model

Qwik lazy loading =

“compile-time predicted execution demand model”

⸻

12. React vs Qwik (очень важно для интервью)

React:

bundle loaded → runtime decides usage

⸻

Qwik:

compiler decides usage → runtime loads on demand

⸻

13. Главный инсайт главы

Qwik shifts responsibility:

System	Responsibility
React	runtime decides what to execute
Qwik	compiler decides what to load

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* lazy loading = execution-driven, not route-driven
* compiler делает split points
* QRL defines loading boundaries
* chunks are function-level, not page-level
* runtime does minimal work

⸻

🚀 Переход дальше

Следующая глава:

👉 03-why-qwik-needs-compiler.md

Там мы разберём:

* почему Qwik без compiler невозможен
* что именно compiler анализирует
* почему runtime не может заменить compiler
* как строится QRL graph на AST уровне

⸻