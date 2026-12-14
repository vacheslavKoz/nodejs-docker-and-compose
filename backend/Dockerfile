# ---------- Этап 1: сборка проекта ----------
FROM node:16-alpine AS builder

WORKDIR /app

# Сначала только файлы зависимостей  это слой закэшируется
COPY package.json package-lock.json ./

# Полная установка зависимостей (включая dev  они нужны для nest build)
RUN npm ci

# Теперь копируем исходники и собираем
COPY . .
RUN npm run build

# ---------- Этап 2: запуск ----------
FROM node:16-alpine

WORKDIR /app

# Глобально ставим pm2
RUN npm install -g pm2

# Копируем только то, что нужно для запуска
COPY package.json package-lock.json ./
COPY --from=builder /app/dist ./dist
COPY ecosystem.config.js ./

# Только production-зависимости, без исходников и dev-пакетов
RUN npm ci --omit=dev

EXPOSE 4000

CMD ["pm2-runtime", "start", "ecosystem.config.js"]
