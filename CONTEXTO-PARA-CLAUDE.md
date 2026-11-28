# Contexto del proyecto ADia (para continuar el desarrollo)

> Para Claude: este archivo resume una conversación anterior en otra cuenta. Úsalo como punto de partida. El usuario escribe en español, no es programador y prefiere instrucciones paso a paso, cortas y claras. Antes de cambiar o reemplazar archivos, avísale y confirma.

## 1. Qué es ADia

App personal para anotar gastos e ingresos del mes, marcar cada gasto como pagado con un toque y ver siempre cuánto queda de los ingresos. Existe en dos versiones con el mismo diseño:

| | Versión GitHub (principal) | Versión Claude (artifact) |
|---|---|---|
| Archivo | `version-github/index.html` + `sw.js` + `manifest.json` + íconos | `version-claude/aldia-claude.html` |
| Dónde corre | GitHub Pages, instalable como PWA | Artifact publicado en claude.ai |
| Datos | `localStorage` del teléfono | Runtime de artifacts (`window.claude.use("db")`) |
| Gmail | No | Sí (MCP Gmail + `sample`) |
| Respaldos | Sí (exportar/importar JSON) | No |

Publicación actual: https://zbnwv9y4r9-sketch.github.io/Aldia/ (usuario de GitHub `zbnwv9y4r9-sketch`, repositorios `Aldia` y `NEXOSALDO`, ambos públicos, Pages desde `main` / root).

## 2. Funciones actuales

- **Pestañas:** Gastos, Ingresos, Historial (la versión Claude tiene además Correo).
- **Gastos:** categorías predeterminadas `Agua`, `Luz`, `Teléfono`; el usuario agrega otras con «+ Otra categoría» (se guardan en `settings.customCats`). Monto, fecha (hoy si se ve el mes actual, si no el día 1 del mes visto; la fecha decide el mes donde se guarda), nota opcional.
- **Pagar:** círculo a la izquierda alterna `paid` y guarda `paidOn` (fecha de hoy). Lista «Por pagar» y «Pagados».
- **Editar:** tocar el nombre → Editar → el formulario se llena; si cambia el mes de la fecha, el gasto se mueve de mes.
- **Eliminar:** basurero a la derecha (gastos e ingresos); primer toque muestra «¿Eliminar?», segundo toque borra; se desarma a los 4 s.
- **Ingresos:** descripción, tipo `fijo`/`eventual`, monto, fecha.
- **Resumen fijo abajo:** «Te queda de tus ingresos» = ingresos − pagado (rojo si negativo), barra pagado/ingresos, y Ingresos / Total pagado / Por pagar.
- **Copiar mes anterior:** si el mes visto no tiene gastos y el anterior sí, ofrece copiar sus gastos como no pagados (fechas ajustadas al nuevo mes) y los ingresos fijos.
- **Historial:** buscar un mes, total pagado e ingresos del año, lista mes por mes (tocar abre el mes). En la versión GitHub incluye la tarjeta **Respaldo**.
- **Código de entrada:** PIN de 4–6 dígitos con teclado propio; se guarda `{salt, hash}` con `SHA-256(salt + ":" + pin)`. Botón Bloquear, bloqueo automático tras 2 min en segundo plano, 5 errores → espera 30 s, enlace «Cambiar código de entrada». Sin recuperación.
- **Fondos:** atributo `data-skin` en `<html>`: `sencillo` (sin atributo, con modo claro/oscuro), `deportivo`, `ejecutivo`, `gamer`. Se guarda en `settings.skin` y se replica en `localStorage["isalie-skin"]` para aplicarlo antes de cargar.
- **Correo (solo Claude):** pestaña para escribir correo y remitentes del banco, casilla «revisar al abrir», aviso de privacidad, `search_threads` + `get_message` de Gmail vía MCP, extracción con `sample.json` y propuestas que el usuario confirma o ignora.

## 3. Modelo de datos

Documento por mes `m-YYYY-MM`:

```json
{
  "month": "2026-11",
  "expenses": [{"id": "x", "category": "Luz", "amount": 85, "date": "2026-11-02", "note": "", "paid": true, "paidOn": "2026-11-02", "source": "correo"}],
  "incomes":  [{"id": "y", "desc": "Sueldo", "amount": 2500, "type": "fijo", "date": "2026-11-01"}],
  "paidTotal": 85, "plannedTotal": 85, "incomeTotal": 2500
}
```

Otros documentos: `settings` = `{customCats:[], skin}`, `lock` = `{salt, hash}`, `mail` (solo Claude) = `{email, senders, autoCheck, connected, lastCheck, seen:[], pending:[]}`.

- **Versión GitHub:** claves de `localStorage` con prefijo `gm:` (`gm:m-2026-11`, `gm:settings`, `gm:lock`). Respaldo JSON: `{app:"AlDia", version:1, fecha, datos:{"m-2026-11":{...}, "settings":{...}}}` (sin `lock`).
- **Versión Claude:** colección privada `data/users/{uid}` del runtime de artifacts, con los mismos nombres de documento. Capacidades declaradas al publicar: `db`, `user`, `mcp` (`Gmail`: `search_threads`, `get_message`) y `sample`. El objeto `Store` del código abstrae ambos modos (`db` o `local`).

## 4. Detalles técnicos

- Un solo archivo HTML con CSS y JS en línea, sin frameworks. Fuentes de Google: Figtree (base), Barlow Condensed, Cormorant Garamond, Orbitron (fondos).
- Colores como variables CSS en `:root`; los fondos sobrescriben variables con `:root[data-skin][data-skin="…"]`.
- PWA: `manifest.json` (scope `./`), `sw.js` con caché versionada. **Versión actual de caché: `adia-v3`. En la próxima publicación subir a `adia-v4`.**
- Para actualizar GitHub: subir `index.html` (y `sw.js` con la versión aumentada) con Add file → Upload files → Commit changes.
- Los repositorios `Aldia` y `NEXOSALDO` están en el mismo dominio, así que comparten el `localStorage` del teléfono.

## 5. Decisiones tomadas

- Los datos de la versión GitHub nunca salen del teléfono; no hay servidor.
- Los pagos detectados por correo siempre requieren confirmación manual.
- Con GitHub Pages gratis no se puede restringir quién abre la app; cada persona tiene datos y código propios.
- Nombre final: **ADia** (antes «Isalie»; luego «AlDía», renombrada a ADia el 2026-11-26).

## 6. Pendientes e ideas

1. Decidir si renombrar la app a **NexoSaldo**.
2. Botón en la versión Claude para exportar los datos en el formato de respaldo de la versión GitHub.
3. Versión con usuarios aprobados por el dueño (por ejemplo Vercel + Supabase con lista de invitados).
4. Lectura de correos de Gmail fuera de Claude (OAuth de Google en modo de prueba + servidor con la API de Anthropic o reglas por banco).

## 7. Documentos existentes

- `documentos/AlDia-Guia-de-uso.pdf`: guía «para Dummies» de 13 páginas con capturas (versión GitHub).
- `documentos/AlDia-Resumen-del-proyecto.docx`: resumen de toda la conversación.
