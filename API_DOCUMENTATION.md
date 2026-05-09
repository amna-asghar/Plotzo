# API Documentation

## Auth
- `POST /api/auth/register`  
  body: `{ username, email, password, role: "buyer" | "seller" }`
- `POST /api/auth/login`
- `POST /api/auth/logout`

## Posts
- `GET /api/posts`  
  query: `city,type,property,bedroom,bathroom,minPrice,maxPrice,minArea,maxArea,furnished,sortBy`
  - sortBy: `newest | oldest | priceAsc | priceDesc`
- `GET /api/posts/:id`
- `POST /api/posts` (auth + seller only)
- `PUT /api/posts/:id` (auth + seller + listing owner only)
- `DELETE /api/posts/:id` (auth + seller + listing owner only)

## User
- `POST /api/users/save` (toggle favorite)
- `GET /api/users/profilePosts`
- `GET /api/users/notification`
- `PUT /api/users/:id`
- `DELETE /api/users/:id`

## Translation
- `POST /api/translate`  
  body: `{ text, sourceLang, targetLang }`

## AI Prediction
- `POST /api/ml/predict`  
  body: `{ bedroom, bathroom, size, latitude, longitude, type, property, city }`
- `GET /api/ml/health`

## Standard Error Shape

Most protected/validated endpoints return:

```json
{
  "message": "Human readable error",
  "code": "MACHINE_READABLE_CODE"
}
```

Common auth codes:
- `AUTH_REQUIRED`
- `INVALID_TOKEN`
- `FORBIDDEN_ROLE`
- `FORBIDDEN_OWNER`

