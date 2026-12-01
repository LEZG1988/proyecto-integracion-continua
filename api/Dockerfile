# Imagen oficial de Node con versión fija (no "latest")
FROM node:22.11.0-alpine3.20

WORKDIR /app

# Primero las dependencias, para aprovechar la caché de capas
COPY package.json ./
RUN npm install --omit=dev

COPY src ./src

ENV PORT=3000
EXPOSE 3000

# Trazabilidad: commit del que se construyó la imagen (lo pasa el pipeline)
ARG REVISION=local
LABEL org.opencontainers.image.title="proyecto-api" \
      org.opencontainers.image.source="https://github.com/LEZG1988/proyecto-integracion-continua" \
      org.opencontainers.image.revision=$REVISION

# El servidor corre con el usuario sin privilegios que trae la imagen oficial
USER node

CMD ["npm", "start"]
