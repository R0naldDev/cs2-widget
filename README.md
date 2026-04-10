# CS2 Stream Stats Widget

Widget de streaming para OBS que muestra stats de CS2 Premier + FACEIT en tiempo real.

## Features

- **Premier Elo** con colores por rango (Leetify API)
- **FACEIT Level, Elo** con iconos de nivel y barra de progreso
- **K/D Ratio, Win Rate**
- **Historial de partidas combinado** (Premier + FACEIT, ordenadas por fecha)
- **W/L del día** combinado
- **Avatar y bandera** del jugador
- **Customizer** para configurar y generar URL del widget
- Auto-refresh configurable
- Fondo transparente para OBS

## Requisitos

- Cuenta en [leetify.com](https://leetify.com) vinculada a Steam
- [Matchmaking Share Code](https://help.steampowered.com/en/wizard/HelpWithGameIssue?appid=730&issueid=128) configurado en Leetify
- Steam64 ID (encuéntralo en [steamid.io](https://steamid.io))

## Deploy en GitHub Pages

1. Crea un repositorio nuevo en GitHub
2. Sube los archivos (`index.html`, `widget/index.html`)
3. Ve a **Settings → Pages**
4. En Source selecciona **Deploy from a branch**
5. Selecciona la rama `main` y carpeta `/ (root)`
6. Guarda y espera ~1 minuto
7. Tu widget estará en `https://tu-usuario.github.io/tu-repo/`

### Dominio personalizado

Para usar un dominio propio (ej: `widget.tudominio.com`):

1. En **Settings → Pages → Custom domain**, escribe tu dominio
2. En tu DNS, agrega un registro CNAME:
   - Nombre: `widget` (o el subdominio que quieras)
   - Valor: `tu-usuario.github.io`
3. Espera propagación DNS (~10 min)
4. Activa **Enforce HTTPS**

## Uso

1. Abre el customizer (página principal)
2. Ingresa tu Steam64 ID
3. Configura las opciones
4. Copia la URL generada
5. En OBS → Browser Source → pega la URL
6. Ancho: 520, Alto: 150

## Parámetros

| Parámetro | Default | Descripción |
|-----------|---------|-------------|
| steamId | — | Steam64 ID (requerido) |
| avatar | 1 | Mostrar avatar |
| premier | 1 | Mostrar Premier Elo |
| faceit | 1 | Mostrar FACEIT |
| kd | 1 | Mostrar K/D |
| winrate | 1 | Mostrar Win% |
| matches | 1 | Mostrar historial |
| daily | 1 | Mostrar W/L del día |
| progress | 1 | Barra progreso FACEIT |
| matchCount | 8 | Cantidad de partidas |
| refresh | 60 | Intervalo refresh (seg) |
| opacity | 0.85 | Opacidad del fondo |

## Data

- Premier Elo, partidas matchmaking: [Leetify Public API](https://api-public-docs.cs-prod.leetify.com/)
- FACEIT Level, Elo, K/D, partidas: [FACEIT Data API](https://docs.faceit.com/docs/data-api/data)
