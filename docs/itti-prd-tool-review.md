# Revisión de usabilidad, UX y seguridad para `IttiPRDTool`

## Resumen ejecutivo
El componente tiene una base sólida (pasos claros, feedback de carga y validaciones iniciales), pero puede fortalecerse con mejoras en accesibilidad, estados de error, resiliencia de red, protección de datos sensibles y robustez del parsing. A continuación detallo recomendaciones priorizadas y acciones concretas.

---

## Usabilidad y UX (prioridad alta)

### 1) Accesibilidad (A11y) y navegación por teclado
- **Agregar `aria-live`** para mensajes de error/éxito y estados de carga (ej. en el banner de error y toast de copiado) para que lectores de pantalla anuncien cambios.
- **Añadir `aria-label`** en botones con íconos (descargar, copiar, cerrar alerta) y en el stepper para describir el paso activo.
- **Soporte de foco**: al avanzar de paso, mover foco al `h2` del nuevo paso para usuarios con teclado y lectores.
- **Inputs con `id` + `htmlFor`** para relacionar `label` e input.

### 2) Estados de carga más claros
- **Bloqueo específico de acciones**: si se está generando PRD no bloquear otras secciones visibles, o mostrar un overlay por sección en lugar de bloquear todo.
- **Indicadores por acción**: mostrar “Analizando plan…”, “Generando PRD…”, “Generando épicas…” en el botón correspondiente.

### 3) Gestión de errores consistente
- **Clasificar errores** por tipo (red, timeout, respuesta inválida) y dar mensajes con próximo paso (“Reintentar”, “Revisar conexión”).
- **Persistir error hasta acción**: no limpiar automáticamente si el usuario no lo cerró.

### 4) Mejoras del flujo
- **Evitar pasos fraccionados con decimales**: usar un enum o string (`"plan" | "validate" | "context" | "prd" | "epics" | "prototype"`) mejora legibilidad y evita errores.
- **Prevalidación local** del plan: si `planInput` es muy corto o no tiene secciones clave, sugerir ejemplos (tooltips o bloque de plantilla).

---

## UX de contenido y confiabilidad

### 5) Plantillas/ayudas en inputs
- Proveer **plantilla breve** en el placeholder del plan (con bullets de objetivo, alcance, métricas) para mejorar la calidad de la entrada.
- Incluir **contador de palabras** y sugerencias cuando el texto es demasiado corto.

### 6) Persistencia de trabajo
- **Guardar borradores localmente** (si el entorno lo permite) usando `localStorage` o almacenamiento seguro **solo si** hay consentimiento explícito y toggle de “Guardar borrador local”.
- Alternativa segura: permitir **exportar/importar JSON** de la sesión.

---

## Seguridad (prioridad alta)

### 7) Protecciones para llamadas externas
- **No exponer API keys en el cliente**: mover la llamada a un backend seguro que inyecte la clave; en frontend solo llamar a tu API.
- **Rate limiting y debouncing** en botones para prevenir spam o múltiples requests.
- **Timeouts visibles**: si expira, mostrar CTA para reintentar.

### 8) Sanitización y parsing robusto
- **`sanitizeInput` es útil**, pero podría:
  - Normalizar unicode y remover caracteres invisibles (zero-width) usados en prompt injection.
  - Permitir una **lista de palabras prohibidas configurable**, y loggear el motivo.
- **Parsing resiliente** del JSON de validación:
  - `try/catch` dedicado para parseo.
  - Si falla, mostrar error controlado y permitir avanzar.
  - Verificar estructura con validación ligera (ej. zod) en lugar de confiar en strings.

### 9) Validación de código generado
- **No depender solo de regex**: combinar validación de AST (esbuild/babel) o un linter dedicado para detectar APIs peligrosas.
- **Bloquear descarga** si `validateGeneratedCode` falla (actualmente muestra warning pero permite continuar).

---

## Estabilidad y rendimiento

### 10) Cancelación real de requests
- Usar un **mapa de AbortController** por acción para cancelar si el usuario inicia otro request (ej. doble click).
- Si `fetch` falla por abort, no reportarlo como error “genérico”.

### 11) Reintentos controlados
- Añadir **reintento automático** con backoff (1-2 intentos) en fallos de red transitorios.

### 12) Control de tamaño de salida
- Validar tamaño de `prdOutput` y `epicsOutput` antes de renderizar (evitar UI “congelada”).
- Considerar **renderizado virtual** o plegado de secciones extensas.

---

## Observaciones adicionales

- **`alignmentSummary` y `ittiContext`**: `alignmentSummary` no se usa; eliminar o implementar.
- **Mensajes consistentes**: unificar lenguaje (ej. “Épicas” vs “Epics” y “PRD” vs “Producto”).
- **CSV de épicas**: si se exige “CSV para importar”, mostrarlo como bloque separado con botón específico.
- **Internacionalización**: preparar strings en un diccionario por idioma.

---

## Recomendaciones de implementación rápida (top 5)
1. Cambiar `step` a enum/string y mover `h2` con `ref` + `focus()` al avanzar.
2. Añadir `aria-live` y `aria-label` en alertas/acciones clave.
3. Mover llamadas a `api.anthropic.com` a un backend seguro (no exponer API key).
4. Mejorar parsing JSON con `try/catch` y fallback.
5. Bloquear descarga de prototipo cuando falle `validateGeneratedCode`.
