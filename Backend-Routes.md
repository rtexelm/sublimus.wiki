# Backend Routes

## HTML

- `GET /` - `#root`

## API Endpoints

### `users`

- `POST /api/users` - Sign Up

### `session`

- `POST /api/session` - Login
- `DELETE /api/session` - Logout

### `films`

- `GET /api/films` - Return films
- `GET /api/films/:id` - Return film show page

### `cart`

- `GET /api/user/cart/` - Return cart contents
- `POST /api/user/cart/` - Add item to cart
- `PATCH /api/user/cart/` - Update item in cart
- `DELETE /api/user/cart/` - Remove item from cart



