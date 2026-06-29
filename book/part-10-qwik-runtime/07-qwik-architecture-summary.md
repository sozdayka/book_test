Глава 7. Qwik как система (полная архитектурная модель)

«Qwik нельзя понять по частям. Его можно понять только как целую машину выполнения.»

⸻

🧭 Пролог

До этого момента мы разобрали:

* QRL как единицу выполнения
* $() как compile-time boundary
* component$ как разрез execution graph
* signals как локальную реактивность
* useTask$ как resumable execution unit
* отсутствие lifecycle
* compiler как обязательный слой
* execution vs reactivity separation

⸻

Теперь мы собираем всё в одну систему.

⸻

1. Qwik — это не фреймворк

Qwik =

compile-time + runtime system для управления выполнением кода через события

⸻

2. Полная архитектура Qwik

            ┌────────────────────────────┐
            │      COMPILER LAYER        │
            └────────────────────────────┘
                        ↓
     ┌────────────────────────────────────────┐
     │ 1. AST analysis                       │
     │ 2. QRL graph creation                │
     │ 3. component$ boundary splitting     │
     │ 4. closure serialization             │
     │ 5. chunk generation                  │
     └────────────────────────────────────────┘
                        ↓
            ┌────────────────────────────┐
            │      STATIC OUTPUT         │
            │ HTML + QRL metadata        │
            └────────────────────────────┘
                        ↓
     ┌────────────────────────────────────────┐
     │          BROWSER RUNTIME              │
     └────────────────────────────────────────┘
                        ↓
     ┌────────────────────────────────────────┐
     │ 1. Event listener (minimal runtime)   │
     │ 2. QRL resolver                      │
     │ 3. Lazy chunk loader                │
     │ 4. Function reconstruction          │
     │ 5. Execution                        │
     │ 6. Signal → DOM update              │
     └────────────────────────────────────────┘

⸻

3. Главный инвариант Qwik

execution is never global — only event-local

⸻

4. Все части системы

⸻

4.1 QRL (execution unit)

* сериализованная функция
* не существует как runtime function
* восстанавливается по событию

⸻

4.2 component$

* compile-time boundary
* режет execution graph
* не существует в runtime

⸻

4.3 signals

* локальная реактивность
* без re-render
* прямые DOM bindings

⸻

4.4 useTask$

* resumable execution node
* не lifecycle-based
* event + dependency driven

⸻

4.5 $

* marker для compiler
* превращает function → QRL
* создаёт execution boundary

⸻

5. Runtime модель (упрощённо)

event
  ↓
QRL lookup
  ↓
chunk load
  ↓
execution
  ↓
signal update
  ↓
DOM patch

⸻

6. Почему Qwik работает

Потому что он убирает:

* hydration cost
* runtime boot cost
* full tree execution
* component lifecycle

⸻

И заменяет это на:

event-driven execution graph

⸻

7. Главная архитектурная идея

Application = graph of possible executions
NOT running process

⸻

8. React vs Qwik (финальное сравнение)

Модель	React	Qwik
execution	continuous runtime	event-based
component	live instance	compile-time boundary
state	triggers re-render	direct binding update
hydration	required	removed
compiler	optional	required

⸻

9. Самая важная мысль всей core theory

Qwik не оптимизирует React.

Qwik:

убирает необходимость существования React runtime модели вообще

⸻

🧠 Итог главы

После этой главы ты должен видеть Qwik как:

* compiler-driven system
* resumable execution graph
* event-based runtime
* non-lifecycle architecture

⸻

🚀 Переход дальше

Следующая глава:

👉 08-interview-level-summary.md

Там мы:

* превратим всю модель в ответы для собеса
* разберём “как объяснить Qwik за 2 минуты”
* и сделаем финальный senior cheat sheet

⸻