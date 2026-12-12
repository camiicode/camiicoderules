# Guía Completa de Acciones en Google Search Console (GSC)

Esta guía resume todo lo que puedes configurar, ejecutar y monitorear dentro de Google Search Console para gestionar la presencia de tus proyectos web en Google.

---

## Fase 1: Configuración Inicial (Se hace una sola vez)

1. **Verificar la propiedad del dominio**
   * **Dónde:** Selector de propiedades (arriba a la izquierda) > `+ Añadir propiedad` > Tipo **Dominio**.
   * **Acción:** Validar propiedad vía registro DNS (`TXT`) en tu proveedor (ej. Cloudflare). Cubre automáticamente `http`, `https`, `www` y subdominios.

2. **Enviar el Sitemap**
   * **Dónde:** Menú izquierdo > `Indexación > Sitemaps`.
   * **Acción:** Pegar la ruta de tu mapa del sitio (ej. `sitemap-index.xml` o `sitemap.xml`) y pulsar **Enviar**. Le entrega a Google la lista completa de páginas de tu web.

3. **Solicitar indexación manual de páginas clave**
   * **Dónde:** Barra superior de búsqueda (**Inspeccionar cualquier URL**).
   * **Acción:** Pegar la URL de inicio y tus páginas comerciales principales una por una, esperar el análisis y hacer clic en **Solicitar indexación** para acelerar el primer rastreo (límite aproximado de 10 solicitudes diarias).

---

## Fase 2: Mantenimiento y Control Técnico (Bajo demanda)

1. **Verificar cómo Google ve una página en vivo**
   * **Dónde:** Barra superior > Inspeccionar URL > botón **Probar URL publicada** (arriba a la derecha).
   * **Acción:** Permite ver una captura y el código HTML exacto que Googlebot renderiza, ideal para confirmar que tus aplicaciones en Astro/React no cargan en blanco.

2. **Validar correcciones de errores**
   * **Dónde:** `Indexación > Páginas` (o en informes de *Métricas web* / *HTTPS*).
   * **Acción:** Si Google reporta un error (ej. un enlace roto `404` o bloqueo por `robots.txt`), tras corregirlo en tu código debes entrar al detalle del error y pulsar **Validar corrección** para que Google lo vuelva a revisar.

3. **Ocultar o eliminar URLs temporalmente**
   * **Dónde:** `Indexación > Retirada de URLs > Nueva solicitud`.
   * **Acción:** Bloquea durante 6 meses que una URL aparezca en los resultados de búsqueda (útil si publicaste por error una ruta de prueba o borraste una página).

---

## Fase 3: Análisis y Optimización SEO (Revisión semanal/mensual)

1. **Analizar palabras clave y tráfico orgánico**
   * **Dónde:** `Rendimiento > Resultados de búsqueda`.
   * **Acción:** Activar las métricas de *Clics, Impresiones, CTR medio* y *Posición media*. Revisar la pestaña **Consultas** para descubrir qué términos exactos buscan los usuarios y añadir esas frases en tus títulos y textos.

2. **Auditar el estado de indexación**
   * **Dónde:** `Indexación > Páginas`.
   * **Acción:** Revisar el bloque *Por qué no se indexan las páginas*. Si ves rutas importantes marcadas como **"Rastreada: actualmente sin indexar"**, significa que necesitan más contenido de valor o diferenciarse mejor de otras páginas.

3. **Monitorear velocidad y experiencia de usuario**
   * **Dónde:** `Experiencia > Métricas web principales` (Core Web Vitals) y `HTTPS`.
   * **Acción:** Confirmar que las URLs estén en estado **Bueno** (verde) tanto en dispositivos móviles como en ordenador.

4. **Revisar enlaces internos y externos**
   * **Dónde:** Menú izquierdo (al final) > `Enlaces`.
   * **Acción:** Consultar qué sitios web externos enlazan hacia tus proyectos y cuáles de tus páginas internas tienen mayor autoridad.

---

## Fase 4: Administración de la Cuenta (`Ajustes`)

1. **Gestionar accesos del equipo o clientes**
   * **Dónde:** `Ajustes > Usuarios y permisos`.
   * **Acción:** Añadir correos de socios, desarrolladores o clientes con permisos de *Propietario*, *Completo* o *Restringido* (solo lectura).

2. **Notificar mudanza de dominio**
   * **Dónde:** `Ajustes > Cambio de dirección`.
   * **Acción:** Avisar a Google si decides migrar todo un proyecto hacia un dominio nuevo para transferir su posicionamiento.

3. **Eliminar propiedades antiguas**
   * **Dónde:** `Ajustes > Quitar propiedad`.
   * **Acción:** Limpiar de tu lista proyectos abandonados o dominios que ya no administras.
