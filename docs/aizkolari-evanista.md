# Aizkolari — con Evanista integrado

Propuesta de arquitectura para Dreamer Life / 13OK.ES. Estado: diseño, pendiente de implementación e integración con el código existente.

## Producto único
Aizkolari es el paquete audiovisual completo. Evanista es su módulo interno de edición no destructiva, no un producto separado.

## Componentes previstos
- aizkolari.py: menú, grabación y análisis diferido, transcripción Whisper, búsqueda y clasificación de palabras.
- vigilante.sh: detección de archivos completos mediante inotify en Linux; cola persistente, deduplicación y reintentos. La grabadora puede avisar directamente al iniciar REC y solicitar procesamiento al confirmar.
- evanista.js: selección, secuenciación, previsualización y exportación mediante FFmpeg.
- SQLite: índice de fuentes, segmentos, palabras y marcas temporales.
- timeline.json: instrucciones de montaje, sin duplicar originales.

## Flujo
Android graba en almacenamiento autorizado; Syncthing envía archivos cerrados a Linux doméstico. Aizkolari transcribe bajo demanda; devuelve texto, palabras, métricas y propuestas al móvil mediante una segunda carpeta sincronizada. Las decisiones confirmadas se registran aparte. Whisper se carga cuando hace falta y se libera tras inactividad configurable. El modo solo grabar no requiere cargar Whisper.

## Evanista
Cada clip guarda un identificador estable de fuente, entrada y salida de fuente, entrada y salida en proyecto. Los tiempos se expresan en milisegundos enteros para el prototipo. Los intervalos son semiabiertos. Las palabras y sus tiempos permiten localizar clips; la timeline determina su orden. Ejemplo:

```json
{"schema_version":1,"clips":[{"source_id":"audio-demo-1","source_in_ms":10000,"source_out_ms":20000,"project_in_ms":0,"project_out_ms":10000},{"source_id":"audio-demo-2","source_in_ms":30000,"source_out_ms":35000,"project_in_ms":10000,"project_out_ms":15000}]}
```

El montaje conserva los originales. La previsualización lee las fuentes autorizadas; FFmpeg materializa el resultado al exportar. Validar rangos, disponibilidad y permisos; no ejecutar comandos arbitrarios procedentes de transcripciones.

## Navegación y memoria
B13: ruleta selecciona, 13 retrocede, OK confirma. Voz y gestos son entradas alternativas del mismo mapa de órdenes. Categorías de recuerdos: 1 conciencia, 2 espiritualidad, 3 familia, 4 construcción, 5 esfuerzo, 6 dolor, 7 resurgimiento, 8 igualdad, 9 persona, 10 renacimiento. Una secuencia puede recuperar clips por categoría, palabra, fecha y duración. Distinguir etiquetas propuestas de etiquetas confirmadas.

## Plan de implementación
1. Revisar y preservar el Aizkolari existente.
2. Definir índice SQLite y contrato de intercambio JSON.
3. Implementar búsqueda y creación de timelines.
4. Integrar Evanista y probar cortes/exportación con material sintético.
5. Integrar grabadora, vigilancia y sincronización.
6. Empaquetar para Linux y Docker; verificar dependencias, licencias, permisos y consumo.

No publicar audios personales, bases de datos reales, claves, tokens ni documentos de identidad. Los originales se conservan hasta confirmación de archivo y respaldo. Esta especificación no implica que los módulos estén ya implementados o probados.
