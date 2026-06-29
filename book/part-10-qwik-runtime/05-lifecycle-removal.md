Глава 5. Почему в Qwik нет lifecycle

«Lifecycle исчезает там, где нет непрерывно живущего компонента.»

⸻

🧭 Пролог

В React вся модель построена вокруг жизненного цикла:

mount → render → update → unmount

⸻

Эта модель кажется естественной, потому что:

компонент живёт в runtime

⸻

Qwik разрушает это предположение.

⸻

1. Главная ошибка мышления

❌ В React:

* компонент = живой объект
* есть начало жизни
* есть обновления
* есть завершение

⸻

❌ Это не существует в Qwik

⸻

2. Qwik не имеет “живого компонента”

В Qwik:

компонент не существует в runtime как instance

⸻

Есть только:

* HTML
* QRL graph
* event triggers

⸻

3. Поэтому lifecycle невозможен

Lifecycle требует:

* persistent runtime object
* stateful instance
* continuous execution context

⸻

👉 всего этого нет в Qwik

⸻

4. Что есть вместо lifecycle

Qwik заменяет lifecycle на:

👉 execution resume model

⸻

event → QRL resolve → execution → stop

⸻

Нет:

* mount
* update
* unmount

⸻

Есть только:

момент выполнения

⸻

5. React vs Qwik

React:

component exists continuously
→ lifecycle hooks attached to instance

⸻

Qwik:

component does not exist
→ only execution when needed

⸻

6. Почему lifecycle исчезает

Потому что Qwik:

* не хранит component instance
* не держит runtime tree
* не делает hydration graph rebuild

⸻

👉 нет объекта, у которого есть “жизнь”

⸻

7. Что заменяет lifecycle hooks

React:

* useEffect
* useLayoutEffect
* mount/update/unmount phases

⸻

Qwik:

* useTask$ (resumable execution)
* useVisibleTask$ (event-driven execution)
* QRL-triggered execution

⸻

👉 всё становится event-based

⸻

8. Mental model

Lifecycle = illusion of continuous runtime

⸻

Qwik говорит:

continuous runtime не существует

⸻

9. Execution model вместо lifecycle

1. event happens
2. QRL resolved
3. function executes
4. stops immediately

⸻

👉 нет состояния “жизни компонента”

⸻

10. Самая важная идея главы

Lifecycle исчезает, потому что:

нет объекта, который мог бы жить

⸻

11. Senior insight

Если тебя спрашивают:

“How does lifecycle work in Qwik?”

✔ правильный ответ:

⸻

Qwik does not implement lifecycle because components do not exist as runtime instances. Instead, execution is triggered per-event via QRL resolution, and effects are resumable execution units rather than lifecycle hooks.

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* lifecycle = React-specific abstraction
* Qwik = stateless component model in runtime
* execution happens per event
* no mount/update/unmount phases
* hooks replaced by resumable execution units

⸻

🚀 Переход дальше

Следующая глава:

👉 06-qwik-vs-react-model-collapse.md

Там мы соберём всё вместе:

* execution model
* reactivity model
* lifecycle absence
* compiler role

и покажем:

почему Qwik и React — это несовместимые архитектурные парадигмы

⸻