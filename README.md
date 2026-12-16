# Práctica 1: Modelo Entidad-Relación (`practica1-bd`)

- **Alumno:** Angel Ignacio Saavedra Lopez (`@AngelSL1405`)
- **Boleta:** `2023630509`
- **Grupo:** `3CV4`
- **Carrera:** Ingeniería en Sistemas Computacionales (Plan 2020)
- **Unidad de aprendizaje:** Bases de Datos — ESCOM, Instituto Politécnico Nacional

## Índice de la práctica

| Ejercicio | Descripción | Entregable |
|---|---|---|
| **Ejercicio 1 (Parte A)** | Investigación sobre control de versiones, Git y GitHub | [`docs/git-y-docker.pdf`](docs/git-y-docker.pdf) |
| **Ejercicio 1 (Parte B)** | Repositorio, `.gitignore`, >=5 commits descriptivos, rama y Pull Request fusionado | [`evidencias/git/`](evidencias/git/) |
| **Ejercicio 2 (Parte A)** | Investigación sobre contenedores Docker y persistencia | [`docs/git-y-docker.pdf`](docs/git-y-docker.pdf) |
| **Ejercicio 2 (Parte B)** | PostgreSQL 16 en Docker con volumen `pgdata`, BD `practica1` y prueba de persistencia | [`entorno/compose.yaml`](entorno/compose.yaml) · [`evidencias/docker/`](evidencias/docker/) |
| **Ejercicio 3** | Investigación Unidad Temática I (4–6 cuartillas, formato APA 7.ª ed.) | [`docs/investigacion-bases-de-datos.pdf`](docs/investigacion-bases-de-datos.pdf) |
| **Ejercicio 4** | Estado del arte: 3 artículos científicos arbitrados con DOI y comparativa | [`docs/estado-del-arte.pdf`](docs/estado-del-arte.pdf) |
| **Ejercicio 5** | Caso de estudio (*Sistema de Citas de Recibo de Materiales*) y diagrama ER | [`docs/caso-de-estudio.pdf`](docs/caso-de-estudio.pdf) · [`modelo/diagrama-er.png`](modelo/diagrama-er.png) |

## Ejecución rápida del entorno Docker

```bash
cd entorno
docker compose up -d
docker exec -it pg-practica1 psql -U postgres -c "CREATE DATABASE practica1;"
```

## Declaración de uso de herramientas de IA
Se utilizó un asistente de inteligencia artificial (Gemini) como apoyo para la estructuración de documentos, formato APA 7.ª edición y verificación de comandos de Git y Docker; la ejecución de pruebas, capturas de evidencia y validación final fueron realizadas por el alumno.
