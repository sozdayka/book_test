Глава 0. Ментальная модель Qwik

«Если ты понял эту главу — остальной Qwik становится просто деталями реализации.»

⸻

🧭 Пролог

Qwik нельзя понять через API.

И его нельзя понять через сравнение с React.

⸻

Qwik можно понять только через один сдвиг мышления:

приложение перестаёт быть процессом, который запускается целиком

⸻

1. Интуитивная ошибка (как думает 99% разработчиков)

Обычно фронтенд выглядит так:

User opens page
  ↓
JS loads
  ↓
App starts
  ↓
UI becomes interactive

⸻

Это модель:

“приложение как runtime процесс”

⸻

2. Как выглядит Qwik

Qwik ломает этот подход:

User opens page
  ↓
HTML is rendered (static)
  ↓
NO application start
  ↓
Interaction happens
  ↓
Only then code is loaded and executed

⸻

3. Ключевой сдвиг

❌ В классических SPA:

приложение живёт в браузере

⸻

✅ В Qwik:

приложение не живёт — оно “просыпается” по частям

⸻

4. Главная идея Qwik

Qwik — это система, где:

выполнение кода не существует глобально

⸻

Вместо этого есть:

* точки выполнения
* события
* сериализованные ссылки на код
* lazy resolution

⸻

5. Самая важная формула Qwik

Qwik = Execution is not started, it is resumed per event

⸻

6. Что такое “application” в Qwik

В React:

App = running tree in memory

⸻

В Qwik:

App = graph of potential executions (QRL nodes)

⸻

7. Почему это возможно

Потому что Qwik вводит 3 ключевые идеи:

⸻

1. Serialization of execution

Функции можно представить как данные:

function → QRL

⸻

2. Lazy execution

Код не выполняется:

пока не наступило событие

⸻

3. Resumability

Нет “start app”.

Есть:

resume execution at exact point

⸻

8. Самый важный mental shift

React mindset:

“UI = running program”

⸻

Qwik mindset:

“UI = dormant execution graph”

⸻

9. Что на самом деле происходит при загрузке страницы

HTML loads
  ↓
QRL metadata exists
  ↓
NO JS execution
  ↓
event happens
  ↓
QRL resolves
  ↓
chunk loads
  ↓
function executes

⸻

10. Главное отличие от всех других фреймворков

Модель	Когда запускается приложение
React	сразу
Vue	сразу
Svelte	сразу
Qwik	никогда целиком

⸻

11. Что значит “никогда целиком”

Это не метафора.

Это означает:

* нет global bootstrap
* нет hydration phase
* нет full tree initialization

⸻

12. Финальный mental model

Если упростить до одной строки:

Qwik = event-driven execution of serialized application graph

⸻

🧠 Итог главы

Если ты понял это:

* Qwik перестаёт быть “фреймворком”
* hydration перестаёт быть проблемой
* React перестаёт быть конкурентом
* становится видна архитектура

⸻

🚀 Переход к следующей главе

Теперь, когда у нас есть mental model:

👉 дальше мы разберём QRL как реальную структуру (не концепт, а формат исполнения)

⸻