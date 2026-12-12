<p align="right"><a href="README.md" title="View this page in English">English</a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="express-jwt-example logosu" width="160">
</p>

<h1 align="center">express-jwt-example</h1>

<p align="center">
  Express.js sunucusunda JSON Web Token (JWT) oluşturma ve doğrulama örneği.
</p>

<p align="center">
  <a href="#gereksinimler">Gereksinimler</a> ·
  <a href="#kurulum">Kurulum</a> ·
  <a href="#mimari">Mimari</a> ·
  <a href="#api">API</a> ·
  <a href="#postman-koleksiyonu">Postman koleksiyonu</a>
</p>

İki uç noktası olan küçük bir örnek uygulama: biri JWT oluşturur, diğeri doğrular. Token'lar [jose](https://github.com/panva/jose) ile, `.env` dosyasındaki gizli anahtar kullanılarak HS256 algoritmasıyla imzalanır ve iki saat sonra geçersiz olur. Sunucunun tamamı `index.js` dosyasındadır.

## Gereksinimler

| Araç | Sürüm |
|---|---|
| Node.js | 16.x |
| npm | Node.js ile birlikte gelir |

## Kurulum

1. Depoyu klonlayın ve bağımlılıkları yükleyin:

   ```bash
   git clone https://github.com/enesthedev/express-jwt-example.git
   cd express-jwt-example
   npm install
   ```

2. `.env.example` dosyasını `.env` olarak kopyalayın ve `JWT_SECRET` değişkenine herhangi bir metin verin:

   ```bash
   cp .env.example .env
   ```

3. Sunucuyu 3000 portunda başlatın:

   ```bash
   npm run dev
   ```

## Mimari

Projenin genel mimarisi:

![Genel mimari](https://user-images.githubusercontent.com/16338242/198821076-644d2ba5-f0cc-4b4e-ba00-234a1875a64e.png)

## API

İki uç nokta da `multipart/form-data` veya JSON gövde kabul eder.

| Metot | Yol | Gövde | Açıklama |
|---|---|---|---|
| `POST` | `/token` | `issuer`, `audience`, `data` (token içeriğini taşıyan JSON metni) | Yeni JWT ile birlikte `{ status, message, token }` döner |
| `POST` | `/verify` | `issuer`, `audience` | `Authorization: Bearer <token>` başlığındaki token'ı verilen issuer ve audience değerlerine göre doğrular ve `{ status, message, payload, protectedHeader }` döner |

`issuer` veya `audience` eksik olan istekler `422 Validation error` alır. Geçersiz ya da süresi dolmuş token `422 Token is invalid` döner. JSON nesnesi olmayan bir `data` değeri `422`, `Bearer` token içermeyen bir `/verify` isteği `401 Missing Bearer token` alır. XHR (tarayıcı AJAX) istekleri `405` ile reddedilir.

## Postman koleksiyonu

İki isteği denemek için bu koleksiyonu Postman'e içe aktarın.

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
