# ---------- Этап 1: сборка React-приложения ----------
FROM node:16-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---------- Этап 2: раздача через nginx ----------
FROM nginx:latest

# Конфиг nginx с исправленным роутингом
COPY nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf

# Собранный фронтенд из этапа сборки
COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
