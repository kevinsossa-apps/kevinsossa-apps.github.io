# kevinsossa.com — Hub Central (Kevin Sossa | The Data Teacher)

Repositorio oficial de la web personal, ecosistema educativo y página corporativa de Bachué Labs, desplegado en GitHub Pages desde la organización `kevinsossa-apps`.

## Estructura del paquete
- `index.html` → Portada principal (`https://kevinsossa.com/`)
- `bachue-labs/index.html` → Subpágina B2B de consultoría (`https://kevinsossa.com/bachue-labs/`)
- `404.html` → Página de error personalizada
- `CNAME` → Dominio personalizado para GitHub Pages (`kevinsossa.com`)
- `assets/` → Carpeta destinada a tu retrato (`foto-kevin.jpg`) y tu imagen social (`og-cover.jpg`, 1200×630 px)

## Despliegue rápido en GitHub Pages
1. Crea un repositorio **público** dentro de `https://github.com/orgs/kevinsossa-apps/` llamado exactamente:
   `kevinsossa-apps.github.io`
2. Sube todos los archivos de este paquete a la raíz de la rama `main`.
3. En el repositorio, entra a **Settings → Pages**:
   - **Source:** `Deploy from a branch` → rama `main` → carpeta `/ (root)` → **Save**.
   - Verifica que en **Custom domain** aparezca `kevinsossa.com` (leído automáticamente del archivo `CNAME`).
   - Cuando el chequeo DNS aparezca en verde, marca **Enforce HTTPS**.

## Personalizaciones recomendadas después de publicar
1. **Tu fotografía:** Guarda tu foto profesional como `assets/foto-kevin.jpg` (proporción vertical 4:5 idealmente). Mientras no exista, el sitio muestra automáticamente tu tarjeta editorial `KS`.
2. **Newsletter (Club de Datos y Decisiones):** Crea una cuenta gratuita en Beehiiv, Kit o Brevo y pega la URL del formulario en `<form id="newsletterForm" action="...">` dentro de `index.html`.
3. **Formulario de Bachué Labs:** Crea un endpoint gratuito en Formspree o Web3Forms y pégalo en `<form id="b2bForm" action="...">` dentro de `bachue-labs/index.html`.
4. **Migración de apps:** Cuando transfieras repositorios como `calculadora-distribuciones` desde `kevinrealg` a `kevinsossa-apps` y actives GitHub Pages en ellos, quedarán publicados automáticamente en `https://kevinsossa.com/calculadora-distribuciones/`.
