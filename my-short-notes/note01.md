
---

## 🔐 About the JWT token

* The backend needs a secret key (`JWT_SECRET`) just to **sign and verify** JWT tokens.
* You **generate it yourself** — it can be any long random string.
* It’s **not something you “get” from anywhere**; you just **set it in an environment variable**.

Example:

```
JWT_SECRET: my-super-long-random-secret-key-12345
```

---

## ⚙️ `docker-compose.yml`

* `frontend` gets `BACKEND_DNS` and `BACKEND_PORT` as environment variables
* `backend` gets the DB credentials and `JWT_SECRET`
* all services are on the same default network, so DNS resolution works (service name)

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: todoapp
      MYSQL_USER: todouser
      MYSQL_PASSWORD: todopassword
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      timeout: 20s
      retries: 10

  backend:
    build: ./backend
    environment:
      DB_HOST: mysql
      DB_USER: todouser
      DB_PASSWORD: todopassword
      DB_NAME: todoapp
      JWT_SECRET: my-super-long-random-secret-key-12345
    ports:
      - "3000:3000"
    depends_on:
      mysql:
        condition: service_healthy
    volumes:
      - ./backend:/app
      - /app/node_modules

  frontend:
    build: ./frontend
    environment:
      BACKEND_DNS: backend
      BACKEND_PORT: 3000
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

---

## ⚡ How it works

* When `frontend` starts, the `ENTRYPOINT` runs:

  ```sh
  sed -i \
      -e 's/BACKEND_DNS/${BACKEND_DNS}/g' \
      -e 's/BACKEND_PORT/${BACKEND_PORT}/g' \
      /etc/nginx/nginx.conf
  ```
* It replaces placeholders with:

  * `backend` (service DNS name inside Docker network)
  * `3000`
* So Nginx ends up proxying `/api/` requests to `http://backend:3000/`.

---

