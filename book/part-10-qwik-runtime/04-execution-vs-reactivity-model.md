Глава 4. Execution vs Reactivity — две разные системы

«В React реактивность и выполнение — одно и то же. В Qwik — это разные слои реальности.»

⸻

🧭 Пролог

В большинстве UI-фреймворков:

изменение состояния = выполнение кода

⸻

Это выглядит естественно, но это архитектурное смешение.

⸻

Qwik делает радикальный разрыв:

execution ≠ reactivity

⸻

1. Ошибка мышления (React модель)

❌ В React:

state change → re-render → execution happens

⸻

React связывает:

* реактивность
* выполнение
* UI обновление

в одну цепочку

⸻

2. Модель Qwik

Qwik разделяет систему на 2 независимых слоя:

⸻

1. Execution layer

QRL → function execution → event-driven runtime

⸻

2. Reactivity layer

signals → DOM bindings update

⸻

👉 они НЕ зависят друг от друга напрямую

⸻

3. Главный разрыв

React:

reactivity triggers execution

⸻

Qwik:

execution is triggered by events
reactivity only updates bindings

⸻

4. Что такое execution в Qwik

Execution =

* QRL resolution
* chunk loading
* function run
* side effects

⸻

event → execution

⸻

5. Что такое reactivity в Qwik

Reactivity =

* signal change
* DOM binding update
* no component rerender

⸻

signal → DOM update

⸻

6. Ключевая разница

Concept	React	Qwik
execution trigger	state change	event
reactivity model	core runtime	local binding system
UI update	re-render	DOM patch
coupling	tight	separated

⸻

7. Почему это важно

Если не разделять эти системы:

* кажется, что Qwik = React с оптимизациями
* теряется идея resumability
* исчезает смысл QRL

⸻

8. Mental model Qwik

Execution system = event-driven
Reactivity system = signal-driven

⸻

👉 это две параллельные подсистемы

⸻

9. Что делает signal в реальности

count.value++

⸻

Это НЕ запускает execution graph.

Это:

updates bound DOM nodes only

⸻

10. Что делает event

click → QRL resolve → function execution

⸻

👉 это запускает execution layer

⸻

11. Почему React не может так работать

Потому что:

* execution = component re-run
* reactivity = same system

⸻

👉 нет separation of concerns

⸻

12. Почему Qwik может

Потому что:

* execution is serialized (QRL)
* reactivity is localized (signals)
* compiler defines boundaries

⸻

13. Самая важная идея главы

Qwik — это не reactive framework.

Qwik — это:

execution system + lightweight reactive binding system

⸻

14. Senior insight

Если тебя спрашивают:

“How does reactivity work in Qwik?”

✔ правильный ответ:

⸻

Reactivity in Qwik is decoupled from execution. Signals update DOM bindings directly, while execution is handled separately through QRL resolution triggered by events.

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* execution ≠ reactivity
* events trigger execution, not state
* signals do NOT cause re-renders
* Qwik splits UI into two independent systems
* compiler enforces separation

⸻

🚀 Переход дальше

Следующая глава:

👉 05-lifecycle-removal.md

Там мы разберём:

* почему в Qwik нет React lifecycle
* что заменяет mount/update/unmount
* как работает “resumability instead of lifecycle”
* и почему lifecycle model вообще исчезает

⸻пр