# Guía de uso

## Abrir la plataforma

1. Doble clic en `Iniciar-Plataforma.bat` (detecta puertos ocupados y usa el primero libre).
2. O por terminal: `npm run up` / `python tools/launcher.py`.
3. Se abre sola en `http://127.0.0.1:8080` (o el puerto libre indicado).

> Con doble clic directo en `index.html` funciona en modo lectura, pero el botón
> ⟳ Re-escanear no opera (`file://` bloqueado por CORS). La página lo avisa.

## Navegar

- **Temas por contexto**: el menú lateral agrupa los 14 recursos en 5 categorías.
- **Buscador** (atajo `/`): filtra por título, descripción y etiquetas — prueba con
  `xlerion`, `tiamatu`, `qte`, `clanes`.
- **Tarjetas**: `Abrir →` entra al visor, `★` guarda en favoritos, `↗` abre el original.
- **Visor**: migas de pan, recarga, pantalla completa y ficha con crónica y etiquetas.

## Botón ⟳ Re-escanear

Regenera `content/manifest.json` desde el servidor (`POST /api/regenerar`) y
actualiza la plataforma **sin recargar**. Respeta tus ediciones manuales
(badges, `featured`, categorías corregidas).
