All HTTP APIs require Basic Auth headers except where otherwise specified. HTTP APIs that require authorization will respond with a 401 status code if auth headers are not present, or a 403 status code if headers are present but invalid.

## User APIs

### GET /login

### POST /users
* Does not require authorization

### GET /users

### GET /users/{id}

### PUT /users/{id}

## Post APIs

### POST /posts

### PUT /posts

### GET /posts

### GET /posts/{id}

### DELETE /posts/{id}

## Like APIs

### POST /likes

### PUT /likes

### GET /likes

### GET /likes/{id}

### DELETE /likes/{id}