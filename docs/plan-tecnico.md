# DARK MUSCLE CONTENT FACTORY 24/7/365 — Plan técnico

Sistema de producción de carruseles educativos de Instagram para **@alexeymbonafau**.
Identidad: premium, negro / rojo oscuro / blanco, tipografía bold editorial.
Temática: bodybuilding, hipertrofia y ciencia del entrenamiento, en español.

> **Regla absoluta del sistema:** nada se publica ni se programa sin la autorización
> de Alexey. Todo el contenido nace como borrador y solo sale tras su aprobación.

---

## 1. Arquitectura del sistema

El sistema funciona como una cadena de 7 fases. Cada fase deja un registro escrito
antes de pasar a la siguiente, para que cualquier error se pueda rastrear.

```
1 INVESTIGACIÓN → 2 VERIFICACIÓN → 3 PRODUCCIÓN → 4 REVISIÓN DE ALEXEY
                                                          ↓ (solo con su OK)
7 OPTIMIZACIÓN ← 6 ANALÍTICA ← 5 PUBLICACIÓN / PROGRAMACIÓN
```

### Fase 1 — Investigación de temas (diaria)
- Búsqueda web y social de temas con potencial de interacción: hipertrofia,
  técnica, nutrición, mitos, programación, recuperación y suplementación educativa.
- Cada tema candidato se anota en `hidden_files/registro-temas.md` con ángulo,
  gancho y fuente fiable **antes** de producirlo.
- El registro actúa como memoria anti-repetición: un tema ya producido no se
  repite; solo puede volver con un ángulo nuevo y tras un mínimo de 90 días.

### Fase 2 — Verificación científica
- Cada afirmación del carrusel debe apoyarse en una fuente citable: metaanálisis,
  revisiones sistemáticas o posicionamientos oficiales (PubMed, revistas de
  ciencias del deporte, ISSN, ACSM).
- Se descartan blogs sin respaldo, afirmaciones absolutas ("siempre", "nunca",
  "garantizado") y promesas de resultados.
- Las fuentes quedan escritas en el `caption.md` de cada carrusel.
- Sin consejos médicos peligrosos: nada de fármacos, diuréticos, deshidratación
  ni manipulaciones extremas. Suplementación solo en clave educativa general.

### Fase 3 — Producción del carrusel
- 6–8 diapositivas en formato 4:5 (1080 × 1350 px), el formato que el conector
  de Instagram acepta para carruseles.
- Estructura fija: portada con gancho → 4–6 diapositivas educativas →
  cierre con llamada a la acción (guardar, comentar, compartir).
- Imágenes generadas con IA (fondos premium de gimnasio/culturismo sin caras
  reconocibles) y composición tipográfica controlada para que el texto sea
  exacto, legible en móvil y sin errores ortográficos.
- Caption lista para copiar: descripción, llamada a la acción, 15–20 hashtags
  (mezcla de nicho en español e inglés) y fuentes. Máximo 2.200 caracteres.
- Control de calidad con `files/checklist-calidad.md` antes de entregar el borrador.

### Fase 4 — Revisión de Alexey (puerta de control)
- Alexey recibe el borrador completo: diapositivas + caption + fuentes.
- Puede aprobar, pedir cambios o descartar. Sin su OK, el carrusel no avanza.
- Los cambios pedidos se aplican y el borrador vuelve a revisión.

### Fase 5 — Publicación / programación (solo tras aprobación)
- Con el OK de Alexey, el conector de Instagram publica el carrusel o lo
  programa con fecha y hora concretas.
- **Cada publicación requiere su tarjeta de aprobación**: no existe publicación
  automática sin ese paso, ni siquiera para contenido ya revisado en bloque.
- Instagram impone un límite diario de publicación por cuenta; el calendario
  propuesto (4–5 publicaciones/semana) queda muy por debajo de ese límite.

### Fase 6 — Analítica
- Tras publicar, se leen los insights de la publicación y de la cuenta vía el
  conector: alcance, guardados, compartidos, comentarios y nuevos seguidores.
- Los guardados y compartidos son la métrica reina en contenido educativo:
  indican utilidad real, no solo visibilidad.
- Revisión a las 24 h, 72 h y 7 días de cada publicación.

### Fase 7 — Optimización
- Informe semanal: qué temas, ganchos y formatos rindieron mejor.
- Los temas ganadores generan series derivadas (parte 2, errores comunes,
  aplicación práctica) sin repetir el mismo contenido.
- El registro de temas se actualiza con el rendimiento de cada carrusel.

---

## 2. Capacidades reales y límites (auditoría 2026-12-14)

| Capacidad | Estado | Detalle |
|---|---|---|
| Instagram conectado | ✅ | Cuenta profesional @alexeymbonafau |
| Publicar carruseles | ✅ | 2+ archivos, 4:5 1080×1350, vía conector |
| Programar publicaciones | ✅ | Con fecha/hora vía conector |
| Editar/cancelar programados | ⚠️ | El conector no puede listarlos ni cancelarlos; se gestionan en la app de Instagram |
| Aprobación por publicación | 🔒 | Cada publicación exige la tarjeta de aprobación de Alexey |
| Límite diario de Instagram | ⚠️ | Existe un tope diario por cuenta; la cadencia propuesta no lo roza |
| Analítica | ✅ | Insights por publicación y de cuenta vía conector |
| Generación de imágenes IA | ✅ | Fondos premium; texto compuesto con tipografía controlada |
| Almacenamiento | ✅ | Workspace persistente; Google Drive como espejo opcional |
| Automatización programada | ✅ | Trabajos diarios/semanales que producen y reportan |
| Investigación | ✅ | Búsqueda web y social para temas y tendencias |

**Nota de estado:** el 2026-12-14 los trabajos programados están pausados por
cuota hasta las 21:50 CET y se reanudan solos. Ningún borrador se pierde por ello.

### Lo que el sistema NO hace (y no debe prometer)
- No publica nada sin autorización inicial y aprobación por publicación.
- No garantiza resultados físicos ni de crecimiento de la cuenta.
- No da consejos médicos personalizados.
- No usa la foto de Alexey ni caras reconocibles en las imágenes generadas.

---

## 3. Flujo de errores y reintentos seguros

1. **Verificar antes de reintentar.** Si una publicación falla o el resultado es
   ambiguo, primero se comprueba en la cuenta si el contenido llegó a publicarse.
   Nunca se republica a ciegas: un duplicado es peor que un retraso.
2. **Un solo reintento automático** por fallo transitorio (red, timeout). Si
   vuelve a fallar, el sistema se detiene y avisa a Alexey con el error exacto.
3. **Aprobación denegada = parada total.** Si Alexey deniega una tarjeta, ese
   contenido no se reintenta ni se reformula sin que él lo pida.
4. **Errores de contenido** (dato mal citado, falta ortográfica, imagen defectuosa):
   el carrusel vuelve a la fase 3, se corrige y pasa de nuevo por revisión.
5. **Registro de incidentes:** cada fallo queda anotado en
   `hidden_files/registro-publicaciones.md` con fecha, causa y resolución.

---

## 4. Estructura de carpetas

```
goals/dark-muscle-content-factory-24-7-365/
├── files/                          ← documentos para Alexey
│   ├── plan-tecnico.md             ← este plan
│   ├── calendario.md               ← calendario de 4 semanas
│   ├── checklist-calidad.md        ← control de errores
│   └── carrusel-001/
│       ├── slide-01.png … slide-07.png
│       └── caption.md
└── hidden_files/                   ← registros internos del sistema
    ├── registro-temas.md           ← memoria anti-repetición
    ├── registro-publicaciones.md   ← qué salió, cuándo y cómo rindió
    └── assets/                     ← fondos e imágenes generadas
```

Cada carrusel nuevo crea su carpeta `files/carrusel-NNN/` con el mismo patrón.

---

## 5. Cadencia propuesta (a confirmar por Alexey)

- **Producción:** 1 borrador nuevo al día (investigación + carrusel + caption),
  listo para revisión. Producción diaria no significa publicación diaria.
- **Publicación:** 4–5 carruseles por semana (p. ej. lunes, martes, jueves,
  viernes y domingo), en horario de máxima actividad de su audiencia.
- **Revisión de Alexey:** en bloque, 2 veces por semana, para aprobar los
  borradores de los días siguientes sin interrumpir su día a día.
- **Analítica:** informe semanal con los 3 mejores y 3 peores contenidos y
  las decisiones de optimización para la semana siguiente.

La cadencia se ajusta tras las primeras 2 semanas según los datos reales de
alcance, guardados y tiempo de revisión disponible.

---

## 6. Integraciones adicionales (opcionales, ninguna obligatoria)

- **Google Drive como espejo:** copia de seguridad de los carruseles finales
  para que Alexey los tenga también en su nube. Opcional.
- **Nada más es necesario para arrancar:** Instagram, imágenes IA, analítica,
  almacenamiento y automatización ya están conectados y verificados.

---

## 7. Arranque

1. ✅ Base construida: plan, registro de temas, primer carrusel en borrador,
   calendario y checklist.
2. ⏳ Alexey revisa el carrusel 001 y confirma la cadencia.
3. ⏳ Con su autorización inicial, se activan los trabajos programados de
   producción diaria y el ciclo revisión → publicación → analítica.
