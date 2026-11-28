# Cómo seguir con ADia desde otra cuenta de Claude

## Qué hay en esta carpeta

| Archivo o carpeta | Para qué sirve |
|---|---|
| `CONTEXTO-PARA-CLAUDE.md` | Le explica a Claude todo el proyecto. Es lo más importante. |
| `version-github/` | La app que está publicada en GitHub (última versión). |
| `version-claude/aldia-claude.html` | La versión que vive dentro de Claude (con Gmail). |
| `documentos/` | La guía en PDF y el resumen en Word. |

## Pasos en la cuenta nueva

1. Entra a Claude con la otra cuenta.
2. Recomendado: crea un **Proyecto** (por ejemplo «ADia») y sube a sus archivos `CONTEXTO-PARA-CLAUDE.md`, `version-github/index.html` y `version-github/sw.js`. Así Claude los tendrá en cada conversación.
   Si no usas Proyectos, adjunta esos mismos archivos en el primer mensaje.
3. Escribe este primer mensaje:

> Estoy continuando el desarrollo de mi app ADia que empecé en otra cuenta. Lee CONTEXTO-PARA-CLAUDE.md y los archivos adjuntos. Trabaja sobre version-github/index.html. Cuando cambies algo, dame los archivos actualizados para subirlos a GitHub y recuerda aumentar la versión en sw.js. Lo próximo que quiero es: [escribe aquí tu siguiente cambio]

4. Para cada cambio, Claude te dará `index.html` y `sw.js` nuevos. Súbelos a tu repositorio de GitHub (Add file → Upload files → Commit changes).

## Lo que NO se pasa a la cuenta nueva

- **Esta conversación:** no se puede mover entre cuentas. Por eso existe `CONTEXTO-PARA-CLAUDE.md`.
- **La app dentro de Claude y sus datos:** el artifact y lo que guardaste en él se quedan en la cuenta actual. Si quieres la versión con Gmail en la cuenta nueva, pide a Claude que publique `version-claude/aldia-claude.html` como artifact; empezará vacía.
- **Tus datos de la versión GitHub:** no dependen de Claude. Están en tu teléfono y siguen ahí.

Tu GitHub (repositorios `Aldia` y `NEXOSALDO`) no cambia: sigues usando la misma cuenta de GitHub.
