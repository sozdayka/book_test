Глава 6. Qwik vs React — столкновение моделей

«React и Qwik нельзя сравнивать как инструменты. Их можно сравнивать только как разные способы существования UI.»

⸻

🧭 Пролог

На уровне API кажется, что:

* React и Qwik делают одно и то же
* оба рендерят UI
* оба имеют state
* оба реагируют на события

⸻

Но это иллюзия.

⸻

1. Главная ошибка сравнения

❌ Обычный взгляд:

* React = старый фреймворк
* Qwik = новый фреймворк

⸻

❌ Это неверно

⸻

✔ Правильный взгляд:

React и Qwik используют разные модели существования приложения

⸻

2. React модель

Application = continuously running runtime tree

⸻

Основные свойства:

* компонент существует в памяти
* state живёт внутри runtime
* re-render = основной механизм обновления
* lifecycle обязателен
* hydration восстанавливает runtime

⸻

3. Qwik модель

Application = serialized execution graph

⸻

Основные свойства:

* нет живого component tree
* нет runtime app state
* нет hydration phase
* execution происходит по событию
* всё описано через QRL

⸻

4. Ключевое различие

React:

UI = процесс, который живёт

⸻

Qwik:

UI = структура, которая активируется

⸻

5. Execution model

React:

state change → re-render → diff → DOM update

⸻

Qwik:

event → QRL resolve → execution → DOM binding update

⸻

👉 нет общего execution loop

⸻

6. Reactivity model

React:

* reactivity = trigger re-render

⸻

Qwik:

* reactivity = direct binding update
* execution = separate system

⸻

⸻

7. Lifecycle model

React:

mount → update → unmount

⸻

Qwik:

NO lifecycle
only execution on demand

⸻

⸻

8. Hydration

React SSR:

HTML → hydration → runtime rebuild

⸻

Qwik:

HTML + QRL → no hydration → event execution

⸻

9. Compiler dependency

React:

* compiler optional

⸻

Qwik:

* compiler required

⸻

👉 потому что:

execution graph должен быть построен заранее

⸻

10. Главный разлом моделей

React = runtime-centric system
Qwik = compile-time execution system

⸻

11. Почему их нельзя “сравнивать”

Потому что:

* React оптимизирует runtime execution
* Qwik убирает необходимость runtime execution

⸻

👉 они решают разные уровни проблемы

⸻

12. Mental collapse (самое важное)

Если упростить до предела:

React:

“держи приложение живым”

⸻

Qwik:

“не держи приложение живым вообще”

⸻

13. Senior insight

Если тебя спрашивают:

“React vs Qwik?”

✔ правильный ответ:

⸻

React is a runtime-driven UI system that keeps an application continuously alive, while Qwik is a compile-time-driven system that serializes execution and only resumes it per event. They operate on fundamentally different execution paradigms.

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* это не разные реализации UI
* это разные модели существования UI
* React = runtime model
* Qwik = resumable execution model
* они несовместимы по архитектуре, не по API

⸻

🚀 Переход дальше

Следующая глава:

👉 07-qwik-architecture-summary.md

Там мы:

* соберём QRL + component$ + signals + tasks + compiler
* объединим в одну систему
* и получим полную архитектурную модель Qwik как “machine”

⸻