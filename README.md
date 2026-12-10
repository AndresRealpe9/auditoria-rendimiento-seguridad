# Auditoría de rendimiento y seguridad de una aplicación web

## Integrantes

| Nombre | Rol |
|---|---|
| [Nombre del aprendiz 1] | Rendimiento |
| [Nombre del aprendiz 2] | Seguridad |
| [Nombre del aprendiz 3] | Análisis y documentación |

Programa: [Nombre del programa] – Ficha [número]

## Descripción breve

Este repositorio organiza el informe técnico y las evidencias correspondientes a la evaluación de una aplicación web antes de su puesta en producción. La actividad contempla dos frentes ejecutados únicamente sobre una aplicación propia o un entorno autorizado: una prueba de carga controlada para observar el comportamiento frente a múltiples solicitudes simultáneas y un análisis automatizado de seguridad para identificar posibles vulnerabilidades o configuraciones riesgosas.

## Aplicación evaluada

* **Nombre:** [Pendiente]
* **Propósito:** [Pendiente]
* **URL o entorno evaluado:** [Pendiente]
* **Alcance autorizado:** [Pendiente]

## Contenido del repositorio

* `documento/`: contiene el informe técnico final en formato PDF (`informe-tecnico.pdf`) y su fuente editable (`fuente/informe-tecnico.html`).
* `evidencias/carga/`: almacenará el respaldo de la prueba de rendimiento (`jmeter-resumen.png` o `vegeta-results.json`).
* `evidencias/seguridad/`: almacenará el respaldo del análisis de seguridad (`hostedscan-resultados.png` o `informe-openvas.pdf`).

## Herramientas

* Prueba de carga: Apache JMeter o Vegeta → `[Pendiente: indicar la elegida]`
* Prueba de seguridad: HostedScan u OpenVAS → `[Pendiente: indicar la elegida]`

## Configuración prevista de la prueba de carga

| Herramienta | Configuración prevista |
|---|---|
| Apache JMeter | 10 usuarios (Threads), ramp-up de 10 s, 5 iteraciones por usuario, petición HTTP Request GET a una ruta de prueba y listener Summary Report. |
| Vegeta | Tasa de 10 solicitudes/s durante 10 s contra la ruta de prueba, con reporte en texto y JSON. |

Ejemplo orientativo para Vegeta sobre un objetivo local autorizado:

```bash
echo "GET http://127.0.0.1:PUERTO/RUTA" | vegeta attack -duration=10s -rate=10/s | vegeta report
echo "GET http://127.0.0.1:PUERTO/RUTA" | vegeta attack -duration=10s -rate=10/s | vegeta report -type=json > vegeta-results.json
```

No se debe superar la configuración indicada ni aumentar la carga para intentar saturar el servidor.

## Estado del trabajo

- [x] Estructura del repositorio creada
- [x] Borrador del informe técnico (portada, estructura y apartados pendientes)
- [ ] Selección de la aplicación y alcance autorizado
- [ ] **Prueba de rendimiento** (JMeter o Vegeta): ejecución, captura/reporte, resultados e interpretación
- [ ] **Prueba de seguridad** (HostedScan u OpenVAS): escaneo, captura/reporte, hallazgos y severidad
- [ ] Análisis comparativo (preguntas de la fase 4)
- [ ] Conclusiones (mínimo tres)
- [ ] Recomendaciones (mínimo tres, priorizadas)
- [ ] Versión final del PDF en `documento/`
- [ ] Verificar que el repositorio sea público y abra correctamente

## Pendiente: pruebas de rendimiento y seguridad

Las pruebas de rendimiento y seguridad aún no se han ejecutado. Para completar el repositorio se deben seguir estos pasos:

1. **Seleccionar la aplicación autorizada y una ruta `GET` segura:** verificar disponibilidad del entorno y registrar nombre, propósito, URL y alcance en el informe y en este `README.md`.
2. **Ejecutar la prueba de carga (JMeter o Vegeta):** mantener la intensidad moderada acordada y guardar la evidencia en `evidencias/carga/` como `jmeter-resumen.png` o `vegeta-results.json`.
3. **Ejecutar el análisis de seguridad (HostedScan u OpenVAS):** escanear exclusivamente el entorno autorizado y guardar la evidencia en `evidencias/seguridad/` como `hostedscan-resultados.png` o `informe-openvas.pdf`.
4. **Completar el informe técnico:** abrir `documento/fuente/informe-tecnico.html`, reemplazar todos los apartados `[Pendiente]` con los datos reales, insertar las capturas correspondientes, responder las preguntas de análisis comparativo, redactar al menos tres conclusiones y tres recomendaciones priorizadas, y regenerar `documento/informe-tecnico.pdf`.
5. **Validar la entrega final:** confirmar que el repositorio en GitHub sea público, no contenga datos sensibles y muestre correctamente el PDF y las evidencias.

## Uso autorizado

Las pruebas documentadas en este repositorio deben ejecutarse únicamente sobre una aplicación propia, un laboratorio o un entorno con autorización expresa, manteniendo una intensidad moderada y acordada. Este repositorio no contiene credenciales, tokens, archivos `.env`, datos personales ni información privada de la aplicación.
