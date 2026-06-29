Глава 1. QRL — реальная единица выполнения

«Если ты не понимаешь QRL — ты не понимаешь Qwik, даже если знаешь весь API.»

⸻

🧭 Пролог

В предыдущей главе мы сказали:

Qwik = execution graph of serialized code

⸻

Теперь вопрос:

из чего состоит этот graph?

⸻

Ответ:

из QRL (Qwik Resource Locator)

⸻

1. Ошибка восприятия QRL

❌ Новички думают:

* это ссылка на функцию
* это lazy import
* это wrapper над callback

⸻

❌ Это всё неправильно

⸻

2. Правильная модель

QRL — это:

полное описание того, как восстановить и выполнить код

⸻

3. QRL = execution descriptor

type QRL = {
  chunk: string,
  symbol: string,
  capture: Record<string, any>,
  url?: string,
  env?: string
}

⸻

4. Что это значит на практике

QRL содержит:

⸻

1. Где лежит код

chunk: "/build/chunk-abc.js"

👉 не код, а место его загрузки

⸻

2. Что именно запускать

symbol: "onClickHandler"

⸻

3. Что нужно восстановить

capture: { userId: 42 }

⸻

4. Контекст выполнения

url / route / environment

⸻

5. Ключевая идея

QRL — это не функция.

QRL — это:

инструкция по восстановлению функции в runtime

⸻

6. Сравнение с обычной функцией

JS function:

closure + runtime memory + execution context

⸻

QRL:

serialized metadata → lazy loaded → reconstructed execution

⸻

7. Самая важная разница

Function	QRL
живёт в памяти	существует как данные
выполняется напрямую	выполняется через resolver
closure всегда активен	closure восстанавливается

⸻

8. Почему QRL вообще нужен

Потому что:

Qwik не может позволить себе держать runtime graph приложения

⸻

Иначе:

* hydration cost возвращается
* startup cost растёт
* весь смысл Qwik исчезает

⸻

9. Как QRL используется в runtime

event happens
  ↓
QRL resolver triggered
  ↓
chunk downloaded
  ↓
function reconstructed
  ↓
execution happens

⸻

10. Важный момент

QRL НЕ лежит в памяти как функция.

Он:

хранится как metadata до момента выполнения

⸻

11. Где создаётся QRL

👉 на compile-time

⸻

Compiler делает:

* превращает function → QRL object
* выносит code into chunks
* определяет capture boundaries
* строит execution graph

⸻

12. Почему QRL — это core abstraction Qwik

Потому что он заменяет сразу 3 вещи:

⸻

1. Closures

JS closure → serialized capture

⸻

2. Module execution

import → lazy chunk load

⸻

3. Event handlers

onClick → QRL reference

⸻

13. Главная мысль главы

QRL — это не оптимизация.

Это:

фундаментальная замена модели “живой функции” на модель “восстанавливаемого выполнения”

⸻

14. Mental model (senior level)

Если упростить:

QRL = function turned into data + execution instructions

⸻

🧠 Итог

После этой главы ты должен видеть:

* функции как данные
* execution как восстановление
* события как triggers
* код как graph, а не runtime tree

⸻

🚀 Переход дальше

Следующая логичная глава:

👉 02-component-boundaries.md

Там мы разберём:

* component$
* execution splitting
* why Qwik components are NOT React components

⸻