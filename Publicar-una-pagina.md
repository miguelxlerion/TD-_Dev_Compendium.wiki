# Publicar una página

## HTML o PDF suelto → recurso integrado

1. Copia `mi-guia.html` en `content/` (PDFs en `docs/`). Sin espacios ni tildes.
2. Pulsa **⟳ Re-escanear** en la plataforma (o `npm run manifest` por terminal).
3. Si trae imágenes remotas: `npm run imagenes` para fijarlas en `content/img/`.
4. Listo — aparece sola con título, descripción, categoría y etiquetas detectadas.

## Cómo detecta la categoría

`tools/build-manifest.py` lee el `<title>`, el primer párrafo y las palabras clave
para asignar categoría, descripción y etiquetas. Si corrige algo a mano en
`content/manifest.json`, las regeneraciones futuras lo respetan.

## Destacar una página

Añade `"featured": true` a su entrada del manifest y regenera: aparecerá en
**Fragmentos del código**, la portada de la plataforma.
