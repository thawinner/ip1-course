# Week 6: Explain it

## 1. Is DELETE still idempotent if the second call returns 404?

Yes. Idempotent means sending the same request many times gives the same result on the server as sending it once. After the first DELETE, event 2 is gone, and the second DELETE does not change that. Only the status code is different.

## 2. Which program blocks the response when CORS is not configured, and why can curl read it?

The browser blocks it, not the API. The API still answers, but the browser does not give the answer to the page because the CORS header is missing. curl is not a browser, so it does not check CORS.

## 3. Who creates EventsService, when, and how many are created?

Nest creates it with dependency injection when the app starts. It is listed in the providers of EventsModule, and the controller asks for it in its constructor. Only one is created, and everyone who needs it gets the same one.

## 4. A client sends `"booked": 50`. Which line refuses it, and what would happen without it?

`forbidNonWhitelisted: true` in `src/setup.ts` refuses it with 400, because `booked` is not in the DTO. Without it, `whitelist: true` would quietly remove `booked`, so the event would be saved with `booked: 0` and the client would not know.

## 5. Why is the "not enough seats" rule in BookingsService and not in the controller or only in the Vue form?

Anyone can skip the Vue form and send a request with curl, so the server must check. The controller only connects URLs to the service, and rules belong in the service. The service also owns the data, so it can check the seats and update them in one step.
