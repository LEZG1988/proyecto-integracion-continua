# Misma imagen base que la API, con versión fija
FROM node:22.11.0-alpine3.20

WORKDIR /pruebas
COPY comunicacion.test.js ./

# Trazabilidad: commit del que se construyó la imagen (lo pasa el pipeline)
ARG REVISION=local
LABEL org.opencontainers.image.title="proyecto-pruebas" \
      org.opencontainers.image.source="https://github.com/LEZG1988/proyecto-integracion-continua" \
      org.opencontainers.image.revision=$REVISION

USER node

# node:test viene incluido en Node.js: no hay dependencias que instalar
CMD ["node", "--test", "--test-reporter=spec", "comunicacion.test.js"]
