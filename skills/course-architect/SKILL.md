---
name: course-architect
description: >-
  Planifica, estructura y prepara cursos técnicos y clases prácticas de cualquier
  tecnología (IA, Docker, Kubernetes, Git, Backend, etc.) basándose siempre en
  fuentes oficiales vigentes. Genera la estructura por módulos, estrategia de ramas
  Git (`main` vs `preparacion`), código/ejercicios probados en vivo con comentarios
  didácticos (QUÉ / CÓMO / POR QUÉ), diagramas Excalidraw con estilo visual
  estandarizado, `README.md` para alumnos y `guion.md` para el instructor.
  Usar cuando el usuario quiera estructurar un curso nuevo, preparar una clase,
  diseñar un temario o convertir documentación oficial en material didáctico práctico.
---

# Course Architect — Metodología para Planear y Preparar Cursos Técnicos

Esta skill guía al agente para diseñar repositorios de cursos y preparar clases técnicas prácticas de cualquier tema (Python, IA, Docker, Kubernetes, Git, Cloud, etc.) con rigor técnico, fuentes oficiales vigentes y claridad pedagógica.

---

## Principios Fundamentales (No Negociables)

1. **Fuentes oficiales primero:** Antes de escribir código o explicar una API/CLI, investiga siempre la documentación oficial o el repositorio oficial vigente. Nunca asumas que un comando, flag, modelo o estructura de respuesta sigue igual que en versiones anteriores.
2. **Verificación real en vivo (Cero código roto):** Todo ejemplo práctico (script `.py`, `Dockerfile`, manifiesto YAML de Kubernetes, comando CLI) debe ejecutarse o validarse contra las versiones reales instaladas en el entorno antes de dar la clase por terminada. Si aparecen deprecaciones, warnings o cambios de formato, documéntalos y corrígelos.
3. **Narrativa con Intención (`PROPÓSITO / POR QUÉ / PARA QUÉ / BENEFICIO`):** Nunca expliques código de forma mecánica ("aquí hay un `if`", "aquí llamamos una función"). Tanto los comentarios del código como los puntos de `guion.md` deben transmitir la **intención arquitectónica** y el **beneficio práctico** de cada pieza, respondiendo:
   - **QUÉ / CÓMO:** qué hace el bloque y cómo se escribe en la versión vigente.
   - **POR QUÉ y PARA QUÉ:** qué problema real resuelve cada línea y cada parámetro (ej. `if not os.getenv(...)` para validar antes de fallar a mitad de ejecución; `timeout` para no quedar colgado; `max_retries` para tolerar fallos de red; inspeccionar la respuesta para ver qué devolvió realmente el sistema y no ir a ciegas).
   - **ANALOGÍA CONCRETA:** conectar el concepto técnico con una imagen mental clara (ej. *el modelo es el cerebro, `create_deep_agent` es el cuerpo del robot que le da manos y memoria, `invoke()` es la orden que hace reaccionar al robot*).
4. **Aprender enseñando:** Resalta las decisiones de diseño, los errores típicos de producción y las preguntas clave que ayudan tanto al alumno como al instructor a dominar profundamente el tema.

---

## Fase 1: Estructura del Repositorio de un Curso Nuevo

Cuando el usuario inicie un curso nuevo (por ejemplo, Docker y Kubernetes), propón y configura esta estructura base:

```text
nombre-del-curso/
├── temario.md                         # Mapa público de módulos y clases
├── ESTRUCTURA_CLASE.md                # Spec de autoría (solo rama `preparacion`)
├── .gitignore                         # Limpio para el stack (secretos, cachés, .DS_Store)
├── clases/
│   ├── modulo-01-<nombre-modulo>/
│   │   ├── 01-<tema-corto>/
│   │   └── 02-<tema-corto>/
│   └── modulo-02-<nombre-modulo>/
│       └── ...
└── (archivos de entorno del stack: pyproject.toml + uv.lock, compose.yaml, etc.)
```

### Estrategia de Ramas Git
- **`main` (pública para alumnos):** solo contiene la configuración base, `temario.md` y las clases **que ya se impartieron en vivo**. Tras cada clase, el instructor sube lo escrito en vivo + `README.md` + diagrama para que los alumnos solo hagan `git pull`.
- **`preparacion` (local/privada del instructor):** contiene todas las carpetas de clases por adelantado (con `.gitkeep` en las vacías), `guion.md`, diagramas preparados y el código de referencia probado. **Nunca hacer push de `preparacion` a un repo público** si se desea evitar *spoilers* o mantener los guiones privados.

---

## Fase 2: Los 4 Entregables por Cada Clase

Cada carpeta `clases/modulo-XX-.../NN-tema-corto/` debe contener:

```text
NN-tema-corto/
├── README.md              # Guía pública del alumno (se renderiza en GitHub)
├── guion.md               # Guion privado del profesor (solo rama `preparacion`)
├── diagrama.excalidraw    # Diagrama editable para reconstruir en vivo
├── diagrama.png           # Exportación del diagrama para el README (opcional si se exporta en clase)
└── <archivos_practicos>   # Código/manifiestos ejecutables (.py, Dockerfile, .yaml, etc.)
```

### 1. `<archivos_practicos>` (Código o configuración ejecutable)
- Nombres claros en `snake_case` o estándar del stack (`Dockerfile`, `deployment.yaml`, `primer_agente.py`).
- Ejecutables desde terminal con herramientas modernas del ecosistema (`uv run`, `docker compose`, `kubectl apply`, etc.).
- Comentarios didácticos siguiendo **QUÉ / CÓMO / POR QUÉ**.
- Secretos siempre vía `.env` o variables de entorno (nunca hardcodeados).
- **Obligatorio:** probar su ejecución real y verificar que la salida sea limpia y sin errores.

### 2. `diagrama.excalidraw` (Estilo Visual y Pedagógico)
- Si están disponibles las skills `excalidraw-diagram` o `excalidraw-diagram-generator`, síguelas para asegurar JSON válido, flechas bien enlazadas y validación de encaje de texto.
- **Estética obligatoria del instructor:**
  - **Lienzo:** fondo blanco (`#ffffff`), `gridSize: 20`.
  - **Trazos:** `roughness: 1`, `fillStyle: "solid"`, `strokeWidth: 2` (`strokeWidth: 4` + `strokeStyle: "dashed"` para fronteras/contenedores principales como un Pod, Cluster o Agent Harness).
  - **Tipografía:** `Excalifont` (`fontFamily: 5`) en todo el diagrama. Jerarquía: **Títulos `36px`**, **Subtítulos/pasos `24–28px`**, **Cuerpo/etiquetas `16–20px`**.
  - **Paleta semántica:**
    - Negro (`#1e1e1e`): títulos, texto base y flechas estándar.
    - Azul (`#1971c2` / fondo `#a5d8ff` o `#e7f5ff`): flujo principal, entradas, contenedores/componentes clave.
    - Verde (`#2f9e44` / fondo `#b2f2bb`): salidas válidas, estados saludables/activos.
    - Morado (`#6741d9` / fondo `#d0bfff`): comandos, funciones, APIs, capas técnicas.
    - Naranja (`#f08c00` / fondo `#ffd8a8` o `#ffec99`): pasos numerados (`1`, `2`, `3`) y cajas de `Nota`.
    - Rojo (`#e03131` / fondo `#ffc9c9`): alertas críticas (`!`), riesgos, errores comunes o prácticas prohibidas.
    - Gris (`#868e96` / fondo `#f8f9fa` o `#ced4da`): contenedores de contexto secundario.
  - **Separación conceptual:** bloques/zonas independientes con espacio generoso para hacer zoom en vivo, pasos numerados, comparativas lado a lado y *callouts* laterales de `Nota` (naranja) y `!` (rojo).

### 3. `README.md` (Guía para el alumno)
Debe incluir:
1. **Título, Módulo y Referencia oficial** (enlace o lección exacta).
2. **Objetivo** (1–2 líneas concretas).
3. **Diagrama conceptual** (`![Diagrama](./diagrama.png)`).
4. **Conceptos clave** en viñetas concisas (incluyendo advertencias de versiones actuales).
5. **Cómo ejecutar la práctica** (comandos exactos copia-y-pega desde la raíz).
6. **Tarea práctica** con criterio claro de verificación.

### 4. `guion.md` (Guion del profesor — solo en `preparacion`)
Debe incluir:
1. **Checklist previo a clase** (rama `main`, herramientas listas, credenciales/servicios corriendo).
2. **Bloques con tiempos estimados** (Repaso/Puente → Diagrama paso a paso → Live Coding → Tarea y cierre).
3. **Orden exacto para construir o revelar el diagrama en vivo** (Paso 1 → Paso 2 → Paso 3).
4. **Checkpoints del live coding:** qué escribir primero, qué errores comunes o cambios de versión mencionar y qué resultados inspeccionar en consola.
5. **Preguntas detonadoras** para activar al grupo.

---

## Flujo de Trabajo al Preparar una Clase

1. **Leer el temario** (`temario.md`) para ubicar el objetivo, referencia oficial y tarea de la clase solicitada.
2. **Investigar la fuente oficial vigente** (docs oficiales, repo oficial o CLI `--help` / versión instalada) para confirmar sintaxis y comportamiento actual.
3. **Crear y ejecutar la práctica en vivo** (eliminar `.gitkeep` de la carpeta de la clase). Corregir cualquier warning, deprecación o cambio de API.
4. **Generar y validar `diagrama.excalidraw`** aplicando el estilo visual del instructor y comprobando que ningún texto se desborde ni tenga enlaces rotos.
5. **Escribir `README.md` y `guion.md`** incorporando los hallazgos reales de la ejecución en vivo.
6. **Confirmar entregables** con un resumen breve de archivos creados y cualquier hallazgo importante de la versión actual.
