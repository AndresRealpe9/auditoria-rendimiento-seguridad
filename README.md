# Auditoría de rendimiento y seguridad de una aplicación web

## Integrantes

| Nombre | Rol |
|---|---|
| Edwin Andres Realpe | Rendimiento |
| Erwin Oswaldo Potosi | Seguridad y análisis comparativo |
| Jimmy Garzon | Documentación |

El equipo está conformado por tres aprendices que asumen conjuntamente los tres frentes de la actividad (rendimiento, seguridad y documentación) y comprenden el trabajo completo para la sustentación.

Programa: Análisis y Desarrollo de Software (ADSO) – Ficha 3229446  
Centro de formación: Centro de Teleinformática y Producción Industrial (CTPI)

## Descripción breve

Este repositorio organiza el informe técnico y las evidencias correspondientes a la evaluación previa a producción de la aplicación web **AVISENS**. La actividad contempla dos frentes ejecutados sobre entornos propios autorizados: una prueba de carga controlada con **Vegeta v12.12.0** y un análisis automatizado de seguridad con **HostedScan** (`OWASP ZAP 2.17.1`) sobre el despliegue web público autorizado de la aplicación.

## Aplicación evaluada

* **Nombre:** AVISENS (Sistema Automatizado de Gestión y Monitoreo Avícola).
* **Propósito:** Plataforma web para granjas de pollo de engorde: bitácora diaria de galpones (pesajes, consumos, mortalidad, eventos sanitarios), monitoreo ambiental con sensores IoT y cálculo de indicadores productivos (FCR y EPEF).
* **URL o entorno evaluado:**
  * **Prueba de carga (Vegeta v12.12.0):** el plan inicial previó el laboratorio local autorizado en Docker Compose (frontend web en `http://localhost:8080` y API backend NestJS 11 en `http://127.0.0.1:3000` con Prisma 7, PostgreSQL, Redis y microservicio ML en Python). La ejecución inicial documentada con Vegeta v12.12.0 se realizó sobre el servicio API local con Uvicorn/FastAPI en `http://127.0.0.1:8001` (Windows amd64).
  * **Prueba de seguridad (HostedScan):** despliegue web público autorizado de AVISENS en `https://avisens-project.vercel.app/` (requerido porque HostedScan ejecuta el análisis desde la nube y necesita un objetivo accesible desde Internet).
* **Ruta de prueba (GET sin modificar datos para Vegeta):**
  * **Planificada inicialmente para AVISENS:** `GET http://127.0.0.1:3000/health` (operación de solo lectura que verifica backend, `SELECT 1` en PostgreSQL y conexión a Redis, con `@SkipThrottle()`).
  * **Ejecutada realmente con Vegeta:** `GET http://127.0.0.1:8001/docs` (documentación HTML de la API local en Uvicorn tras validar `200 OK` con `curl -I`; la ruta de salud de ese servicio es `/salud`, pendiente de comprobación HTTP directa).
* **Alcance autorizado:** Exclusivamente los entornos propios del equipo: laboratorio local en Docker, servicio local `http://127.0.0.1:8001` en el equipo de pruebas para la línea base de Vegeta y el despliegue público autorizado `https://avisens-project.vercel.app/` para HostedScan, sin modificar código fuente y manteniendo intensidad moderada. Fuera de alcance: sitios o redes de terceros, rutas funcionales que creen, modifiquen o eliminen datos, concurrencia elevada y pruebas destructivas.

## Contenido del repositorio

* `documento/`: contiene el informe técnico consolidado en formato PDF (`informe-tecnico.pdf`).
* `evidencias/carga/`: almacena las capturas legibles de la prueba de rendimiento con Vegeta (`vegeta-preparacion-comprobacion.png` y `vegeta-resultados.png`). El archivo `vegeta-results.json` generado en consola en el equipo local de pruebas queda pendiente de adjunto independiente en esta carpeta.
* `evidencias/seguridad/`: almacena el respaldo del análisis de seguridad con HostedScan (`hostedscan-resultados.png` y `hostedscan-reporte-zap.pdf`).

## Herramientas

* **Prueba de carga:** Vegeta `v12.12.0` (`windows/amd64`, runtime `go1.22.5`, commit `03ca49e9b419c106db29d687827c4c823d8b8ece`).
* **Prueba de seguridad:** HostedScan ([https://hostedscan.com/](https://hostedscan.com/)) – plataforma en la nube con motor `OWASP ZAP 2.17.1`.

## Configuración y ejecución de la prueba de carga

| Parámetro | Configuración ejecutada (Vegeta v12.12.0) |
|---|---|
| Petición ejecutada | `GET http://127.0.0.1:8001/docs` (plan inicial AVISENS: `GET http://127.0.0.1:3000/health`) |
| Tasa objetivo (`-rate`) | `10/s` (10 solicitudes por segundo) |
| Duración (`-duration`) | `10s` (100 solicitudes esperadas) |
| Reporte | Salida estadística en consola (`vegeta report`) y exportación JSON (`vegeta-results.json`) |
| Resultado resumen | `100` solicitudes (`10,10 req/s`), `100,00 %` éxito (`200: 100`), latencia media `957,621 µs` (`0,958 ms`), `P95` `1,606 ms`, máxima `3,999 ms` |

Comandos ejecutados sobre el objetivo local en Git Bash (`MINGW64`):

```bash
echo "GET http://127.0.0.1:8001/docs" | ~/herramientas_temp/vegeta.exe attack -duration=10s -rate=10/s | ~/herramientas_temp/vegeta.exe report
echo "GET http://127.0.0.1:8001/docs" | ~/herramientas_temp/vegeta.exe attack -duration=10s -rate=10/s | ~/herramientas_temp/vegeta.exe report -type=json > vegeta-results.json
```

No se debe superar la configuración moderada acordada ni aumentar la carga para intentar saturar el servidor sin autorización y monitoreo.

## Estado del trabajo

- [x] Estructura del repositorio creada
- [x] Borrador del informe técnico actualizado con integrantes, AVISENS y herramientas elegidas (`Vegeta` + `HostedScan`)
- [x] Selección de entornos autorizados (`AVISENS` y objetivo local evaluado con Vegeta)
- [x] **Prueba de rendimiento (Vegeta v12.12.0):** ejecución inicial sobre `GET http://127.0.0.1:8001/docs`, capturas en `evidencias/carga/`, métricas e interpretación (preguntas 1–6), con trazabilidad de la diferencia frente a `http://127.0.0.1:3000/health`
- [x] **Prueba de seguridad (HostedScan):** escaneo `ZAP Passive` (OWASP ZAP 2.17.1) sobre `https://avisens-project.vercel.app/`, evidencias en `evidencias/seguridad/` (`hostedscan-resultados.png` y `hostedscan-reporte-zap.pdf`), 6 alertas documentadas (3 Medium, 1 Low, 2 Informational; 0 High/Critical) e interpretación completa (preguntas 1–5)
- [x] Análisis comparativo completado (preguntas 1–4 consolidando Vegeta + HostedScan)
- [x] Conclusiones redactadas (3 conclusiones basadas en los resultados reales)
- [x] Recomendaciones priorizadas completadas (Tabla 6)
- [x] Versión consolidada del PDF en `documento/informe-tecnico.pdf` con evidencias visuales de carga y seguridad
- [ ] Adjuntar `evidencias/carga/vegeta-results.json` desde el equipo de pruebas y verificar que el repositorio público muestre correctamente la versión final

## Pendiente para completar la entrega final

1. **Adjuntar el respaldo JSON y confirmar rutas de salud (opcional/complementario):** copiar `vegeta-results.json` a `evidencias/carga/` desde el equipo local donde se ejecutó Vegeta, registrar `curl -i http://127.0.0.1:8001/salud` y, si se requiere cobertura directa del backend NestJS de AVISENS, ejecutar también Vegeta sobre `GET http://127.0.0.1:3000/health`.
2. **Validar la entrega en GitHub:** hacer commit y push de los cambios, confirmar que el repositorio público no contenga datos sensibles y verificar la visualización de `documento/informe-tecnico.pdf` y todas las evidencias.

## Uso autorizado

Las pruebas documentadas en este repositorio deben ejecutarse únicamente sobre los entornos propios y autorizados de AVISENS y servicios locales del equipo, manteniendo una intensidad moderada y acordada. Este repositorio no contiene credenciales, tokens, archivos `.env`, datos personales ni información privada de la aplicación.
