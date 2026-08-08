PT server :: Uživatelé
======================

## Endpointy

### GET /users
 * Endpoint vrací všechny uživatele.
 * Parametry: žádné.

### GET /users/{username}
 * Endpoint vrací uživatele `username`.
 * Parametry: žádné.

### POST /users/{username}/auth
 * Zkontrolovat, jestli zadané heslo sedí s heslem uživatele.
 * Parametry: `{"passwordHash": "sha256hash"}`.
