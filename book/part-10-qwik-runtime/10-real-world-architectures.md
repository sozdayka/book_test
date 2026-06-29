Глава 10. Реальные архитектуры на Qwik

«Qwik понимается только тогда, когда ты видишь не API, а систему приложений.»

⸻

🧭 Пролог

До этого момента мы разбирали:

* QRL
* component$
* signals
* useTask$
* compiler model
* execution runtime

⸻

Теперь мы смотрим:

как это используется в реальных приложениях

⸻

1. 🔐 Login System (Auth Architecture)

📁 Structure

routes/
  login/
components/
  LoginForm.tsx
stores/
  auth.store.ts

⸻

🧠 Code

export default component$(() => {
  const email = useSignal("");
  const password = useSignal("");
  const login = $(async () => {
    const res = await apiLogin(email.value, password.value);
    if (res.ok) {
      authStore.user = res.user;
    }
  });
  return (
    <form onSubmit$={login}>
      <input onInput$={(e) => email.value = e.target.value} />
      <input type="password" onInput$={(e) => password.value = e.target.value} />
      <button>Login</button>
    </form>
  );
});

⸻

🧠 Архитектурный смысл

* login = QRL execution unit
* authStore = global reactive state
* UI = signal-bound view
* no re-render cycle

⸻

2. 📊 Dashboard Architecture

export default component$(() => {
  const stats = useSignal(null);
  useTask$(async () => {
    stats.value = await fetchStats();
  });
  return (
    <div>
      <StatsCard value={stats.value?.users} />
      <StatsCard value={stats.value?.revenue} />
    </div>
  );
});

⸻

🧠 Архитектура

* SSR → initial render
* useTask$ → resumable data fetch
* signals → UI binding layer

⸻

3. 🛒 E-commerce Product Page

export default component$(() => {
  const product = useSignal(null);
  useTask$(async ({ track }) => {
    track(() => route.params.id);
    product.value = await fetchProduct(route.params.id);
  });
  const addToCart = $(async () => {
    cartStore.items.push(product.value);
  });
  return (
    <div>
      <h1>{product.value?.title}</h1>
      <button onClick$={addToCart}>Add to cart</button>
    </div>
  );
});

⸻

🧠 Архитектурный смысл

* route change → QRL re-execution
* product fetch = task layer
* cart update = QRL action
* UI = signal-bound rendering

⸻

4. 🛍 Cart System (Global Store)

export const cartStore = {
  items: []
};
const addToCart = $((product) => {
  cartStore.items.push(product);
});

⸻

🧠 Архитектура

* store = shared mutable state
* no Redux-style reducers
* QRL mutation direct

⸻

5. 💳 Checkout Flow

const checkout = $(async () => {
  const session = await createCheckout(cartStore.items);
  window.location.href = session.url;
});

⸻

🧠 Архитектура

* pure execution QRL
* no UI coupling
* external redirect system

⸻

6. 👤 User Profile System

export default component$(() => {
  const user = useSignal(null);
  useTask$(async () => {
    user.value = await fetchUser();
  });
  return <div>{user.value?.name}</div>;
});

⸻

🧠 Архитектура

* SSR fetch + resume
* signal-based UI
* no lifecycle dependency

⸻

7. 🔔 Notifications System

const notifications = useStore({
  list: []
});
useTask$(async () => {
  notifications.list = await fetchNotifications();
});

⸻

🧠 Архитектура

* store aggregation model
* async hydration-less updates

⸻

8. 🔎 Search System

const query = useSignal("");
const search = $(async () => {
  return await searchAPI(query.value);
});

⸻

🧠 Архитектура

* event-driven execution
* QRL search action
* no debounce runtime needed

⸻

9. 📝 CMS / Blog System

export default component$(() => {
  const posts = useSignal([]);
  useTask$(async () => {
    posts.value = await fetchPosts();
  });
  return posts.value.map(p => <PostCard post={p} />);
});

⸻

🧠 Архитектура

* SSR-first rendering
* signal-driven list updates
* static + dynamic hybrid

⸻

10. 💬 Chat System

const messages = useStore({
  list: []
});
const send = $(async (text) => {
  await sendMessage(text);
});

⸻

🧠 Архитектура

* store = message state
* QRL = send action
* websocket layer externalized

⸻

🧠 COMMON ARCHITECTURE PATTERNS

⸻

1. Signals = UI state

local reactive value

⸻

2. Stores = shared state

global mutable state

⸻

3. useTask$ = data loading layer

SSR + resume + async fetch

⸻

4. $() = execution layer

event → QRL → execution

⸻

5. component$ = boundary layer

compile-time execution split

⸻

🚀 SENIOR TAKEAWAY

In Qwik, you don’t design UI components — you design execution boundaries, QRL actions, and signal-driven state flows.

⸻

📌 Итог главы

После этой главы у тебя есть:

* real-world app patterns
* production-like Qwik architecture
* mapping from theory → system design
* interview-ready mental model

⸻