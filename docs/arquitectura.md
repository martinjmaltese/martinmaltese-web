# Arquitectura de información y base técnica

## 1. Propósito del documento

Este documento define la arquitectura inicial del sitio oficial de **Martin Maltese**. No prescribe implementación visual ni código, sino la estructura conceptual que debe guiar el desarrollo futuro.

La arquitectura debe facilitar tres objetivos:

1. Que los usuarios encuentren rápidamente información relevante.
2. Que buscadores y motores generativos entiendan la entidad, la oferta y los contenidos.
3. Que el sitio pueda crecer sin perder claridad.

## 2. Principios de arquitectura

### 2.1 Jerarquía clara

La navegación debe reflejar prioridades de negocio y necesidades del usuario. Las secciones principales deben ser pocas, comprensibles y orientadas a decisiones.

### 2.2 Profundidad progresiva

La Home debe ofrecer una síntesis. Las páginas internas deben desarrollar detalles. Los artículos y recursos deben permitir profundidad temática.

### 2.3 Escalabilidad modular

Cada bloque de contenido debe poder reutilizarse o evolucionar:

- Hero.
- Propuesta de valor.
- Servicios.
- Credenciales.
- Casos.
- Artículos.
- Testimonios.
- Preguntas frecuentes.
- Llamadas a la acción.

### 2.4 Accesibilidad desde el inicio

Aunque el desarrollo visual se hará después, la arquitectura debe prever:

- Encabezados jerárquicos.
- Textos alternativos para imágenes.
- Navegación por teclado.
- Contraste adecuado.
- Etiquetas semánticas.
- Formularios comprensibles.

### 2.5 Preparación para internacionalización

Si la marca apunta a audiencias hispanohablantes e internacionales, conviene preparar una arquitectura compatible con idiomas futuros.

Opciones:

- Español como idioma inicial.
- Inglés como expansión futura.
- Estructura posible: `/es/` y `/en/` si se confirma estrategia multilingüe.

## 3. Estructura global recomendada

### 3.1 Navegación principal

La navegación inicial debería incluir:

- Inicio.
- Sobre mí.
- Servicios.
- Ideas.
- Contacto.

Opcionales según disponibilidad:

- Casos.
- Recursos.
- Prensa.
- Newsletter.

### 3.2 Navegación secundaria

Puede incluir enlaces menos prioritarios:

- LinkedIn.
- X/Twitter.
- Instagram.
- YouTube.
- Newsletter.
- Política de privacidad.
- Términos.

### 3.3 Footer

El footer debe reforzar:

- Nombre completo.
- Descripción breve.
- Enlaces principales.
- Contacto.
- Redes sociales.
- Ubicación o mercado, si aplica.
- Derechos reservados.
- Enlaces legales.

## 4. Páginas principales

### 4.1 Inicio

Objetivo:

Presentar la propuesta de valor, orientar a cada audiencia y generar una acción clara.

Secciones recomendadas:

1. Hero con mensaje principal y CTA.
2. Prueba de autoridad breve.
3. Problemas o contextos en los que Martin ayuda.
4. Servicios o formas de trabajo.
5. Enfoque o metodología.
6. Contenido destacado.
7. Testimonios o evidencia.
8. CTA final.

### 4.2 Sobre mí

Objetivo:

Construir confianza personal y profesional.

Secciones recomendadas:

1. Bio narrativa.
2. Trayectoria profesional.
3. Principios de trabajo.
4. Áreas de expertise.
5. Hitos relevantes.
6. Fotos profesionales.
7. Bio corta para medios.
8. CTA para contacto o colaboración.

### 4.3 Servicios

Objetivo:

Explicar cómo se puede trabajar con Martin.

Secciones recomendadas:

1. Introducción a la oferta.
2. Servicios principales.
3. Para quién es cada servicio.
4. Resultados esperados.
5. Proceso de trabajo.
6. Preguntas frecuentes.
7. CTA para solicitar reunión.

### 4.4 Ideas

Objetivo:

Alojar contenido editorial y construir autoridad orgánica.

Secciones recomendadas:

1. Listado de artículos.
2. Categorías temáticas.
3. Artículos destacados.
4. Newsletter o suscripción.
5. Buscador interno futuro.

### 4.5 Contacto

Objetivo:

Reducir fricción para iniciar una conversación.

Secciones recomendadas:

1. Mensaje directo sobre disponibilidad.
2. Formulario breve.
3. Email visible.
4. Links sociales profesionales.
5. Expectativa de respuesta.
6. Preguntas de cualificación opcionales.

## 5. Tipos de contenido

### 5.1 Página institucional

Contenido estable de marca, como Home, Sobre mí y Servicios.

### 5.2 Artículo editorial

Piezas de pensamiento, análisis, guías o reflexiones.

Campos recomendados:

- Título.
- Bajada.
- Fecha.
- Autor.
- Categoría.
- Tiempo estimado de lectura.
- Imagen opcional.
- Resumen.
- Contenido.
- CTA contextual.

### 5.3 Caso de estudio

Contenido orientado a evidencia.

Campos recomendados:

- Cliente o contexto.
- Problema.
- Desafío.
- Enfoque.
- Proceso.
- Resultado.
- Aprendizajes.
- Testimonio.

### 5.4 Recurso descargable

Contenido de captura o valor agregado.

Campos recomendados:

- Título.
- Descripción.
- Beneficio.
- Formato.
- Formulario asociado.
- Página de agradecimiento.

## 6. Modelo de URLs recomendado

Estructura inicial:

- `/`
- `/sobre-mi/`
- `/servicios/`
- `/ideas/`
- `/ideas/[slug]/`
- `/contacto/`

Estructura futura:

- `/casos/`
- `/casos/[slug]/`
- `/recursos/`
- `/recursos/[slug]/`
- `/newsletter/`
- `/prensa/`

Buenas prácticas:

- Usar URLs cortas y descriptivas.
- Evitar fechas en URLs salvo que sea necesario.
- Usar slugs en minúscula, sin acentos y separados por guiones.
- Mantener consistencia idiomática.

## 7. Datos estructurados recomendados

Para el desarrollo futuro se recomienda implementar JSON-LD con:

- `Person` para Martin Maltese.
- `WebSite` para el sitio oficial.
- `Organization` si existe una entidad comercial asociada.
- `Article` para publicaciones.
- `Service` para páginas de servicios.
- `BreadcrumbList` para navegación.
- `FAQPage` cuando haya preguntas frecuentes reales.

## 8. Requisitos técnicos futuros

Aunque no se desarrollará código en esta etapa, la arquitectura debe prever:

- Sitio responsive.
- Carga rápida.
- Imágenes optimizadas.
- Metadatos por página.
- Sitemap XML.
- Robots.txt.
- Open Graph.
- Twitter Cards.
- Analítica de privacidad razonable.
- Formularios protegidos contra spam.
- Accesibilidad WCAG como referencia.

## 9. Métricas de arquitectura

La estructura será efectiva si:

- El usuario puede entender la oferta desde la Home.
- La navegación principal tiene menos de seis opciones.
- Cada página tiene una intención primaria.
- Cada página contiene un CTA claro.
- Los contenidos pueden clasificarse por tema.
- Los buscadores pueden rastrear todas las páginas importantes.

## 10. Decisiones pendientes

- Framework o stack final.
- Idioma inicial y estrategia multilingüe.
- CMS o contenido estático.
- Sistema de formularios.
- Herramienta de analítica.
- Hosting.
- Integración con newsletter o CRM.
