# Guía de Configuración SEO, Rendimiento y Seguridad en Cloudflare

Esta guía resume las reglas y ajustes esenciales para asegurar que Google e Internet rastreen, indexen y carguen correctamente tus proyectos web, evitando contenido duplicado y problemas de caché.

---

## 1. Verificación en Google Search Console
* **Ruta en Google Search Console:** Añadir propiedad > Dominio.
* **Automática:** Seleccionar proveedor `Cloudflare.com` > **Iniciar verificación** > Autorizar en la ventana emergente.
* **Manual (si falla la automática):** 
  1. Cambiar proveedor a *Cualquier proveedor de DNS* y copiar el registro `TXT` (`google-site-verification=...`).
  2. Ir a Cloudflare > **DNS > Records > Add record**.
  3. Configurar: Tipo `TXT`, Nombre `@`, Contenido `[código copiado]`.
  4. Guardar y volver a Search Console para verificar.

---

## 2. Redirección de `www` a dominio raíz (301)
*Evita que Google indexe dos versiones distintas del mismo sitio (`https://dominio.com` y `dominio.com`).*
* **Prerrequisito en DNS:** Tener un registro `A` o `CNAME` con nombre `www` y la **nube naranja (Proxy)** activada.
* **Ruta:** `Reglas > Reglas de redireccionamiento > Crear regla`.
* **Configuración:** Usar la plantilla **"Redirigir de WWW a raíz"** (código `301 - Permanent Redirect`, conservar cadena de consulta activado) e **Implementar**.
* **Aplica a:** Dominios raíz (`tomanote.app`, `avsegurosreal.com`, `kajja.online`). **No aplica** a subdominios como `docs.` o `blog.`.

---

## 3. Forzar conexión segura (HTTPS)
* **Ruta:** `SSL/TLS > Certificados de perímetro (Edge Certificates)`.
* **Acción:** Activar el interruptor **Usar siempre HTTPS** (*Always Use HTTPS*).
* **Aplica a:** Todos los proyectos y subdominios.

---

## 4. Normalización de URLs
*Limpia barras dobles (`//`) o caracteres mal codificados antes de que lleguen a tu servidor o hosting.*
* **Ruta:** `Reglas > Configuración > Normalización de URL`.
* **Acción:** Activar **Normalizar las direcciones URL entrantes** y **Normalizar las direcciones URL hacia el origen**.
* **Aplica a:** Todos los proyectos (especialmente útiles en sitios estáticos o hechos con Astro/React).

---

## 5. Limpieza de parámetros basura (`fbclid`, `utm_`, `gclid`)
*Evita URLs duplicadas cuando se comparten enlaces desde redes sociales.*
* **Ruta:** `Reglas > Reglas de redireccionamiento > Crear regla`.
* **Configuración:**
  * **Filtro:** Expresión personalizada > `Cadena de consulta URI` `contiene` `fbclid` (agregar más con `O` si se desea).
  * **Destino:** Dinámico > `concat("https://", http.host, http.request.uri.path)`
  * **Código:** `301` | **Desmarcar** *Conservar cadena de consulta*.
* **Cuándo NO usarlo:** Si utilizas herramientas de analítica (Google Analytics, Umami, Plausible) y necesitas rastrear de qué campaña o red social provienen las visitas. En ese caso, confía en la etiqueta `<link rel="canonical">` de tu código HTML.

---

## 6. Regla de Caché Total (Velocidad y Core Web Vitals)
*Acelera drásticamente la carga entregando el HTML desde los servidores de Cloudflare.*
* **Ruta:** `Almacenamiento en caché > Cache Rules > Crear regla`.
* **Configuración:**
  * **Coincidencia:** Todas las solicitudes entrantes.
  * **Elegibilidad de caché:** Marcar **Apto para caché**.
  * **TTL (opcional):** Si aparece *Período de vida en el perímetro*, fijar en 1 o 2 horas; si no aparece, dejar el valor automático por defecto e **Implementar**.
* **Mantenimiento:** Cada vez que subas cambios de código, ve a `Almacenamiento en caché > Configuración` y pulsa **Purgar todo**.
* **Aplica a:** Sitios estáticos, blogs, documentación y landing pages. **Evitar o configurar con cuidado** en aplicaciones con paneles privados dinámicos que dependan de cookies de sesión en el servidor.

---

## 7. Encabezados de Respuesta y Seguridad
* **Ruta:** `Reglas > Configuración > Transformaciones administradas`.
* **Acción (sección inferior *Encabezados de respuestas HTTP*):**
  * Activar **Eliminar los encabezados "X-Powered-By"**.
  * Activar **Agregar encabezados de seguridad**.
* **Aplica a:** Todos los proyectos.

---

## 8. Bots y Rastreadores de IA
* **Bot Fight Mode (`Seguridad > Configuración > Bots`):** Mantener **desactivado** en etapas iniciales para evitar bloqueos accidentales a vistas previas de enlaces (WhatsApp/redes) o herramientas de auditoría SEO.
* **AI Crawl Control (`AI Crawl Control` en el menú principal):** Mantener en **Permitir** para que motores de IA (ChatGPT, Perplexity, Claude) puedan leer y recomendar tus proyectos.
