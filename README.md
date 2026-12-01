<div align="center">

# futura.

**Vive tu futuro antes de elegirlo.**

Orientación vocacional conversacional y experiencias profesionales 3D para jóvenes del Perú.

**ABCDream · HACK[CIS] UNI 2026 · IA & Educación / Manantial**

[Probar Futura](https://hackcis-manantial.vercel.app/orientador/) · [Reto oficial](https://hackcis.lat/tracks/educacion) · [Bases](https://hackcis.lat/bases)

`JavaScript` · `Three.js` · `Node.js` · `Groq` · `Gemini` · `MIT (código propio)`

</div>

## El problema
Elegir qué estudiar implica conocer los intereses, las habilidades, el costo de los estudios y el trabajo que realmente se realiza. Futura reúne información educativa y práctica simulada para ayudar a explorar alternativas sin decidir por el estudiante.

## El prototipo
| Componente | Alcance |
|---|---|
| Mentor vocacional | Gemini como proveedor principal, GPT-OSS 120B mediante Groq como respaldo; motor local de contingencia |
| Catálogo | 40 caminos educativos con requisitos, duración, salidas y costos referenciales |
| Perfiles | 10 estudiantes ficticios del reto |
| Experiencias 3D | Redes y Cloud; Medicina y salud (maniquí de entrenamiento) |
| Memoria | Historial y exploración por perfil en el navegador |
| Recomendaciones | Rutas justificadas según contexto y tarjetas de juegos opcionales |

El prototipo implementa estos componentes en código; las pruebas reales de proveedores y partidas completas deben registrarse antes de afirmar que están validados.

## Demo rápida
1. Abre [Futura](https://hackcis-manantial.vercel.app/orientador/).
2. Selecciona P01 (Matías) o P02 (Sara).
3. La IA se activa automáticamente en la demo pública. Si el equipo configura un código opcional, actívala con ese código privado.
4. Conversa sobre intereses, presupuesto y dudas. Solicita tres alternativas con requisitos, duración y salidas laborales.
5. Prueba un simulador, vuelve al chat y solicita orientación a partir de la experiencia.
6. Consulta fuentes de becas e instituciones.

El modo local, los juegos y el catálogo pueden explorarse sin activar IA. La demo pública aplica límites temporales por instancia del servidor, no una cuota global persistente; las cuotas de los proveedores siguen vigentes. Las demás experiencias que aparecen como futuras no son juegos disponibles.

## Arquitectura
```mermaid
flowchart TD
 U[Estudiante] --> UI[Web Futura]
 UI <--> M[Memoria local por perfil]
 UI --> G[Simuladores Three.js]
 UI --> C[Catálogo JSON]
 UI --> API[API Node.js en Vercel]
 API --> R[Recuperación estructurada de carreras y contexto]
 R --> L[Gemini / Groq]
 L --> API
 API --> UI
```
La aplicación usa selección estructurada de información, no una base vectorial ni búsqueda web autónoma. Los juegos son locales al navegador; no requieren llamadas al modelo. El backend mantiene las claves en el servidor.

## Mapa del repositorio
| Ruta | Contenido |
|---|---|
| `index.html` | Maqueta académica de entrada |
| `orientador/index.html` | Interfaz Futura |
| `orientador/app.js` | Mentor, catálogo, memoria y navegación |
| `orientador/scene.js` | Escena 3D y simulador de redes |
| `orientador/medicine.js` | Simulador de salud |
| `orientador/style.css` | Diseño visual |
| `orientador/data.json` | Datos del prototipo y fuentes |
| `api/chat.mjs` | Backend y selección de proveedores |
| `docs/` | Evidencias, preparación de entrega y referencias |
| `.env.example` | Nombres de variables (sin credenciales) |

## Instalación y despliegue
Importa este repositorio en Vercel, rama main, raíz del repositorio, Framework Other. No cambies la configuración de un despliegue que ya funciona. Agrega los secretos de `.env.example` en Environment Variables > Production y vuelve a desplegar. La ruta `/api/chat` mediante GET indica configuración, no prueba credenciales ni cuota. La API no funciona en GitHub Pages.

Para explorar la interfaz local sin IA, sirve la raíz mediante un servidor HTTP estático (por ejemplo, `python -m http.server 8000`) y abre `http://localhost:8000/orientador/`. Internet y WebGL necesarios para las escenas.

[Guía técnica](orientador/README.md) · [Pruebas de aceptación](docs/VALIDACION.md) · [Guía de entrega](docs/ENTREGA.md) · [Fuentes y viabilidad](docs/FUENTES-Y-VIABILIDAD.md)

## Privacidad y limitaciones
Solo datos ficticios. No introducir datos personales reales de menores. Si se activa el mentor, el contexto pertinente se transmite al proveedor configurado. El historial local no es una cuenta segura ni sincroniza dispositivos. Salarios históricos, pensiones aproximadas, becas sujetas a convocatoria y oferta educativa parcial. La práctica médica no es formación clínica. No hay evaluación psicométrica validada ni garantía de empleo.

## Autoría y licencia
Código original del equipo ABCDream bajo [MIT](LICENSE). Las marcas, imágenes y demás materiales ajenos conservan sus derechos y no se relicencian automáticamente; consulta [avisos de terceros](THIRD_PARTY_NOTICES.md). Maqueta académica independiente, no sitio oficial ni producto autorizado de Manantial. No se declara aprobación del sponsor.
