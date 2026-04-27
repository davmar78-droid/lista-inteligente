# Lista Inteligente

App web (PWA) para gestionar listas con recordatorios. Pensada para iPhone — se instala como app y exporta recordatorios al sistema nativo de Apple.

## Características

- Crea listas ilimitadas (compra, maleta, tareas, lo que quieras).
- Añade items con fecha y hora opcional.
- **Notificaciones del navegador** que suenan en el iPhone cuando la web está instalada como PWA.
- **Exportar a Recordatorios de Apple**: descarga un archivo `.ics` que el iPhone abre directamente en la app Recordatorios o Calendario, con alarma nativa garantizada.
- Funciona offline (service worker).
- Modo oscuro automático.
- Datos guardados localmente en el dispositivo (no se sube nada a ningún servidor).

## Cómo usarla en el iPhone

1. Abre la URL de la app en **Safari** (no Chrome).
2. Pulsa el botón **Compartir** (cuadrado con flecha hacia arriba).
3. Selecciona **Añadir a pantalla de inicio**.
4. Aparecerá el icono del papel y boli en tu pantalla de inicio.
5. Al abrir desde ahí funciona como app a pantalla completa.

Para los recordatorios:
- **Notificaciones del navegador**: pulsa "Activar" cuando aparezca el banner. iOS 16.4+ las admite si la app está instalada en pantalla de inicio.
- **Recordatorios nativos** (más fiables): pulsa "Exportar a iPhone" en cualquier lista. Se descarga un `.ics` que al abrirlo añade los items a la app Recordatorios o Calendario de Apple, con alarma garantizada.

---

## Subir a GitHub y desplegar en Vercel

### 1. Subir a GitHub

Si tienes Git instalado en tu Mac mini:

```bash
cd ruta/a/lista-inteligente
git init
git add .
git commit -m "Versión inicial"
git branch -M main
git remote add origin https://github.com/davmar78-droid/lista-inteligente.git
git push -u origin main
```

Antes necesitas crear el repositorio vacío en GitHub:
1. Ve a https://github.com/new
2. Nombre: `lista-inteligente`
3. Visibilidad: público o privado, lo que prefieras
4. **No** marques "Initialize with README"
5. Crear

Si prefieres no usar línea de comandos, en GitHub puedes pulsar "uploading an existing file" y arrastrar todos los archivos.

### 2. Desplegar en Vercel

1. Entra en https://vercel.com con tu cuenta.
2. Pulsa **Add New** → **Project**.
3. Elige el repositorio `lista-inteligente` de GitHub.
4. Vercel detecta que es estático automáticamente. Deja todo por defecto.
5. Pulsa **Deploy**.

En 1-2 minutos tendrás una URL tipo `https://lista-inteligente.vercel.app`.

Cada vez que hagas `git push` a la rama `main`, Vercel volverá a desplegar automáticamente.

### 3. Dominio personalizado (opcional)

En el panel de Vercel del proyecto → **Settings** → **Domains** puedes conectar un dominio propio si lo tienes.

---

## Estructura

```
lista-inteligente/
├── index.html         # App completa (HTML, CSS, JS en un solo archivo)
├── manifest.json      # Manifiesto PWA
├── sw.js              # Service worker (offline)
├── icon-180.png       # Icono iPhone (apple-touch-icon)
├── icon-192.png       # Icono PWA estándar
├── icon-512.png       # Icono PWA grande
├── icon-512-maskable.png
├── favicon.png
├── vercel.json        # Configuración Vercel
└── README.md
```

## Notas técnicas

- Toda la lógica está en un único `index.html` para simplicidad.
- Datos persistidos con `localStorage`.
- Recordatorios programados con `setTimeout` mientras la pestaña está abierta + notificación nativa al disparar.
- Generación de `.ics` (RFC 5545) para integración con Recordatorios y Calendario de Apple.
