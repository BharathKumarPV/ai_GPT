## 2024-05-18 - Avoiding O(N) Re-renders in Message Streaming
**Learning:** During message streaming where an array of messages is updated repeatedly, rendering components inside a map without memoization can cause an O(N) re-render bottleneck.
**Action:** Use `React.memo` with a custom `areEqual` function for the message component to prevent unnecessary re-renders. When dealing with memoized components that accept callback functions (e.g., `onModify`), ensure that parent components don't create stale closures by tracking dynamically changing state (like the `messages` array) using `useRef`.
