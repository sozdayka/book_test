Appendix B. Qwik in Real Code (Interview Examples)

«На собеседовании важно не только объяснить Qwik, но и показать, как он выглядит в реальности.»

⸻

🧭 Пролог

Большинство кандидатов:

* знают теорию Qwik
* могут объяснить QRL
* но ломаются на коде

⸻

Эта часть закрывает gap:

теория → реальный код → интервью объяснение

⸻

1. Базовый компонент

❌ React мышление:

function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}

⸻

✔ Qwik модель:

export const Counter = component$(() => {
  const count = useSignal(0);
  return (
    <button onClick$={() => count.value++}>
      {count.value}
    </button>
  );
});

⸻

🧠 Что говорить на интервью:

This is not a React component. It is a compile-time boundary that produces QRL-based execution units and DOM bindings.

⸻

2. Event handler (QRL)

const handleClick = $(() => {
  console.log("clicked");
});

⸻

🧠 Объяснение:

This function is not executed directly. It is serialized into a QRL and executed only when the event triggers resolution.

⸻

3. Signal + DOM binding

const count = useSignal(0);
return <div>{count.value}</div>;

⸻

🧠 Что происходит:

* no re-render
* direct binding to DOM node
* update is local

⸻

4. useTask$ (resumable effect)

useTask$(({ track }) => {
  track(() => count.value);
  console.log("count changed:", count.value);
});

⸻

🧠 Интервью объяснение:

This is not a lifecycle effect. It is a resumable execution node in the QRL graph that executes when dependencies are tracked or resumed.

⸻

5. Lazy-loaded handler

const loadData = $(async () => {
  const res = await fetch("/api/data");
  return res.json();
});

⸻

🧠 Что важно сказать:

This code is not part of the initial bundle. It is split into a separate chunk and loaded only when the QRL is resolved.

⸻

6. Component boundary splitting

export const App = component$(() => {
  return (
    <div>
      <Header />
      <Counter />
    </div>
  );
});

⸻

🧠 Объяснение:

component$ defines compile-time boundaries for QRL graph splitting, not runtime component instances.

⸻

7. SSR + no hydration example

Server → HTML generated
Browser → HTML rendered
No JS execution
User clicks button → QRL resolved → execution starts

⸻

🧠 Interview answer:

Qwik eliminates hydration by embedding execution metadata into HTML, allowing event-driven execution without reconstructing the app tree.

⸻

8. Complex example (real app behavior)

export const Page = component$(() => {
  const user = useSignal(null);
  useTask$(async () => {
    user.value = await fetchUser();
  });
  return (
    <div>
      {user.value?.name}
    </div>
  );
});

⸻

🧠 Что важно:

* useTask$ is resumable
* fetch runs only when needed
* no global app lifecycle
* no hydration required

⸻

9. Event → QRL flow example

<button onClick$={loadData} />

⸻

Runtime:

click
 → QRL lookup
 → chunk load
 → function execute
 → update signal
 → DOM patch

⸻

10. “Senior explanation” of any Qwik code

Если на интервью просят объяснить код:

⸻

✔ структура ответа:

1. Identify QRL boundaries
2. Identify signals
3. Identify execution triggers
4. Identify lazy loading behavior
5. Explain absence of hydration

⸻

🧠 Итог раздела

После этого раздела ты должен:

* читать Qwik code как execution graph
* видеть QRL boundaries
* понимать runtime behavior без запуска
* объяснять код как систему, а не синтаксис

⸻

🚀 Финальный результат всей Part 10

Теперь у тебя есть:

✔ Theory

* QRL
* execution model
* compiler model

✔ Runtime

* event → execution flow

✔ Interview

* 100 questions
* senior answers

✔ Practice

* real code examples

⸻

🧭 Если хочешь следующий уровень

Можно дальше:

* mock interview mode (я задаю, ты отвечаешь)
* Qwik vs React Server Components deep comparison
* “design your own frontend framework like Qwik”
* или system design frontend architecture track

Скажи 👍