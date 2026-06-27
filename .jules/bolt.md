## 2024-03-20 - React Context and Performance
**Learning:** React component re-renders can easily cascade if functions passed down are not stable. Wrap functions and values in useCallback and useMemo respectively if passed to heavily rendered child components.
**Action:** Identify a component suffering from unnecessary re-renders. Use React.memo, useCallback, and useMemo.
