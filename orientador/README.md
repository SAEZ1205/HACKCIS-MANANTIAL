# Futura — ABCDream / HACK[CIS] UNI 2026
Prototipo académico no oficial. En la raíz, el botón Futura abre /orientador/.
## Probar
- Seleccionar P01 (Matías) o P02 (Sara), otro perfil ficticio o invitado.
- El historial y progreso se guardan por perfil en localStorage. No hay autenticación real ni SQL.
- La memoria de exploración registra apertura de fichas, clics en fuentes, inicio y finalización de juegos y reflexión. Se puede desactivar y borrar mediante el control del chat.
- Redes y Cloud: diagnóstico, cableado, estación de trabajo móvil con laptop y cable de consola, show interfaces status, configuración VLAN y verificación; consola IOS guiada, modos EXEC/config/config-if, abreviaturas y avance automático. Medicina y salud: imagen ilustrativa, preparación de instrumental, extracción virtual de marcadores en maniquí 3D y comparación final. No reproduce un procedimiento clínico real. Ambos usan WASD, ratón, E y ESC. Los demás juegos son conceptos.
## Claude en Vercel
Importar SAEZ1205/HACKCIS-MANANTIAL, rama main, Framework Other, raíz del repositorio, sin build personalizado. La función Node.js /api/chat se ejecuta en Vercel, no en GitHub Pages.
En Settings > Environment Variables, agregar:
- ANTHROPIC_API_KEY: clave privada obtenida de Claude Console.
- FUTURA_DEMO_CODE: código privado de acceso a la demo, distinto de la clave API.
- CLAUDE_MODEL: claude-haiku-5-5 (predeterminado) o claude-sonnet-5-5.
Redeploy. En el chat, pulsar Activar Claude e introducir únicamente el código de demo. Nunca compartir la API key con el navegador.
Configurar el límite de gasto en el workspace de Anthropic y reservar saldo para la final. El código de demo restringe el acceso, pero no es un límite global de solicitudes ni autenticación de producción. Una llamada por mensaje, máximo 650 tokens de salida, historial y eventos acotados y recuperación local de carreras. Si Claude falla, el motor local sigue funcionando, con el estado explícito.
No introducir datos reales de menores. Si la memoria está activa, los eventos recientes se comparten al enviar mensajes a Claude. Solo los datos ficticios del catálogo y el contexto de la conversación se usan para responder.
## Datos y límites
40 carreras, 10 perfiles ficticios, referencias MTPE históricas y becas; oferta institucional parcial. El motor usa búsqueda estructurada, no vectorial ni datos en vivo. La visita de salud es vocacional, no entrenamiento clínico. Requiere Internet y WebGL. Verificación de sintaxis realizada; pendiente prueba completa del navegador y API real con créditos autorizados.
