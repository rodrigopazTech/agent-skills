# Agent Skills — Rodrigo Paz

Colección personal de **Agent Skills** reutilizables, compatibles con [`skills.sh`](https://skills.sh) y Antigravity.

## Skills incluidas

| Skill | Ruta | Descripción |
|---|---|---|
| `course-architect` | [`skills/course-architect/SKILL.md`](./skills/course-architect/SKILL.md) | Planifica, estructura y prepara cursos técnicos y clases prácticas basadas en fuentes oficiales vigentes (ramas `main` vs `preparacion`, código probado en vivo con comentarios QUÉ/CÓMO/POR QUÉ, diagramas Excalidraw, `README.md` y `guion.md`). |
| `escribir-merge-requests` | [`skills/escribir-merge-requests/SKILL.md`](./skills/escribir-merge-requests/SKILL.md) | Redacta y revisa descripciones de PR y MR en español, con contexto, comportamiento, pruebas y pendientes. |

## Cómo instalar estas skills en cualquier proyecto

```bash
npx skills add rodrigopazTech/agent-skills
```

Para instalar una skill específica:

```bash
npx skills add rodrigopazTech/agent-skills --skill course-architect
npx skills add rodrigopazTech/agent-skills --skill escribir-merge-requests
```

## Cómo agregar una nueva skill a este repositorio

1. Crea una carpeta nueva dentro de `skills/<nombre-de-la-skill>/`.
2. Agrega un archivo `SKILL.md` con frontmatter YAML (`name` y `description`).
3. Haz commit y `git push origin main`.
