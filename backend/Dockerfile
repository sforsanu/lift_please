FROM node:22-alpine

ENV NODE_ENV=production \
    PORT=3000 \
    HOST=0.0.0.0

WORKDIR /app

# Install only the backend workspace dependencies using the root lockfile.
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/package.json
COPY frontend/package.json ./frontend/package.json

RUN npm ci --workspace backend --omit=dev \
    && npm cache clean --force

COPY --chown=node:node backend ./backend

USER node

EXPOSE 3000

CMD ["npm", "run", "start", "--workspace", "backend"]
