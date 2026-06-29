File: book/part-08-ui/10-what-is-resumability.md

Глава 81. Что такое Resumability?

«Если Hydration пытается восстановить приложение, то Resumability пытается его не прерывать.»

⸻

Пролог

В предыдущей главе мы пришли к ключевой развилке:

* Hydration = восстановление UI после разрыва выполнения
* альтернатива = не восстанавливать, а продолжить выполнение

Теперь нужно понять, что это означает на практике.

⸻

Проблема Hydration

SSR работает так:

Server:
execute application
  ↓
produce HTML
  ↓
destroy execution state

⸻

Client:

HTML
  ↓
rebuild everything
  ↓
restore execution model
  ↓
become interactive

⸻

Мы видим разрыв:

выполнение уничтожается и создаётся заново

⸻

Идея Resumability

Теперь представим другое поведение:

Server:
execute application
  ↓
pause execution at boundaries
  ↓
serialize continuation points

⸻

Client:

HTML
  ↓
resume execution when needed

⸻

Важное отличие

Hydration

“мы потеряли выполнение и теперь восстанавливаем его”

⸻

Resumability

“мы никогда его не теряли — мы просто его приостановили”

⸻

Что значит “приостановить выполнение”?

Это не про стек вызовов.

И не про живую память.

Это про:

* точки входа
* сериализуемые ссылки
* состояние, достаточное для продолжения

⸻

Пример

<button onClick$={buyTicket$}>
    Buy Ticket
</button>

⸻

В Hydration мире

* функция существует в памяти только после загрузки JS
* нужно восстановить всю модель

⸻

В Resumability мире

* функция уже описана как QRL
* система знает, где её найти
* выполнение начинается только при событии

⸻

Ключевой сдвиг

Hydration:

rebuild execution model

Resumability:

reuse existing execution definition

⸻

Архитектурный принцип №44

Resumability — это модель, в которой выполнение не пересоздаётся, а продолжается из заранее сохранённых точек.

⸻

Почему это возможно только в вебе сейчас?

Потому что появились:

* ES Modules
* dynamic import
* static bundling graphs
* SSR как стандарт
* event-driven UI

⸻

Без этого:

невозможно определить “точки продолжения”

⸻

Где здесь QRL?

QRL — это не просто ссылка на функцию.

Это:

точка продолжения выполнения

⸻

QRL = serialized continuation pointer

⸻

Разница с обычной ссылкой

Обычная ссылка	QRL
указывает на функцию	указывает на точку выполнения
требует загрузки всего runtime	загружается по требованию
не содержит контекста	содержит достаточно данных для восстановления

⸻

Главная мысль

Resumability не конкурирует с Hydration.

Он решает:

проблему разрыва выполнения

⸻

Сравнение моделей

Hydration

execution → destroy → rebuild

⸻

Resumability

execution → pause → resume

⸻

Что должен запомнить инженер

✓ Hydration восстанавливает execution
✓ Resumability продолжает execution
✓ разница — в наличии разрыва
✓ QRL = точка продолжения
✓ UI становится событийно-активируемым

⸻

Цена решения

Hydration

* rebuild cost
* full JS execution
* duplicated work

⸻

Resumability

* сложный compile-time analysis
* строгая структура приложения
* необходимость serializable boundaries

⸻

Что дальше?

Теперь у нас есть вся основа:

* runtime model
* UI model
* hydration
* signals
* reactive systems
* QRL
* resumability

Следующий шаг — финальный:

как Qwik собирает всё это в единую архитектуру без Hydration как обязательного шага

И это будет последняя большая глава этой части.