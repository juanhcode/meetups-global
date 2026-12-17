# AWS Community Global

Estadísticas 2026 de los grupos de la comunidad AWS (Student Builder Groups y User Groups) en todo el mundo:
grupos, meetups realizados, alcance (RSVP confirmados) y miembros, con filtros por tipo, continente y país.

Sitio: https://awscommunity.live/

> Proyecto comunitario independiente. No está afiliado, respaldado ni patrocinado por Amazon Web Services.
> AWS y los nombres relacionados son marcas de Amazon.com, Inc. o sus afiliadas.

## Cómo funciona

- `scrape_global.py` descubre grupos con "AWS" en el nombre usando la API GraphQL pública de Meetup (sin login),
  descarga sus eventos pasados de 2026 y el total de miembros.
- Genera `output/global_grupos_2026.json`, `output/global_eventos_2026.csv` y `index.html` (versión anterior, a partir de `template.html`).
- La cobertura es de mejor esfuerzo: la búsqueda de Meetup devuelve máximo 200 resultados por consulta,
  así que se consulta desde ~270 ciudades con varias frases. Puede faltar algún grupo que nunca haya aparecido.
- Como la búsqueda no devuelve siempre los mismos grupos, cada corrida suma los ya conocidos de la corrida anterior
  y solo descarta los que Meetup confirma que ya no existen (o que dejaron de llevar "AWS" en el nombre).

## Uso

```bash
python3 scrape_global.py   # ~8 minutos; solo usa la librería estándar (certifi es opcional)
python3 -m http.server 8000   # ver en http://localhost:8000
```

Opcionalmente, si existe `../meetups-latam/output/latam_grupos_2026.json`, se unen esos grupos a los descubiertos.

## Web

La interfaz está en `web/` (Vite + React): globo 3D, filtros, estadísticas y explorador de grupos. Ver `web/README.md`.

```bash
python3 web/scripts/prepare_data.py   # datos de output/ → web/public/data/
cd web && npm install && npm run dev  # http://localhost:5173
```

## Despliegue (S3 + CloudFront)

Automático con GitHub Actions al hacer merge a `main` y cada día con datos nuevos. Configuración única: `docs/DESPLIEGUE.md`.

Manual:

```bash
cp .deploy.env.example .deploy.env   # completar con tu perfil, bucket y distribución
./deploy.sh                          # compila web/ y publica web/dist
```

## Notas sobre los datos

- Alcance = suma de RSVP "yes" de eventos PAST de 2026, no asistencia física verificada.
- Miembros = total actual de cada grupo (`stats.memberCounts.all`).
- Desde diciembre de 2026 la API anónima de Meetup devuelve los RSVP en 0 y no expone la lista de miembros.
  Los asistentes se leen de la página pública de cada evento y se guardan en `output/cache_asistentes.json`,
  así que solo se consultan los eventos nuevos. La métrica de miembros nuevos del año se retiró: ya no se puede obtener sin login.
- Los datos son públicos de Meetup y se muestran agregados por grupo.
