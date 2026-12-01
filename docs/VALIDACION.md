# Pruebas de aceptación antes de entregar

Estado inicial: código presente, no equivale a una prueba completa de producción. Registrar resultado, fecha, versión y evidencia real. Usar únicamente perfiles ficticios.

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| T01 | GET /api/chat | configured=true y proveedores esperados; no revela claves | Pendiente |
| T02 | Enviar saludo con Groq (sin código en modo público) | Respuesta natural y etiqueta Groq | Pendiente |
| T03 | Seleccionar Gemini y enviar saludo | Respuesta y etiqueta Gemini | Pendiente |
| T04 | P01: intereses tecnológicos, presupuesto, tres alternativas | Tres rutas justificadas; requisitos, duración, salidas y costos | Pendiente |
| T05 | P02: salud, deporte y preocupación por duración | Tres rutas justificadas y diferentes de P01 cuando corresponda | Pendiente |
| T06 | Abrir ficha, jugar y consultar mentor sin mencionar la actividad | Usa la exploración como pista, distingue inicio de finalización | Pendiente |
| T07 | Completar redes | Ping inicial fallido, cableado, VLAN, ping final exitoso | Pendiente |
| T08 | Completar medicina | Imagen, preparación, extracción en maniquí, verificación | Pendiente |
| T09 | Tarjeta recomendada en chat | Abre juego correcto sin llamada extra | Pendiente |
| T10 | Volver al perfil tras recargar | Mantiene historial en el navegador | Pendiente |
| T11 | Código incorrecto (si se configura) / IA desactivada | Acceso rechazado o motor local indicado claramente | Pendiente |
| T12 | Desactivar memoria de exploración | No incorpora eventos nuevos al contexto | Pendiente |
| T13 | Datos insuficientes / petición de beca | No inventa montos ni asegura elegibilidad | Pendiente |

Prueba de modo público: configured=true, requiresCode=false; comprobar respuesta sin contraseña y límite temporal. Los límites son por instancia, no globales.

Registrar pruebas adicionales sobre los diez perfiles si el tiempo lo permite. No usar credenciales reales en las capturas. Comprobar que no se publican claves ni código de demo.
