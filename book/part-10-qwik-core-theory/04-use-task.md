Глава 4. useTask$ — эффекты без lifecycle

«В Qwik нет жизненного цикла компонента. Есть возобновляемое выполнение.»

⸻

🧭 Пролог

В React эффекты существуют внутри модели:

mount → update → unmount

⸻

В Qwik этой модели нет как runtime концепции.

⸻

1. Главная ошибка понимания

❌ Новички думают:

* useTask$ = useEffect
* выполняется после render
* зависит от deps array

⸻

❌ Это неправильно

⸻

2. Правильная модель

useTask$ = resumable execution block

⸻

Он не “привязан к компоненту”.

Он привязан к:

execution graph + signal dependencies + resume context

⸻

3. Когда выполняется useTask$

useTask$ может выполниться:

* на server render (SSR)
* при hydration-less resume
* при signal change
* при повторной активации execution graph

⸻

👉 нет единого lifecycle trigger

⸻

4. React vs Qwik модель

React:

component mounts → effect runs → re-runs on deps

⸻

Qwik:

execution context resumes → task executes if dependencies valid

⸻

5. Что такое “task” в Qwik

useTask$(() => {
  console.log(count.value);
});

⸻

Task =

function, которая становится частью resumable execution graph

⸻

6. Ключевое отличие

React effect:

* живёт внутри component instance
* привязан к lifecycle
* re-runs при re-render

⸻

Qwik task:

* не привязан к instance
* может быть сериализован
* может быть восстановлен
* выполняется при resume или dependency trigger

⸻

7. SSR + resume модель

Вот где Qwik ломает привычную модель:

⸻

Server renders HTML + QRL state

⸻

Browser loads static HTML
(no JS execution)

⸻

User event OR resume point
→ useTask$ executes

⸻

👉 эффект “просыпается”, а не “живёт”

⸻

8. Почему это возможно

Потому что:

* execution graph сериализован (QRL)
* component boundaries уже определены
* нет runtime tree lifecycle

⸻

9. Mental model

useTask$ = delayed execution node in QRL graph

⸻

10. Самая важная идея главы

useTask$ — это не effect.

Это:

возобновляемая единица исполнения внутри графа Qwik

⸻

11. Где React и Qwik расходятся окончательно

React:

UI = runtime instance + lifecycle + effects

⸻

Qwik:

UI = execution graph + resume points + event triggers

⸻

12. Senior insight

useTask$:

* НЕ часть component lifecycle
* НЕ effect loop
* НЕ dependency tracker как React

⸻

👉 это часть execution graph runtime resume system

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* нет lifecycle как в React
* нет mount/update/unmount модели
* useTask$ = resumable execution node
* эффекты могут выполняться “вне компонента”

⸻

🚀 Переход дальше

Следующая глава:

👉 05-dollar-sign.md

Там мы разберём:

* $() как boundary marker
* почему это не wrapper
* как compiler превращает функции в QRL
* почему без $ Qwik перестаёт быть Qwik

⸻