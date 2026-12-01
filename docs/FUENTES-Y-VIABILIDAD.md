# Fuentes y viabilidad — insumos para el PDF

Consulta: 1 de diciembre de 2026. Las proyecciones son supuestos, no resultados de un piloto.

## Evidencia peruana
- Banco Mundial, Eligiendo Mi Camino (25/02/2026): señala que 70% de quienes terminan secundaria en Perú no acceden a educación superior. Es contexto de acceso, no una medición de indecisión vocacional ni de la causalidad del abandono. https://www.bancomundial.org/es/brief/2026/02/25/eligiendo-mi-camino
- INEI, Infografía Estadística 2025 N.° 05: 17,4% de jóvenes de 15–29 años no estudiaban ni trabajaban en 2024. No atribuirlo a falta de orientación. https://www.inei.gob.pe/media/difusion/infografias-estadisticas/2025/info05/files/basic-html/page12.html
- SENAJU / ENAHO: 30,9% de transición a educación superior en 2022; 20,1% en ámbito rural según la nota. Consultar definición y denominador antes de comparar con otras fuentes. https://juventud.gob.pe/2024/01/dia-internacional-de-la-educacion-solo-el-30-9-de-jovenes-peruanos-logro-transitar-a-la-educacion-superior/
- MTPE, Mi Carrera: orientación, IA, carreras y becas. https://www.gob.pe/institucion/mtpe/noticias/1070512-renovada-plataforma-mi-carrera-del-mtpe-cuenta-con-chat-con-ia-y-logra-cerca-de-millon-y-medio-de-visitas
- PRONABEC, Beca 18: verificar requisitos y oferta elegible por convocatoria. https://www.pronabec.gob.pe/Beca-18/

## Diferenciación a validar
Mi Carrera ya ofrece información y chat IA. Eligiendo Mi Camino combina autoconocimiento, exploración y planificación vocacional mediante IA en colegios públicos. Transfr Trek ofrece exploración inmersiva de profesiones. Futura propone conectar simulación web, reflexión y recomendaciones ajustadas al contexto peruano y económico. No afirmar exclusividad mundial ni superioridad sin estudio comparativo.

## Costo estimado
Tarifa de referencia Groq GPT-OSS 120B: USD 0,33/millón tokens entrada, USD 0,71/millón salida. Fuente: https://console.groq.com/docs/model/openai/gpt-oss-120b
Escenario: 4.000 tokens entrada y 800 salida facturados por turno, 20 turnos por estudiante. USD 0,03776 por estudiante solo inferencia; 100 estudiantes USD 3,78; 1.000 USD 37,76; 10.000 USD 377,60. No es consumo medido; incluye supuesto de tokens de salida facturados, puede cambiar por razonamiento, reintentos y proveedor.
Nivel gratuito de referencia: 30 solicitudes/min, 1.000/día, 8.000 tokens/min, 200.000/día. Ver límites de cuenta: https://console.groq.com/docs/rate-limits
Vercel Hobby es de uso personal no comercial; un servicio comercial requiere plan adecuado: https://vercel.com/docs/limits/fair-use-guidelines
La demo debe permanecer en herramientas gratuitas o crédito educativo. En producción considerar hosting, almacenamiento, soporte, mantenimiento de contenido y creación de simuladores, seguridad y cumplimiento. No presentar el costo de IA como costo total.

## Modelo institucional propuesto
Acceso básico gratuito para estudiantes; colegios, programas educativos o patrocinadores financian implementación, soporte y contenidos. El código MIT no es una barrera de acceso. Validar disposición de pago y evitar recomendaciones sesgadas por instituciones financiadoras.

## Piloto propuesto
Primero 10 perfiles ficticios y revisión por orientadores adultos. Después, solo con autorizaciones y medidas de privacidad adecuadas, piloto escolar supervisado. Medir porcentaje de estudiantes capaces de explicar tres rutas, claridad antes/después, finalización, exactitud del catálogo, latencia y costo real. No afirmar reducción de deserción sin seguimiento longitudinal.
