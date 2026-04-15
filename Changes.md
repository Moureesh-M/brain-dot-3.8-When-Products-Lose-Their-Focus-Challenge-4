# Project Changes & Debugging Log

As you work through fixing the Community Tool Library, you must document your findings here. This helps track your problem-solving process.

## 1. MVP Identification
The MVP is a working shared-tool board where users can:
- View the current list of tools from the database.
- Add a new tool and have it persist in PostgreSQL via Prisma.
- Borrow or return a tool and see the availability state update correctly.

## 2. Bug Fixes
For every major bug you find, document:
- **The Symptom**: What was happening?
- **The Cause**: Why was it happening? (Point to specific files/lines)
- **The Fix**: What did you change to fix it?

### Bug 1: [Name of Bug]
- **Symptom**: The app kept refetching tools and never settled.
- **Cause**: [client/src/App.jsx](client/src/App.jsx) had a `useEffect` without a dependency array, so every render triggered another fetch.
- **Fix**: Added an empty dependency array so the initial fetch runs once on mount.

### Bug 2: [Name of Bug]
- **Symptom**: Adding a tool appeared to work, but the new tool disappeared after refresh.
- **Cause**: [server/routes/tools.js](server/routes/tools.js) returned a mock object instead of writing to Prisma.
- **Fix**: Switched the POST handler to `prisma.tool.create()`.

### Bug 3: [Name of Bug]
- **Symptom**: Borrowing or returning a tool failed with a server error.
- **Cause**: [client/src/components/ToolCard.jsx](client/src/components/ToolCard.jsx) called `/api/tool/:id`, but the server route is `/api/tools/:id`.
- **Fix**: Updated the client to call the correct endpoint.

### Bug 4: [Name of Bug]
- **Symptom**: Tool availability did not update in the UI after a borrow/return action.
- **Cause**: [client/src/components/ToolCard.jsx](client/src/components/ToolCard.jsx) built a local update object instead of using the database response, and [client/src/App.jsx](client/src/App.jsx) mutated state directly.
- **Fix**: Returned the updated Prisma record from the server and used immutable `setTools(...)` updates in the parent.

### Bug 5: [Name of Bug]
- **Symptom**: Tool cards sometimes rendered unpredictably after list updates.
- **Cause**: [client/src/components/ToolList.jsx](client/src/components/ToolList.jsx) used `tool.index` as the React key even though that property does not exist.
- **Fix**: Changed the key to `tool.id`.

## 3. Improvements
Made the state flow predictable by keeping server data as the source of truth and using immutable React updates. Also documented the actual MVP so the scope is explicit. On the server, Prisma was aligned to a compatible version and dotenv loading was added so the app can read the local database URL from `server/.env`.
