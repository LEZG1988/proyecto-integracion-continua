# Historial de cambios

Todos los cambios importantes del proyecto se registran en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[versionado semántico](https://semver.org/lang/es/) (MAYOR.MENOR.PARCHE):

- **MAYOR**: cambios que rompen la forma de construir o ejecutar el proyecto.
- **MENOR**: funcionalidad nueva compatible con la versión anterior.
- **PARCHE**: correcciones y documentación.

Cada versión tiene una etiqueta en GitHub (`vX.Y.Z`) sobre el commit que la cierra.

## [Sin publicar]

Sin cambios por ahora.

## [3.0.1] - 2026-12-01

### Corregido
- CircleCI ignoraba las etiquetas de versión: el push de `v3.0.0` creó un pipeline sin workflows ("Not Run"). Ahora el workflow tiene un filtro de etiquetas `v*.*.*` y, cuando corre por una etiqueta, publica además las imágenes con el número de versión (por ejemplo `lezg2026/proyecto-api:v3.0.1`).

## [3.0.0] - 2026-12-01 - Entrega 3

### Agregado
- CircleCI como segundo servicio de integración continua en la nube: construye las imágenes, levanta los contenedores, ejecuta las pruebas de integración y, en `main`, publica `proyecto-api` y `proyecto-db` en Docker Hub (`lezg2026/proyecto-*`). Las credenciales están en el contexto `docker-hub` de CircleCI (fa5a690).
- Etiqueta OCI `org.opencontainers.image.revision` con el commit completo en las imágenes de `api`, `db` y `pruebas` (1d67a81).
- Este CHANGELOG y las etiquetas de versión en GitHub.

### Cambiado
- **Incompatible:** las imágenes ahora se llaman `<prefijo>-<servicio>:<etiqueta>`. En local: `proyecto-api:local`; en Jenkins: `proyecto-ci-api:<build>-<commit>`; en GitHub Actions: `proyecto-gha-api:<ejecución>-<commit>` (1d67a81).
- Jenkins etiqueta las imágenes con el número de build y el commit, según la retroalimentación de la Entrega 2 (8a01107).
- GitHub Actions ejecuta las mismas pruebas de integración que Jenkins (`docker compose run --rm pruebas`) en lugar de comandos `curl` sueltos, y etiqueta las imágenes (9ba4d1f).

### Seguridad
- La API y las pruebas se ejecutan con el usuario sin privilegios `node` en lugar de `root` (1d67a81).

## [2.0.0] - 2026-11-18 - Entrega 2

### Agregado
- Servidor Jenkins en contenedor (`jenkins/jenkins:2.580.2-lts-jdk21`) con Docker CLI y Compose, plugins con versión fija y configuración como código (`casc.yaml`): usuario administrador, credencial `postgres-credenciales` y job con Poll SCM (04e64ee).
- `Jenkinsfile` con las etapas Checkout, Build, Deploy y Test y un bloque `post` (12d80c2).
- Pruebas de integración con `node:test` que llaman a la API por el nombre del servicio y fallan si la API no llega a `db` (43f9c54).
- Healthcheck de la API (43f9c54).

### Cambiado
- **Incompatible:** la base de datos pasa a construirse con su propio `db/Dockerfile` que incluye `init.sql`; ya no se monta el archivo desde el equipo (43f9c54).
- El nombre de la red se puede configurar con `RED_NOMBRE` (43f9c54).
- README con la sección de Jenkins, el pipeline y las pruebas (0e280c8).

### Corregido
- `DB_HOST` volvió a ser `db` (1cd9074) después de la prueba de fallo intencional con `localhost` (b31991a), que puso en rojo el build #3 de Jenkins y la ejecución #5 de GitHub Actions.

## [1.1.2] - 2026-11-07 - Cierre de la Entrega 1

### Cambiado
- README con el paso a paso de cada comando y la salida esperada en imágenes (1dd3f05).

## [1.1.1] - 2026-11-05

### Corregido
- `actions/checkout` actualizado de v4 a v7 para usar Node.js 24 y eliminar el aviso de obsolescencia de Node.js 20 (b229155).

## [1.1.0] - 2026-11-05

### Agregado
- Flujo de GitHub Actions que construye las imágenes, levanta los contenedores y prueba la ida y vuelta en cada push y pull request (f4cf9fa).

## [1.0.0] - 2026-11-05

### Agregado
- API de tareas en Node.js con Express y conexión a PostgreSQL (f1f30ec).
- Dockerfile de la API con imagen base oficial de versión fija (ad077c3).
- Script de inicialización de la base de datos (1a421c2).
- Docker Compose con los dos servicios, red propia, volumen, variables y `depends_on` (6a99d84).
- `.gitignore` y `.env.example`; las contraseñas viven en `.env`, que no se sube (6d6e9b3).

[Sin publicar]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v3.0.1...HEAD
[3.0.1]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v1.1.2...v2.0.0
[1.1.2]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/LEZG1988/proyecto-integracion-continua/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/LEZG1988/proyecto-integracion-continua/releases/tag/v1.0.0
