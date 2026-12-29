# Week 11 Answers

## 1. 401 and 403

`POST /events` without a token returns **401**. `POST /events` with Dara's token returns **403**, because Dara is a student. 401 means the API does not know who you are, so you must log in. 403 means it knows who you are, but you are not allowed to do this.

## 2. The database leaks

The attacker only gets the hash, and login needs the real password. A hash cannot be turned back into the password, and argon2 is slow, so guessing many passwords takes a long time. SHA-256 is very fast, so guessing would be much easier. Without a salt, the same password always gives the same hash, so the attacker could also use a ready-made table of common passwords.

## 3. A student edits the role in the token

This line in `api/src/auth/jwt-auth.guard.ts` refuses it: `payload = await this.jwt.verifyAsync<JwtPayload>(token);`. The signature was made from the original payload with `JWT_SECRET`. After the edit, the signature no longer matches, and the student cannot make a new one without the secret. `verifyAsync` throws an error, so the API returns 401.

## 4. Why the API must check the role again

The router guard runs in the browser, so the user can change it or skip it. A student can send `POST /events` straight to the API with a tool like curl, without using the Vue app. The Vue guard only decides what the page shows. The API check is the real security.

## 5. The token in localStorage

In an XSS attack, bad JavaScript runs on our page, so it can read the token from `localStorage` and send it to the attacker. The attacker can then act as the user until the token expires (1 hour). JavaScript cannot read an httpOnly cookie, so the token could not be stolen this way. But the bad script could still send requests from the open page, and cookies also need protection against CSRF.
