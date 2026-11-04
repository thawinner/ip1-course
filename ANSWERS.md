# Week 5

## 1. Refreshing on /events/2
The Vite dev server answered the request: it sends back index.html for any page path, and Vue Router then shows the right page. In production, the server must do the same (return index.html for any path that is not a real file), otherwise a refresh gives a 404.

## 2. Can a student still create an event?
Yes. The guard only blocks the page in the browser, so a student can still send `POST /events` with curl, or just switch the role in the header. Only the server can stop them, by checking who sends the request and refusing students (403).

## 3. watch with immediate: true instead of onMounted
Going from /events/2 to /events/3 reuses the same component, so onMounted does not run again and the page keeps showing event 2. The watch runs every time the id changes, and immediate: true makes it also run the first time.

## 4. storeToRefs(store) instead of const { events } = store
Destructuring the store copies the current values (an empty array), so the page loses its link to the store and never updates. storeToRefs gives refs that stay connected to the store, so the page updates when the events arrive.

## 5. POST succeeds but PATCH fails
The booking is saved but the event's booked count is not updated, so the app shows seats that are already taken and can overbook. The server could avoid this by doing both steps in one request, inside a database transaction, so either both happen or neither does.
