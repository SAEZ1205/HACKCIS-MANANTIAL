# Futura — ABCDream / HACK[CIS] UNI 2026
Prototipo académico no oficial. En la raíz, el botón Futura abre /orientador/.
## Probar
- Seleccionar P01 (Matías) o P02 (Sara), otro perfil ficticio o invitado.
- El historial y progreso se guardan por perfil en localStorage. No hay autenticación real ni SQL.
- La memoria de exploración registra apertura de fichas, clics en fuentes, inicio y finalización de juegos y reflexión. Se puede desactivar y borrar mediante el control del chat.
- Redes y Cloud: diagnóstico, cableado, estación de trabajo móvil con laptop y cable de consola, show interfaces status, configuración VLAN y verificación; consola IOS guiada, modos EXEC/config/config-if, abreviaturas y avance automático. Medicina y salud: imagen ilustrativa, preparación de instrumental, extracción virtual de marcadores en maniquí 3D y comparación final. No reproduce un procedimiento clínico real. Ambos usan WASD, ratón, E y ESC. Los demás juegos son conceptos.
## IA en Vercel
Importar el repositorio, rama main, Framework Other, raíz del repositorio. La función Node.js /api/chat requiere Vercel, no GitHub Pages.
Variables de entorno (Settings > Environment Variables):
- GROQ_API_KEY: clave privada de Groq.
- GEMINI_API_KEY: clave privada de Google AI Studio.
- FUTURA_DEMO_CODE: opcional; dejar sin configurar para acceso público automático. Si se define, usar una contraseña privada distinta de las claves API.
- AI_PROVIDER: gemini (predeterminado) o groq.
- GROQ_MODEL: openai/gpt-oss-120b (predeterminado).
- GEMINI_MODEL: gemini-3.8-flash (predeterminado).
- Claude opcional: ANTHROPIC_API_KEY, CLAUDE_MODEL y ENABLE_CLAUDE=true únicamente con crédito autorizado.
Redeploy. /api/chat mediante GET indica proveedores configurados, no saldo ni validez de claves. En la demo pública la IA se activa automáticamente; elegir proveedor si se desea. Solo si se configura el código opcional, pulsar Activar IA e introducirlo. La interfaz envía el proveedor seleccionado al backend. Si falla, muestra el error y conserva el mensaje para reintentar o cambiar manualmente a otro proveedor; no se garantiza un cambio automático. Para usar el motor local, desactivar IA. La interfaz muestra el proveedor que realmente respondió. No enviar claves al navegador.
Usar exclusivamente cuentas gratuitas o créditos educativos autorizados. No habilitar facturación. El modo público limita a 6 solicitudes por IP/minuto y 18 por instancia/minuto de forma aproximada en memoria; no es protección distribuida ni cuota global garantizada. El código opcional no es autenticación de producción. Claude requiere código y habilitación explícita. No introducir datos reales de menores; las conversaciones y eventos recientes se envían al proveedor activo cuando se conversa. Los términos y tratamiento de datos dependen del proveedor.
## Datos y límites
40 carreras, 10 perfiles ficticios, referencias MTPE históricas y becas; oferta institucional parcial. El motor usa búsqueda estructurada, no vectorial ni datos en vivo. La visita de salud es vocacional, no entrenamiento clínico. Requiere Internet y WebGL. El alcance de las pruebas manuales y del gameplay demostrado se registra en [Validación funcional](../docs/VALIDACION.md); la estabilidad sostenida de los proveedores, los casos completos de aceptación y el modo local ante fallos aún requieren comprobaciones adicionales.
