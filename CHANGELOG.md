# Historial de cambios

Todos los cambios importantes del proyecto se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[Versionado Semántico](https://semver.org/lang/es/): `MAYOR.MENOR.PARCHE`.

- **MAYOR:** cambios incompatibles en la API de la aplicación.
- **MENOR:** funcionalidades nuevas compatibles (por ejemplo, un nuevo pipeline o nuevas pruebas).
- **PARCHE:** correcciones de errores compatibles.

Cada versión tiene un tag en GitHub (`v1.0.0`, `v1.1.0`, ...) que apunta al commit con el que se entregó.

## [1.3.1] - Sustentación

### Corregido
- `POST /api/tareas` con un título de más de 200 caracteres respondía 500, porque la base de datos
  rechazaba el valor (`VARCHAR(200)`). Ahora la API lo valida y responde 400 con un mensaje claro.
- Prueba unitaria `test_crear_tarea_con_titulo_muy_largo_es_rechazada` (11 pruebas en total).

## [1.3.0] - 2026-12-06

### Añadido
- La aplicación muestra su versión en la página web y en la respuesta de `GET /health`
  (campo `version`).
- Prueba unitaria `test_health_reporta_version` (10 pruebas en total).

## [1.2.1] - 2026-12-06

### Corregido
- `DELETE /api/tareas/<id>` volvió a responder 204 al borrar una tarea existente y 404 cuando no
  existe. El error se introdujo a propósito en el commit `1ec1db6` (condición invertida) para
  demostrar que Jenkins, CircleCI y GitHub Actions lo detectan: los tres fallaron en las pruebas
  unitarias (`test_borrar_tarea`, `test_borrar_tarea_inexistente_da_404`) y no construyeron ni
  publicaron imágenes con el error.

## [1.2.0] - 2026-12-06 - Entrega 3 (Escenario 7)

### Añadido
- **CircleCI** (`.circleci/config.yml`) como primer servicio de CI en la nube, en lugar de Travis CI:
  análisis estático, pruebas unitarias con reporte en la pestaña *Tests*, build de las dos imágenes
  y prueba de comunicación app -> db.
- **GitHub Actions** reorganizado en tres jobs (`pruebas` -> `integracion` -> `publicar`) que
  publica las imágenes `todo-app` y `todo-db` en **GitHub Container Registry** (`ghcr.io`) en cada
  push a `main` y con cada tag de versión.
- Etapa **Análisis estático** con `ruff` (`ruff.toml`) en Jenkins, CircleCI y GitHub Actions.
- **Cobertura de pruebas** (`pytest-cov`): reporte en la consola y archivo `coverage.xml` archivado
  en cada build de Jenkins y como artefacto en los servicios en la nube.
- Jenkins muestra la versión del proyecto (`git describe --tags`) al inicio de cada build.
- Este `CHANGELOG.md` y los tags de versión en GitHub.

### Cambiado
- GitHub Actions usa la misma prueba de integración que Jenkins (`ci/prueba_comunicacion.py` con
  `ci/docker-compose.ci.yml`) en lugar de comandos `curl` propios.

### Corregido
- `ci/prueba_comunicacion.py`: variable `exc` asignada y nunca usada (detectado por `ruff`, regla F841).

## [1.1.0] - 2026-11-22 - Entrega 2 (Escenario 5)

### Añadido
- Servidor **Jenkins** en Docker (`jenkins/`): imagen `jenkins/jenkins:2.580.2-lts-jdk21` con el
  cliente de Docker, plugins en `plugins.txt` y configuración como código (JCasC) con el usuario
  administrador, la credencial `postgres-password` y el job `todo-docker-compose`.
- **Jenkinsfile** con las etapas Checkout, Pruebas unitarias, Build y Test de integración, y bloque
  `post`; se dispara solo con Poll SCM (`H/2 * * * *`).
- 9 **pruebas unitarias** con pytest y una base de datos simulada (`app/tests/test_app.py`).
- Prueba de integración `ci/prueba_comunicacion.py` y ajustes del compose para CI
  (`ci/docker-compose.ci.yml`).

### Corregido
- La API volvió a rechazar tareas sin título (commit `32ae031`). El error se introdujo a propósito
  en el commit `1de08d6` para demostrar que Jenkins lo detecta (build #3 en rojo, build #4 en verde).

## [1.0.0] - 2026-11-08 - Entrega 1 (Escenario 3)

### Añadido
- Aplicación web de tareas en **Flask** (contenedor `app`) con API REST y página web.
- Base de datos **PostgreSQL 16.4** (contenedor `db`) con script de inicialización.
- `docker-compose.yml` con red propia `red_todo`, volumen `datos_postgres`, healthcheck y
  `depends_on`. La app se conecta a la base de datos por el nombre del servicio `db`.
- Buenas prácticas de seguridad: `.env` fuera del repositorio, `.env.example` y `.dockerignore`.
- Pipeline de **GitHub Actions** que construye las imágenes y prueba la comunicación app -> db.
- README con arquitectura, comandos y prueba de ida y vuelta.

[1.3.1]: https://github.com/davtorres1174/todo-docker-compose/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/davtorres1174/todo-docker-compose/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/davtorres1174/todo-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/davtorres1174/todo-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/davtorres1174/todo-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/davtorres1174/todo-docker-compose/releases/tag/v1.0.0
