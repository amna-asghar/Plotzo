# Plotzo Features

## Authentication and Roles

- Secure login/logout with httpOnly cookie token
- Role-aware user registration (`buyer` or `seller`)
- Seller-only property CRUD authorization
- Owner-only listing edit/delete authorization

## Listings

- Create, edit, delete, and browse listings
- Advanced filtering:
  - city
  - property type
  - furnished/unfurnished
  - bedrooms/bathrooms
  - min/max price
  - min/max area
  - sort by newest/oldest/price
- Favorite save/unsave support

## Communication

- Real-time buyer/seller chat with socket updates
- Message history and unread notification tracking

## AI

- AI estimated property pricing from listing attributes
- Health endpoint for predictor service monitoring

## Security and Reliability

- Helmet security headers
- API rate limiting (global/auth/AI/translate)
- Mongo sanitize + request XSS sanitization
- Centralized not-found and error middleware
- Structured authorization error responses

## UX

- Seller-aware navigation and route guards
- Unauthorized access page
- Reusable loading spinners
- Empty-state and error-state handling
- Confirmation modal for destructive delete
- Responsive cards/forms/chat layouts
