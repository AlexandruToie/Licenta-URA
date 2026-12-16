# Project Rules

Always follow these rules before making any changes to this Unity project:

- **Unity Version:** Unity 6 (`6000.3.8f1`)
- **Render Pipeline:** URP (Universal Render Pipeline, `17.3.0`)
- **Input System:** Both enabled — New Input System (`UnityEngine.InputSystem`) and Legacy Input Manager (`UnityEngine.Input`)
- **Language & Style:** C#. Use `[SerializeField] private` instead of `public` fields for variables exposed in the Inspector.
- **Performance:** Do not use `GetComponent`, `Find`, or memory allocations in `Update()` or `FixedUpdate()`; cache references in `Awake()`.
- **Architecture:** Keep scripts modular (Single Responsibility) and add short comments only where the logic is not obvious.
