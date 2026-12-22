---
name: escribir-merge-requests
description: Redacta o mejora descripciones de merge requests y pull requests en español. Úsala cuando el autor quiera explicar qué cambia, dónde encaja, cómo funciona y dónde debe mirar el revisor, con pruebas y pendientes respaldados por evidencia.
---

# Escribir merge requests

Escribe para una persona que necesita ubicarse antes de revisar el diff. Empieza por el cambio que podrá observar y sigue el flujo entre los componentes que importan. Ajusta el detalle al alcance del cambio y a la decisión que el autor espera de la revisión.

## Reúne la evidencia

- Identifica el MR y el alcance exacto del diff. Para una rama, confirma el origen y el destino. Si editas un MR existente, parte de su descripción actual o de la última versión disponible.
- Lee la solicitud o spec para entender el propósito. Confirma el comportamiento en el diff y sigue las llamadas o escrituras necesarias para explicarlo. Distingue la intención declarada, lo observado en el código y los resultados de pruebas ejecutadas.
- Al editar, conserva los hechos, las condiciones, las cifras, los identificadores, los enlaces y la voz del autor. Usa la primera persona para las acciones que el material atribuye al autor. Si falta evidencia, conserva la incertidumbre o señala el dato pendiente.

## Responde cuatro preguntas

1. **Qué cambia.** Resume qué pasa ahora y por qué le importa al lector. Cuando cambie un comportamiento existente, describe el resultado anterior y el nuevo con el mismo caso.
2. **Dónde encaja.** Ubica el cambio en el sistema. Nombra el módulo que inicia el flujo, dónde se decide o se guarda el resultado y quién lo usa. Explica las distinciones del dominio que evitan confusiones, como el permiso para usar una función y el registro que se modifica.
3. **Cómo funciona.** Sigue una acción concreta desde la entrada hasta el resultado. Incluye condiciones, fallas, transacciones o historial cuando expliquen el efecto. Para una prueba, indica el escenario, el resultado y el entorno si condiciona lo que se puede afirmar. Si una migración se probó en una copia y sigue pendiente en la base compartida, explica ambos estados.
4. **Dónde revisar y qué falta.** Da un recorrido corto con enlaces a símbolos, pruebas o scripts. Explica qué encontrará el revisor en cada uno. Comprueba las rutas y ancla los enlaces a una revisión cuando sea útil. Menciona conflictos, decisiones abiertas o tareas de despliegue si influyen en la revisión. Si esperas una decisión, pide una concreta.

Usa estas preguntas como guía. Un cambio pequeño puede quedar en un párrafo con una prueba y un enlace. En un cambio que cruza módulos, los encabezados ayudan al revisor a volver al punto que necesita.

## Edita y entrega

- Quita las introducciones que repiten el título, los adjetivos de relleno y las frases que anuncian el párrafo siguiente. Usa verbos concretos. Junta dos frases si repiten la misma idea. Conserva las diferencias que expliquen el comportamiento.
- Relee el texto como revisor. Comprueba que puedes seguir el flujo sin deducirlo de una lista de archivos. Contrasta los datos, los identificadores, el alcance de las pruebas y las tareas pendientes con las fuentes disponibles.
- Entrega la descripción lista para pegar cuando se pida un borrador. Si te piden actualizar un MR, usa la edición directa que esté disponible y verifica el resultado. Si la única vía requiere sumar un commit para cambiar el texto, pide autorización para ese cambio de alcance. Distingue confirmar el envío de verificar la descripción publicada.

## Ejemplo ficticio

**Qué cambia.** Al archivar un proyecto, la aplicación revoca sus invitaciones pendientes. Las invitaciones de otros proyectos siguen vigentes.

**Dónde encaja.** El módulo de Proyectos inicia el archivado. El módulo de Invitaciones guarda el estado de los enlaces y lo consulta al intentar aceptarlos.

**Cómo funciona.** El servicio archiva el proyecto y revoca las invitaciones en la misma transacción. En este ejemplo, una prueba de integración simula un fallo al revocar y verifica que el proyecto siga activo.

**Dónde revisar y qué falta.** Empieza por la operación de archivado del servicio de Proyectos y sigue la llamada al módulo de Invitaciones. La prueba de integración cubre el escenario de fallo. El cambio está pendiente de despliegue.

## Referencias

- `humanizer-zh` aporta los criterios para quitar repeticiones y conservar los hechos, la voz y el grado de certeza.
- [Understanding Code Changes](https://github.com/m-hosseinpour/agent-skills/blob/main/skills/understanding-code-changes/SKILL.md) aporta las cuatro preguntas y la organización por comportamiento y relaciones entre componentes.
