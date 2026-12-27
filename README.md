# Mapa de lotes · Palmas del Norte

Sitio estático (sin servidor). Dos páginas:

- `index.html` → **vista para clientes**: mapa, manzanos, lista de disponibles y filtro por superficie. No permite editar.
- `admin.html` → **vista de administrador**: lo mismo más "Editar estados" y "Vista cliente". No la compartas con clientes.

## Publicar en GitHub Pages
1. Crea un repositorio y sube todo el contenido de esta carpeta (incluido `.nojekyll`).
2. Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
3. Clientes: `https://TU-USUARIO.github.io/NOMBRE-REPO/`  ·  Administrador: `.../admin.html`

## Cambiar el estado de un terreno
1. Abre `admin.html` → **Editar estados** → toca el lote y elige el estado.
2. **Descargar estado.json**.
3. En GitHub, sube ese archivo reemplazando `estado.json` (Add file → Upload files → Commit).
4. En 1–2 minutos la página de clientes se actualiza.

## Seguridad
Quien puede cambiar el estado real es quien tiene permiso de escritura en el repositorio (solo tú). `admin.html` por sí sola no publica nada: solo genera un archivo que hay que subir. Para que nadie más pueda editar, mantén el repositorio sin colaboradores.
Para que el repo no muestre tu plano a terceros, usa un repositorio privado con GitHub Pro, o acepta que el sitio es público.

## Estados
disponible · vendido · reservado · bloqueado · por_confirmar · calle · area_verde (en `estado.json`, clave = `MANZANO-NUMERO`, ej. `M-6-13`).
