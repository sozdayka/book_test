Глава 2. Component$ и границы исполнения

«В Qwik компонент — это не единица UI. Это граница разреза выполнения.»

⸻

🧭 Пролог

В React:

компонент = runtime функция, которая рендерит UI

⸻

В Qwik:

компонент = место, где компилятор разрезает execution graph

⸻

1. Главная ошибка понимания

❌ Новички думают:

* component$ = React component
* это UI блок
* это просто функция

⸻

❌ Это неправильно

⸻

2. Правильная модель

component$ = compile-time boundary marker

⸻

Это не runtime сущность.

Это:

инструкция для компилятора

⸻

3. Что реально делает component$

export const Counter = component$(() => {
  const count = useSignal(0);
  return <button onClick$={() => count.value++} />;
});

⸻

На compile-time:

Qwik делает:

* разбивает функцию на chunks
* выделяет QRL boundaries
* выносит closures
* строит dependency graph

⸻

4. Ключевая идея

component$ не создаёт компонент

Он создаёт:

границу резюмируемого исполнения

⸻

5. Почему вообще нужны границы

Потому что Qwik не может хранить:

* full runtime tree
* full closures graph
* full execution context

⸻

Поэтому он:

разрезает приложение на маленькие execution units

⸻

6. Execution boundary модель

App
 ├── component$
 │     ├── QRL
 │     ├── QRL
 │     └── QRL
 ├── component$
 │     ├── QRL
 │     └── QRL

⸻

👉 компонент = контейнер QRL-границ

⸻

7. Почему это важно

Без component$:

* нет splitting
* нет resumability
* нет lazy execution graph

⸻

8. React vs Qwik

React:

Component = runtime function

* выполняется при render
* живёт в памяти
* пересчитывается

⸻

Qwik:

Component = compile-time split point

* не живёт в runtime
* не хранит execution
* только определяет границы

⸻

9. Самая важная мысль

component$ — это не “единица UI”

⸻

Это:

точка, где приложение перестаёт быть монолитом и становится графом execution units

⸻

10. Что происходит без component$

Если убрать component$:

* compiler не может split execution
* QRL graph становится плоским
* resumability ломается

⸻

👉 Qwik просто перестаёт быть Qwik

⸻

11. Mental model (senior)

component$ = instruction to compiler:
"cut execution graph here"

⸻

12. Где живёт “компонент” в Qwik

Ответ:

компонента как runtime сущности не существует

⸻

Есть только:

* HTML representation
* QRL graph
* execution boundaries

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* component$ ≠ React component
* это compile-time boundary
* он определяет разрез execution graph
* он критичен для resumability

⸻

🚀 Переход дальше

Следующая глава:

👉 03-signals.md

Там будет:

* useSignal
* useStore
* почему Qwik не делает React-like re-render
* как DOM обновляется без tree reconciliation

⸻