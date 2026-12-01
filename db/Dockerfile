# Imagen oficial de PostgreSQL con versión fija (no "latest")
FROM postgres:16.4-alpine

# El script se ejecuta solo la primera vez que se crea el volumen de datos
COPY init.sql /docker-entrypoint-initdb.d/init.sql

EXPOSE 5432

# Trazabilidad: commit del que se construyó la imagen (lo pasa el pipeline)
ARG REVISION=local
LABEL org.opencontainers.image.title="proyecto-db" \
      org.opencontainers.image.source="https://github.com/LEZG1988/proyecto-integracion-continua" \
      org.opencontainers.image.revision=$REVISION
