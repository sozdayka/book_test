Глава 5. $() — граница сериализации выполнения

«$ — это не синтаксис. Это сигнал компилятору: “эта функция перестаёт быть функцией”.»

⸻

🧭 Пролог

В обычном JavaScript функция — это runtime сущность:

const fn = () => console.log("hi");

⸻

Она:

* живёт в памяти
* исполняется напрямую
* содержит closure
* не сериализуется

⸻

В Qwik всё иначе.

⸻

1. Главная ошибка понимания

❌ Новички думают:

* $() = lazy wrapper
* $() = optimization
* $() = async import helper

⸻

❌ Это неправильно

⸻

2. Правильная модель

$() = compile-time boundary marker for QRL creation

⸻

Он не работает в runtime как функция.

Он работает в build-time.

⸻

3. Что реально делает $()

const handler = $(() => {
  console.log("click");
});

⸻

На compile-time:

Qwik:

* вырезает функцию из runtime graph
* превращает её в QRL
* создаёт chunk boundary
* сериализует capture context

⸻

4. Что становится результатом

QRL = {
  chunk: "handler.js",
  symbol: "handler",
  capture: {...}
}

⸻

👉 функция исчезает как runtime объект

⸻

5. Почему $() критичен

Без $:

* функция остаётся JS closure
* её нельзя сериализовать
* Qwik теряет resumability

⸻

👉 значит рушится вся архитектура

⸻

6. Mental model

$() = instruction to compiler:
"this is a resumable execution unit"

⸻

7. React vs Qwik

React:

function = runtime object

⸻

Qwik:

function = compile-time artifact → QRL

⸻

8. Что происходит с closure

Обычный JS:

const x = 10;
const fn = () => console.log(x);

⸻

Qwik:

x is extracted into capture context
→ serialized separately
→ restored at execution time

⸻

👉 closure НЕ существует в привычном виде

⸻

9. Почему это важно

Потому что:

Qwik должен уметь передавать поведение через границу server → client

⸻

А JS closures:

* не сериализуются
* не переносятся
* завязаны на runtime memory

⸻

10. $ = execution split point

App
 ├── $() → QRL boundary
 ├── $() → QRL boundary
 └── $() → QRL boundary

⸻

👉 это формирует execution graph

⸻

11. Самая важная идея главы

$() — это не API.

Это:

контракт между developer code и compiler

⸻

12. Что ломается без $

Если убрать $:

* нет QRL
* нет chunk splitting
* нет lazy execution
* нет resumability

⸻

👉 Qwik превращается в обычный SPA

⸻

🧠 Итог главы

После этой главы ты должен понимать:

* $() = compile-time boundary
* он создаёт QRL
* он ломает runtime function model
* он делает possible resumability

⸻

🚀 Переход дальше

Теперь у нас завершён core theory layer.

Следующий шаг:

👉 перейти в runtime model Qwik

(part-10-qwik-runtime/01-execution-trace.md)

Там мы разберём:

* что происходит в браузере пошагово
* event → QRL → loader → execution
* где живут signals
* как DOM реально обновляется

⸻