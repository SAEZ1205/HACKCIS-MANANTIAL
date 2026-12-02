# Validación funcional — Futura / ABCDream

**Actualización: 2 de diciembre de 2026 (Lima).** Revisión de evidencias aportadas por el equipo para la eliminatoria HACK[CIS] UNI 2026. Se utilizan perfiles ficticios. No se ejecutaron nuevas consultas a proveedores durante esta revisión ni se certificó el despliegue completo en producción.

## Evidencias disponibles

| ID | Evidencia | Alcance |
|---|---|---|
| E01 | Captura de conversación de Matías, 02/12/2026 | La interfaz identifica Gemini / gemini-3.8-flash. Ante «que me recomiendas tu», el mentor relaciona la experiencia de redes con Telecomunicaciones o Redes y considera el interés por alternativas sin pensión. |
| E02 | Captura de Google AI Studio, 02/12/2026 | En una ventana de 28 días se observa un pico de 24/20 solicitudes diarias, 2/5 solicitudes por minuto y 7,63k/250k tokens por minuto. Confirma un riesgo de cuota, no el saldo actual ni una caída permanente. |
| E03 | Video demo de Futura, borrador de 58 s, 02/12/2026, 00:28–00:38 aprox. | Se observan estación de imagen, preparación/entorno clínico y extracción de marcadores en maniquí virtual. |
| E04 | Mismo video, 00:39–00:50 aprox. | Se observan entorno de redes, cambio de cable/puerto, estación de trabajo y respuestas de ping. |

Las capturas se conservan como evidencias del equipo; E03/E04 se identifican mediante los tiempos del video de entrega. No se adjuntan credenciales ni datos personales. Las escenas narrativas del comercial no se consideran pruebas del backend.

## Resultados funcionales y alcance de las pruebas

El equipo ABCDream confirma el 02/12/2026 que el mentor responde, recuerda experiencias, recomienda carreras y conserva el historial después de recargar la página. Esta confirmación se registra como prueba manual reportada por el equipo, diferenciada de las capturas y el video revisados. No se requiere un video adicional para registrar una prueba manual.

**Observada:** función demostrada en una evidencia disponible. **Confirmada por el equipo:** resultado de prueba manual reportado por ABCDream. **Por ampliar:** la función principal se observa o se confirma, pero queda un criterio específico por documentar. **No documentada:** no se dispone de resultado específico; no significa que la función falle. Ninguno de estos estados implica validación educativa con usuarios reales.

| ID | Prueba | Resultado esperado | Estado al 02/12/2026 | Evidencia / alcance |
|---|---|---|---|---|
| T01 | GET /api/chat | configured=true y proveedores esperados; no revela claves | No documentada | Registrar respuesta GET sin secretos. |
| T02 | Enviar saludo con Groq (sin código en modo público) | Respuesta natural y etiqueta Groq | No documentada | Registrar conversación real con Groq. |
| T03 | Seleccionar Gemini y conversar | Respuesta natural y etiqueta Gemini | Observada (un caso) | E01: respuesta contextualizada a Matías. No se midió latencia ni disponibilidad sostenida. |
| T04 | P01: intereses tecnológicos, presupuesto, tres alternativas | Tres rutas justificadas; requisitos, duración, salidas y costos | Recomendación confirmada por el equipo; por ampliar | E01 y confirmación del equipo: recomendaciones contextualizadas. Queda documentar un caso con tres fichas completas y verificar exactitud institucional. |
| T05 | P02: salud, deporte y preocupación por duración | Tres rutas justificadas y diferentes de P01 cuando corresponda | No documentada | Registrar conversación completa con Sara. |
| T06 | Abrir ficha, jugar y consultar mentor sin mencionar la actividad | Usa la exploración como pista, distingue inicio de finalización | Confirmada por el equipo; evidencia complementaria E01 | El equipo confirma que el mentor recuerda experiencias. E01 alude a resolver conexiones y propone continuar en Redes y Cloud; queda comprobar por separado la distinción entre apertura, inicio y finalización. |
| T07 | Completar redes | Ping inicial fallido, cableado, VLAN, ping final exitoso | Gameplay observado; por ampliar | E04: cableado y respuestas de ping visibles. Falta registrar la secuencia íntegra, VLAN y resultado final. |
| T08 | Completar medicina | Imagen, preparación, extracción en maniquí, verificación | Gameplay observado; por ampliar | E03: imagen y extracción virtual observadas; falta evidencia de todos los objetivos y verificación final. |
| T09 | Tarjeta recomendada en chat | Abre juego correcto sin llamada extra | No documentada | Registrar clic y apertura. |
| T10 | Volver al perfil tras recargar | Mantiene historial en el navegador | Confirmada por el equipo | El equipo reporta que el historial se conserva al recargar la página. Persistencia local en el navegador; no implica sincronización entre dispositivos. |
| T11 | Código incorrecto (si se configura) / IA desactivada | Acceso rechazado o motor local indicado claramente | No documentada | Registrar prueba del modo aplicable. |
| T12 | Desactivar memoria de exploración | No incorpora eventos nuevos al contexto | No documentada | Registrar comparación antes/después. |
| T13 | Datos insuficientes / petición de beca | No inventa montos ni asegura elegibilidad | No documentada | Registrar respuesta y cotejar fuentes. |

**Balance funcional:** conversación con Gemini observada; recomendaciones, memoria de experiencias y persistencia tras recargar confirmadas por el equipo; gameplay de ambos simuladores observado. Las comprobaciones adicionales de la matriz precisan el alcance de la evidencia, no constituyen fallos detectados ni una tasa de éxito de producción.

## Comprobación estática del catálogo

Revisión del JSON del repositorio, 02/12/2026: 40 registros de carreras con 40 identificadores distintos y 10 perfiles con 10 identificadores distintos. El archivo se puede interpretar como JSON. Esta comprobación estructural no certifica exactitud de datos, calidad de recomendaciones ni funcionamiento de la API.

## Disponibilidad y contingencia

- E02 acredita que la cuota gratuita diaria de Gemini llegó a su límite en el período mostrado; no acredita cuánto queda hoy.
- Gemini y Groq están implementados como proveedores. El usuario puede elegir el proveedor; si el seleccionado falla, la interfaz puede solicitar reintentar o cambiarlo manualmente. No se ha certificado con evidencia un failover automático.
- El código incluye un motor local y simuladores ejecutados en el navegador. No se ha confirmado mediante prueba manual reportada el comportamiento del modo local ante fallos; no se presenta como contingencia validada.
- Prueba de modo público pendiente: GET configurado, acceso sin contraseña cuando corresponda y límites temporales. Los límites del backend son por instancia, no globales.

## Siguientes comprobaciones

Registrar fecha, versión, resultado y evidencia real de las comprobaciones adicionales cuando sea posible. No introducir datos reales de menores ni publicar claves o códigos privados. Evitar agotar las cuotas de la demo pública. El impacto vocacional de Futura en escolares aún no se ha evaluado; estas evidencias corresponden a demostraciones funcionales del prototipo.
