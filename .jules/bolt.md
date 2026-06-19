## 2024-05-18 - React.memo Optimization
**Learning:** Adding `React.memo` to the `MessageBubble` component can significantly reduce re-renders when new messages are added to the list. This is a common performance bottleneck in chat applications.

**Action:** Wrap `MessageBubble` with `React.memo` and provide a custom comparison function if necessary to ensure it only updates when its specific props change.
