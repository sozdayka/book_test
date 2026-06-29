Глава 3. Почему Qwik невозможен без компилятора

«Qwik — это не runtime-фреймворк. Это скомпилированная модель выполнения.»

⸻

🧭 Пролог

В React и Vue:

* компилятор — опционален (Babel, Vite, SWC)
* runtime может работать сам по себе

⸻

В Qwik:

runtime без compiler = невозможная система

⸻

1. Главная идея главы

Qwik требует compile-time анализа потому что:

runtime не знает, где находятся границы выполнения

⸻

2. Что именно нужно Qwik от компилятора

1. Разбиение execution graph

function → QRL nodes

⸻

2. Определение boundaries

* component$
* $
* useTask$
* event handlers

⸻

3. Capture extraction

closure → serialized context

⸻

4. Chunk generation

QRL → JS chunks

⸻

3. Почему runtime не может это сделать

Потому что runtime:

* не видит AST
* не может анализировать closure graph
* не знает будущих execution paths

⸻

👉 значит он не может построить QRL graph

⸻

4. Ключевая разница

React runtime:

runtime = execution engine

⸻

Qwik runtime:

runtime = execution resolver only

⸻

👉 вся “умная работа” вынесена в compiler

⸻

5. Что происходит на compile-time

Qwik compiler делает 4 критические вещи:

⸻

1. AST analysis

parse code → detect QRL boundaries

⸻

2. Execution graph build

functions → nodes → dependency graph

⸻

3. Serialization preparation

closures → capture objects

⸻

4. Chunk splitting

nodes → lazy load chunks

⸻

6. Почему это критично

Без compiler:

* QRL не существует
* lazy execution невозможен
* resumability ломается
* event-driven loading исчезает

⸻

👉 Qwik превращается в обычный SPA

⸻

7. Mental model

compiler = system that precomputes execution strategy

⸻

8. Runtime роль

Runtime в Qwik делает только:

* listen events
* resolve QRL
* load chunks
* execute functions

⸻

👉 он НЕ анализирует код

⸻

9. Почему это уникально среди фреймворков

React / Vue:

* runtime-heavy systems

⸻

Qwik:

* compiler-heavy system

⸻

10. Самая важная идея главы

Qwik переносит интеллект системы:

из runtime → build-time

⸻

11. Senior insight

Если в интервью тебя спрашивают:

“Почему Qwik требует compiler?”

✔ правильный ответ:

⸻

Qwik relies on compile-time decomposition of execution into serialized QRL units. Without compiler, runtime cannot infer execution boundaries, capture context, or build lazy-loading graph, which breaks resumability model.

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* Qwik = compiler-driven architecture
* runtime = execution resolver only
* QRL graph создаётся на build-time
* lazy execution невозможен без AST analysis
* compiler = core of system, not optimization

⸻

🚀 Переход дальше

Следующая глава:

👉 04-execution-vs-reactivity-model.md

Там мы разберём:

* почему Qwik НЕ имеет React-style reactivity model
* как signals обходят re-render
* где заканчивается execution и начинается reactivity
* и как всё это связано с QRL graph

⸻