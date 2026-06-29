Appendix C. Deep Qwik Examples (real-world patterns)

«Qwik понимается не через определения, а через поведение кода.»

⸻

🧭 Пролог

Эта часть — не “ещё примеры”.

Это:

как Qwik ведёт себя в реальных сценариях

⸻

⸻

1. State update without re-render (самое важное)

export const Counter = component$(() => {
  const count = useSignal(0);
  return (
    <button onClick$={() => count.value++}>
      {count.value}
    </button>
  );
});

⸻

🧠 Что реально происходит:

* button НЕ привязан к re-render cycle
* count.value++ triggers binding update
* DOM patch ONLY for text node

⸻

❗ Интервью-ловушка:

“Does this re-render component?”

✔ Ответ: NO

⸻

⸻

2. Multiple signals — no graph execution

const a = useSignal(1);
const b = useSignal(2);
return <div>{a.value + b.value}</div>;

⸻

🧠 Важно:

* нет dependency graph
* нет recomputation system
* expression re-evaluated only for binding

⸻

⸻

3. Async task without lifecycle

useTask$(async () => {
  const data = await fetch("/api/user");
  console.log(data);
});

⸻

🧠 Что важно сказать:

This effect is not tied to mount lifecycle. It is a resumable execution node that can run during SSR or client resume.

⸻

⸻

4. Event-driven lazy loading

const loadUser = $(async () => {
  const res = await fetch("/api/user");
  return res.json();
});
<button onClick$={loadUser}>Load</button>

⸻

🧠 Execution flow:

click
 → resolve QRL
 → load chunk (if needed)
 → execute function
 → return data

⸻

⸻

5. Component splitting example

export const Page = component$(() => {
  return (
    <div>
      <Header />
      <Sidebar />
      <Content />
    </div>
  );
});

⸻

🧠 Compiler behaviour:

* each child can become separate QRL boundary
* lazy execution possible per component
* graph is split, not rendered

⸻

⸻

6. No hydration proof example

export const App = component$(() => {
  return <button onClick$={() => alert("hi")} />;
});

⸻

Lifecycle:

SSR → HTML rendered → browser idle
(click)
→ QRL resolved
→ handler executed

⸻

❗ Key:

* no hydration step
* no event attachment phase

⸻

⸻

7. Server + client split example

export const Page = component$(() => {
  const user = useSignal(null);
  useTask$(async () => {
    user.value = await fetchUser();
  });
  return <div>{user.value?.name}</div>;
});

⸻

🧠 What interviewer wants:

* SSR runs task
* hydration not needed
* resume possible on client

⸻

⸻

8. Capture context serialization

const id = 123;
const handler = $(() => {
  console.log(id);
});

⸻

🧠 What happens:

* id is NOT closure
* compiler extracts it
* stores in QRL metadata
* restores at execution time

⸻

⸻

9. Nested QRL execution graph

const step1 = $(async () => {
  return "A";
});
const step2 = $(async () => {
  return await step1();
});

⸻

🧠 Model:

QRL → QRL → execution chain

⸻

⸻

10. Real mental model transformation

React mind:

component = function running continuously

⸻

Qwik mind:

component = graph node definition
execution = triggered only when needed

⸻

⸻

11. Performance intuition example

React:

load page → execute everything → idle

⸻

Qwik:

load page → execute nothing → execute only interaction path

⸻

⸻

12. “Senior trick” explanation

If interviewer asks:

“Explain Qwik in terms of execution cost”

✔ Answer:

Qwik shifts execution cost from startup-time to event-time by serializing the execution graph into QRL units and resolving them lazily on demand.

⸻

⸻

🧠 Final takeaway of this section

After these examples, you should:

* see Qwik as execution system, not UI framework
* understand DOM updates without re-render
* understand QRL graph behaviour
* think in event → execution paths

⸻

🚀 Что дальше (если продолжать книгу)

Следующий логический шаг:

👉 “Real-world architecture patterns with Qwik”

* forms
* auth flows
* data fetching strategies
* caching model
* edge runtime behaviour

или

👉 “Mock interview mode (hard)”
я даю вопросы → ты отвечаешь → я режу как staff interviewer

⸻