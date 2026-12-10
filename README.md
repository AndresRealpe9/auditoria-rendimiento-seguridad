# Auditoría de rendimiento y seguridad de una aplicación web

## Integrantes

| Nombre | Rol |
|---|---|
| Edwin Andres Realpe | Rendimiento y documentación |
| Erwin Oswaldo Potosi | Seguridad y análisis comparativo |

El equipo está conformado por dos aprendices que asumen conjuntamente los tres frentes de la actividad (rendimiento, seguridad y documentación) y comprenden el trabajo completo para la sustentación.

Programa: Análisis y Desarrollo de Software (ADSO) – Ficha 3229446  
Centro de formación: Centro de Teleinformática y Producción Industrial (CTPI)

## Descripción breve

Este repositorio organiza el informe técnico y las evidencias correspondientes a la evaluación de la aplicación web **AVISENS** antes de su puesta en producción. La actividad contempla dos frentes ejecutados sobre entornos propios autorizados: una prueba de carga controlada con **Vegeta** sobre el laboratorio local en Docker y un análisis automatizado de seguridad con **HostedScan** sobre el despliegue web público autorizado de la aplicación.

## Aplicación evaluada

* **Nombre:** AVISENS (Sistema Automatizado de Gestión y Monitoreo Avícola).
* **Propósito:** Plataforma web para granjas de pollo de engorde: bitácora diaria de galpones (pesajes, consumos, mortalidad, eventos sanitarios), monitoreo ambiental con sensores IoT y cálculo de indicadores productivos (FCR y EPEF).
* **URL o entorno evaluado:**
  * **Prueba de carga (Vegeta):** laboratorio local autorizado en Docker Compose: frontend web en `http://localhost:8080` (React 19 + Vite/Nginx) y API backend en `http://127.0.0.1:3000` (NestJS 11 + Prisma 7, PostgreSQL, Redis y microservicio ML en Python).
  * **Prueba de seguridad (HostedScan):** despliegue web público autorizado de AVISENS en `https://avisens-project.vercel.app/` (requerido porque HostedScan ejecuta el análisis desde la nube y necesita un objetivo accesible desde Internet).
* **Ruta de prueba (GET sin modificar datos para Vegeta):** `GET http://127.0.0.1:3000/health` (operación de solo lectura que verifica disponibilidad del backend, consulta `SELECT 1` en PostgreSQL y conexión a Redis, con `@SkipThrottle()` para evitar bloqueos del limitador global).
* **Alcance autorizado:** Exclusivamente los entornos propios del equipo: el laboratorio local de `Avisens-Project` en Docker para la prueba de carga con Vegeta y el despliegue público autorizado `https://avisens-project.vercel.app/` para el análisis web con HostedScan, sin modificar código fuente y manteniendo intensidad moderada. Fuera de alcance: sitios o redes de terceros y rutas que creen, modifiquen o eliminen datos.

## Contenido del repositorio

* `documento/`: contiene el informe técnico en formato PDF (`informe-tecnico.pdf`).
* `evidencias/carga/`: almacenará el respaldo de la prueba de rendimiento con Vegeta (`vegeta-results.json` y captura legible del reporte).
* `evidencias/seguridad/`: almacena el respaldo del análisis de seguridad con HostedScan (`hostedscan-resultados.png` y `hostedscan-reporte-zap.pdf`).

## Herramientas

* **Prueba de carga:** Vegeta (`[Pendiente: confirmar versión exacta instalada en el equipo]`).
* **Prueba de seguridad:** HostedScan ([https://hostedscan.com/](https://hostedscan.com/)) – plataforma en la nube para escaneo automatizado de seguridad web.

## Configuración prevista de la prueba de carga

| Parámetro | Configuración prevista (Vegeta) |
|---|---|
| Petición | `GET http://127.0.0.1:3000/health` |
| Tasa objetivo (`-rate`) | `10/s` (10 solicitudes por segundo) |
| Duración (`-duration`) | `10s` (100 solicitudes esperadas) |
| Reporte | Salida de texto (`vegeta report`) y JSON (`vegeta-results.json`) |

Comandos de referencia para ejecutar la prueba sobre el objetivo local autorizado:

```bash
echo "GET http://127.0.0.1:3000/health" | vegeta attack -duration=10s -rate=10/s | vegeta report
echo "GET http://127.0.0.1:3000/health" | vegeta attack -duration=10s -rate=10/s | vegeta report -type=json > evidencias/carga/vegeta-results.json
```

En PowerShell de Windows, se recomienda usar `Out-File -Encoding utf8` para evitar codificación UTF-16 en el archivo JSON:

```powershell
"GET http://127.0.0.1:3000/health" | vegeta attack -duration=10s -rate=10/s | vegeta report -type=json | Out-File -Encoding utf8 evidencias/carga/vegeta-results.json
```

No se debe superar la configuración indicada ni aumentar la carga para intentar saturar el servidor.

## Estado del trabajo

- [x] Estructura del repositorio creada
- [x] Borrador del informe técnico actualizado con integrantes, AVISENS y herramientas elegidas (`Vegeta` + `HostedScan`)
- [x] Selección de entornos autorizados (`AVISENS` local `/health` para Vegeta y `https://avisens-project.vercel.app/` para HostedScan)
- [ ] **Prueba de rendimiento (Vegeta):** ejecución, captura/reporte (`vegeta-results.json`), métricas e interpretación (preguntas 1–6)
- [x] **Prueba de seguridad (HostedScan):** escaneo `ZAP Passive` (OWASP ZAP 2.17.1) sobre `https://avisens-project.vercel.app/`, evidencias en `evidencias/seguridad/` (`hostedscan-resultados.png` y `hostedscan-reporte-zap.pdf`), 6 alertas documentadas (3 Medium, 1 Low, 2 Informational; 0 High/Critical) e interpretación completa (preguntas 1–5)
- [ ] Análisis comparativo (completar pregunta 4 con base en los resultados reales de Vegeta + HostedScan)
- [ ] Conclusiones (completar conclusiones 1 y 3 tras ejecutar Vegeta; conclusión 2 de seguridad ya redactada)
- [ ] Recomendaciones (completar Tabla 6 tras consolidar Vegeta + HostedScan)
- [ ] Versión final del PDF en `documento/` con datos institucionales de portada y captura de Vegeta
- [ ] Verificar que el repositorio público abra correctamente con la versión final

## Pendiente para completar la entrega

La prueba de seguridad con **HostedScan** ya está ejecutada y documentada en el informe. Para cerrar el repositorio quedan pendientes estos pasos:

1. **Ejecutar la prueba de carga con Vegeta (compañero):** confirmar disponibilidad de `http://127.0.0.1:3000/health`, mantener carga moderada (`-duration=10s -rate=10/s`), guardar `evidencias/carga/vegeta-results.json` y una captura legible de `vegeta report`.
2. **Completar los apartados restantes del informe técnico:** actualizar `documento/informe-tecnico.pdf` con los resultados y captura de Vegeta, la pregunta 4 del análisis comparativo, las conclusiones 1 y 3 y la Tabla 6 de recomendaciones.
3. **Validar la entrega final:** confirmar que el repositorio público en GitHub no contenga datos sensibles y muestre correctamente el PDF actualizado y todas las evidencias.

## Uso autorizado

Las pruebas documentadas en este repositorio deben ejecutarse únicamente sobre los entornos propios y autorizados de AVISENS, manteniendo una intensidad moderada y acordada. Este repositorio no contiene credenciales, tokens, archivos `.env`, datos personales ni información privada de la aplicación.
