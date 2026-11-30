# Futura — ABCDream / HACK[CIS] UNI 2026
Prototipo académico no oficial, separado de la maqueta corporativa. Abrir orientador/index.html mediante un servidor HTTP.
## Probar
- En la raíz, el botón Futura abre /orientador/.
- Seleccionar P01–P10 o invitado. La sesión guarda historial y progreso por perfil en localStorage del navegador; no es autenticación real.
- Explorar el catálogo y enviar mensajes al mentor local; las respuestas no se generan con Claude.
- Abrir Redes y Cloud, iniciar la misión y usar WASD, ratón, E, ESC. Seguir el marcador azul hasta completar las cuatro tareas.
- Otras experiencias solo permiten consultar fichas; no son juegos disponibles.
## Vercel
Importar SAEZ1205/HACKCIS-MANANTIAL desde GitHub, rama main, Framework Preset Other, raíz del repositorio, sin comandos de build/install y sin directorio de salida personalizado. No requiere variables de entorno. Three.js 0.170.0 se carga desde jsDelivr, y las fuentes desde Google Fonts. Hace falta internet, navegador con WebGL y teclado/ratón.
## Datos
data.json contiene el catálogo de 40 carreras, 10 perfiles ficticios y una síntesis de referencias salariales históricas MTPE y fuentes de becas. La oferta institucional incluida es parcial, no un censo de universidades ni salarios vigentes. No se hacen búsquedas vectoriales ni en vivo; el motor busca coincidencias de palabras y áreas.
## Pendiente
Validación en navegador y GPU real; Claude API, autenticación segura y persistencia SQL compartida, enriquecimiento verificable, accesibilidad/táctil para el juego y más simuladores. No introducir datos reales ni secretos en esta versión pública.