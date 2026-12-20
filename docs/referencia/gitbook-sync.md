# Sincronización con GitBook

Este repositorio ya incluye la configuración necesaria para conectarse con **GitBook** mediante **Git Sync**:

* `.gitbook.yaml` en la raíz del repositorio apunta a `./docs/` (`README.md` y `SUMMARY.md`).
* `docs/SUMMARY.md` define el árbol de navegación lateral del sitio.

## Pasos para publicar el sitio en GitBook

1. Ingresá a [app.gitbook.com](https://app.gitbook.com/) e iniciá sesión.
2. Creá un nuevo **Space** (o abrí uno existente).
3. En el panel superior del Space, seleccioná **Configure Git Sync** (o **Settings → Git Sync**).
4. Elegí **GitHub** como proveedor, autorizá la app de GitBook si es la primera vez y seleccioná el repositorio `onceArboles/puertasBarrios` y la rama `main`.
5. Seleccioná la dirección de sincronización (por ejemplo, **GitHub → GitBook** si querés que el repositorio sea la fuente de verdad, o bidireccional).
6. Confirmá la importación: GitBook leerá automáticamente `.gitbook.yaml` y `docs/SUMMARY.md` para construir el sitio.
7. Por último, hacé clic en **Share / Publish** para habilitar la URL pública del sitio.
