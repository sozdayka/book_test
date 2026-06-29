Appendix A. 100 Qwik Interview Questions (Junior → Staff)

«Если ты можешь ответить на эти 100 вопросов — ты понимаешь Qwik как систему, а не как API.»

⸻

🟢 LEVEL 1 — Fundamentals (1–25)

⸻

1. Что такое Qwik?

Qwik — compiler-driven resumable UI framework без hydration.

⸻

2. Что такое QRL?

Сериализованная единица выполнения функции.

⸻

3. Что делает $()?

Создаёт QRL через compile-time transformation.

⸻

4. Что такое component$?

Compile-time boundary для execution graph.

⸻

5. Есть ли hydration в Qwik?

Нет.

⸻

6. Что такое signals?

Локальная реактивность без re-render.

⸻

7. Что делает useSignal?

Создаёт reactive primitive value.

⸻

8. Что делает useStore?

Reactive object state.

⸻

9. Что делает useTask$?

Resumable effect.

⸻

10. Почему Qwik быстрее React?

Нет startup + hydration cost.

⸻

11. Что такое execution graph?

Сеть QRL узлов выполнения.

⸻

12. Что делает compiler?

Строит QRL graph + chunks.

⸻

13. Что такое chunk?

Lazy-loaded JS module.

⸻

14. Что происходит при клике?

Event → QRL → load chunk → execute.

⸻

15. Есть ли VDOM в Qwik?

Нет.

⸻

16. Что заменяет lifecycle?

Execution-per-event model.

⸻

17. Почему нет mount/update?

Нет runtime component instance.

⸻

18. Что такое capture context?

Сериализованные внешние переменные.

⸻

19. Можно ли использовать Qwik без compiler?

Нет.

⸻

20. Что такое lazy loading в Qwik?

Function-level loading через QRL.

⸻

21. Что такое reactivity в Qwik?

DOM binding updates.

⸻

22. Что такое execution?

Выполнение QRL по событию.

⸻

23. Что такое resume?

Восстановление execution graph.

⸻

24. Что делает loader?

Загружает chunk и восстанавливает function.

⸻

25. Qwik = framework?

Нет, execution system.

⸻

🟡 LEVEL 2 — Intermediate (26–50)

⸻

26. Почему Qwik нужен compiler?

Чтобы построить execution graph.

⸻

27. Почему runtime не может это сделать?

Нет AST доступа.

⸻

28. Что делает component$ внутри?

Splits execution graph.

⸻

29. Что происходит без $()?

Нет QRL.

⸻

30. Почему нет re-render?

Нет component instance.

⸻

31. Что делает signal change?

DOM binding update only.

⸻

32. Чем Qwik отличается от Vue?

Нет reactive graph propagation.

⸻

33. Чем Qwik отличается от React?

Нет runtime tree.

⸻

34. Что такое event-driven execution?

Execution только по событию.

⸻

35. Почему Qwik не держит state tree?

Чтобы избежать hydration.

⸻

36. Что такое Qwik runtime?

Minimal resolver engine.

⸻

37. Что делает QRL resolver?

Находит и выполняет chunk.

⸻

38. Что такое resumability?

Продолжение execution без rebuild.

⸻

39. Почему Qwik использует metadata?

Для восстановления execution.

⸻

40. Что такое boundary?

Compile-time split point.

⸻

41. Что делает compiler с closure?

Сериализует.

⸻

42. Что такое DOM binding?

Прямая связь signal → DOM.

⸻

43. Почему нет lifecycle hooks?

Нет instance model.

⸻

44. Что такое hydration cost?

Rebuild full app tree.

⸻

45. Почему Qwik избегает hydration?

Нет runtime graph.

⸻

46. Что такое Qwik application?

Execution graph.

⸻

47. Что делает useTask$ на SSR?

Выполняется при render.

⸻

48. Что делает useTask$ после?

Resume execution.

⸻

49. Почему signals не trigger execution?

Они не связаны с QRL.

⸻

50. Qwik reactivity model?

Binding-based, not graph-based.

⸻

🔴 LEVEL 3 — Advanced (51–75)

⸻

51. Почему Qwik не использует VDOM?

Нет diff model.

⸻

52. Как обновляется UI?

Signal → DOM patch.

⸻

53. Что такое execution node?

QRL unit.

⸻

54. Что такое lazy execution?

Execution on demand.

⸻

55. Почему Qwik scales well?

No global runtime.

⸻

56. Когда Qwik хуже React?

High-frequency updates.

⸻

57. Что делает Qwik compiler AST-wise?

Builds execution graph.

⸻

58. Что такое serialization boundary?

$() marker.

⸻

59. Почему Qwik нужен chunking?

To split execution graph.

⸻

60. Что делает event listener?

Triggers QRL.

⸻

61. Что такое resume context?

State restoration point.

⸻

62. Что происходит без event?

No execution.

⸻

63. Почему Qwik stateless runtime?

No persistent app tree.

⸻

64. Что такое execution graph collapse?

Whole app = graph nodes.

⸻

65. Почему Qwik не re-renders?

No component lifecycle.

⸻

66. Что такое reactive sink?

DOM binding target.

⸻

67. Что такое reactive source?

Signal.

⸻

68. Почему Qwik compile-time heavy?

Graph generation.

⸻

69. Что такое module chunk?

Lazy execution unit.

⸻

70. Что делает loader async?

Fetches chunk.

⸻

71. Почему Qwik uses metadata?

To reconstruct execution.

⸻

72. Что такое event → execution mapping?

QRL lookup system.

⸻

73. Почему Qwik avoids global state?

No runtime tree.

⸻

74. Что такое execution isolation?

Per-event execution.

⸻

75. Почему Qwik faster cold start?

No hydration.

⸻

🔥 LEVEL 4 — Staff / Tricky (76–100)

⸻

76. Qwik = optimization?

Нет, execution model shift.

⸻

77. React can become Qwik?

Нет, different paradigm.

⸻

78. Why hydration exists?

To reconstruct runtime graph.

⸻

79. Why Qwik removes it?

Graph is serialized.

⸻

80. What is Qwik core abstraction?

QRL.

⸻

81. What is execution unit?

Function turned into QRL.

⸻

82. Why compiler required?

Runtime cannot build graph.

⸻

83. What breaks if no compiler?

No resumability.

⸻

84. What is UI in Qwik?

Execution graph.

⸻

85. What is state in Qwik?

Signals.

⸻

86. What is lifecycle in Qwik?

Does not exist.

⸻

87. What triggers execution?

Events only.

⸻

88. What triggers reactivity?

Signal updates.

⸻

89. What is boundary system?

Execution split logic.

⸻

90. What is Qwik runtime?

Resolver only.

⸻

91. What is Qwik compiler?

Graph builder.

⸻

92. Why no runtime graph?

To avoid hydration.

⸻

93. Why execution deferred?

To minimize startup cost.

⸻

94. What is Qwik mental model?

Event → QRL → execution.

⸻

95. What is React mental model?

State → render → diff.

⸻

96. Why they incompatible?

Different execution paradigms.

⸻

97. What is best use case Qwik?

Low startup cost apps.

⸻

98. Worst case Qwik?

Highly interactive apps.

⸻

99. Qwik in one sentence?

Compiler-driven resumable execution system.

⸻

100. Ultimate question:

Explain Qwik in one sentence (staff level)

Qwik is a compiler-driven system that serializes application execution into QRL units, enabling event-based lazy execution without hydration or runtime app initialization.

⸻

🧠 FINAL RESULT

Если ты знаешь эти 100 ответов:

👉 ты понимаешь Qwik на:

* architectural level ✔
* runtime level ✔
* compiler level ✔
* interview level ✔
* staff level ✔

⸻

🚀 Дальше (если хочешь)

Можно продолжить ещё глубже:

* реальные system design задачи (frontend architecture)
* Qwik vs React Server Components deep battle
* “design your own Qwik compiler”
* или mock interviews (я как интервьюер тебя гоняю)

Скажи 👍