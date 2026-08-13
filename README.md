# Password Validation — Vue

Vue 3 implementation of the supplied client-side validation requirements.

## Run

```bash
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

## Requirements covered

- Vue component implementation using `<script setup>`.
- Password validation updates dynamically while typing.
- Password must be at least 10 characters.
- Password must contain at least one lowercase letter.
- Password must contain at least one uppercase letter.
- Password cannot contain spaces/whitespace.
- Each unmet criterion is displayed individually.
- Exact required password error messages are used.
- `2838172` shows the three expected password criteria.
- `A2 Password` shows only `Password cannot contain spaces`.
- `ThisPa55wordIsOK` shows no password criteria.
- Blank username prevents an API request.
- Invalid password prevents an API request.
- API request occurs only after all client-side validation passes.
- Client-side validation errors are separated from API errors.
- API errors are displayed individually as list items.
- Username input has accessible name exactly `Username`.
- Password input has accessible name exactly `Password`.

## API

On valid submission the component sends:

`POST /api/login`

with:

```json
{
  "username": "example",
  "password": "ThisPa55wordIsOK"
}
```

A successful response is any HTTP 2xx response.

For API errors, the component supports:

```json
{
  "message": "Invalid credentials"
}
```

or:

```json
{
  "errors": ["Invalid credentials", "Account is locked"]
}
```

No backend is included; `/api/login` should be connected to the target API.
