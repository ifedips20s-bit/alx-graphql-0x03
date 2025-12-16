# Rick and Morty GraphQL App — ErrorBoundary Implementation

This project demonstrates how to implement a **React Error Boundary** in a Next.js application using TypeScript. The `ErrorBoundary` component catches runtime JavaScript errors in its child component tree and provides a fallback UI with error recovery.

---

## Objective
Implement an `ErrorBoundary` class component in TypeScript that can:

- Catch JavaScript errors in child components
- Display a fallback UI when errors occur
- Allow users to retry by resetting the error state

---

## Implementation Instructions

### 1. Duplicate Previous Project
```bash
cp -r ../alx-graphql-0x02 ../alx-graphql-0x03
cd ../alx-graphql-0x03/alx-rick-and-morty-app
