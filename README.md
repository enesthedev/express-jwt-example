<p align="right"><a href="README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle"><img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico" alt="Türkçe"></a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="express-jwt-example logo" width="160">
</p>

<h1 align="center">express-jwt-example</h1>

<p align="center">
  JSON Web Token (JWT) signing and verification in an Express.js server.
</p>

<p align="center">
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#api">API</a> ·
  <a href="#postman-collection">Postman collection</a>
</p>

A small example app with two endpoints: one creates a JWT, the other verifies it. Tokens are signed with HS256 using [jose](https://github.com/panva/jose) and a secret from `.env`, and expire after two hours. The whole server is in `index.js`.

## Requirements

| Tool | Version |
|---|---|
| Node.js | 16.x |
| npm | comes with Node.js |

## Getting started

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/enesthedev/express-jwt-example.git
   cd express-jwt-example
   npm install
   ```

2. Copy `.env.example` to `.env` and set `JWT_SECRET` to any string:

   ```bash
   cp .env.example .env
   ```

3. Start the server on port 3000:

   ```bash
   npm run dev
   ```

## Architecture

The high-level architecture of the project:

![High-level architecture](https://user-images.githubusercontent.com/16338242/198821076-644d2ba5-f0cc-4b4e-ba00-234a1875a64e.png)

## API

Both endpoints accept `multipart/form-data` or JSON bodies.

| Method | Path | Body | Description |
|---|---|---|---|
| `POST` | `/token` | `issuer`, `audience`, `data` (JSON string with the token claims) | Returns `{ status, message, token }` with a new JWT |
| `POST` | `/verify` | `issuer`, `audience` | Verifies the token from the `Authorization: Bearer <token>` header against the given issuer and audience, and returns `{ status, message, payload, protectedHeader }` |

A request without `issuer` or `audience` gets `422 Validation error`. An invalid or expired token gets `422 Token is invalid`. A `data` value that is not a JSON object gets `422`, and a `/verify` request without a `Bearer` token gets `401 Missing Bearer token`. XHR (browser AJAX) requests are rejected with `405`.

## Postman collection

Import this collection into Postman to try both requests.

```json
{
  "info": {
    "_postman_id": "261e620b-cffd-470a-bd67-04840f619d5d",
    "name": "express-jwt-example",
    "schema": "https://schema.getpostman.com/json/collection/v2.0.0/collection.json"
  },
  "item": [
    {
      "name": "Generate token",
      "id": "396476b9-3ce6-4487-a2fe-7be0cb11551f",
      "request": {
        "method": "POST",
        "header": [],
        "body": {
          "mode": "formdata",
          "formdata": [
            {
              "key": "issuer",
              "value": "1",
              "type": "text"
            },
            {
              "key": "audience",
              "value": "public",
              "type": "text"
            },
            {
              "key": "data",
              "value": "{\"id\": \"2\"}",
              "type": "text"
            }
          ]
        },
        "url": "127.0.0.1:3000/token"
      },
      "response": []
    },
    {
      "name": "Verify token",
      "id": "74c750cf-0c23-47f4-bff9-2592d95406fb",
      "request": {
        "auth": {
          "type": "bearer",
          "bearer": {
            "token": "eyJhbGciOiJIUzI1NiJ9.eyJpZCI6IjIiLCJpYXQiOjE2NjI5MTA4MjYsImlzcyI6IjEiLCJhdWQiOiJwdWJsaWMiLCJleHAiOjE2NjI5MTgwMjZ9.hpG2XFXxp4wlg0MuGWAZde_yjBJfm_0Q_Eu0bukQWDs"
          }
        },
        "method": "POST",
        "header": [],
        "body": {
          "mode": "formdata",
          "formdata": [
            {
              "key": "issuer",
              "value": "1",
              "type": "text"
            },
            {
              "key": "audience",
              "value": "public",
              "type": "text"
            }
          ]
        },
        "url": "127.0.0.1:3000/verify"
      },
      "response": []
    }
  ]
}
```
