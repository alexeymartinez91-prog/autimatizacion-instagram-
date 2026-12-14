# DARK MUSCLE SOCIAL INTELLIGENCE — Fase 1: viabilidad y arquitectura

Fecha: 2026-12-14 · Estado: Fase 1 aprobada para construir el MVP

## 1. Qué es posible hoy (verificado, no prometido)

| Capacidad | Estado real |
|---|---|
| Investigación de mercado | ✅ Búsqueda web y social sobre creadores, formatos, ganchos y tendencias; análisis de patrones sin copiar contenido ni identidades |
| Creación de carruseles | ✅ Producción completa: investigación de tema, verificación con fuentes, 6-8 diapositivas 4:5 con fondos IA y tipografía compuesta (texto exacto en español) |
| Guiones de Reel | ✅ Redacción de guion, gancho y estructura; la grabación/edición de vídeo con su físico queda fuera por decisión de Alexey |
| Publicación en Instagram | ✅ Integración oficial de Meta ya conectada (@alexeymbonafau vía Accounts Center). Publica y programa carruseles, posts y reels |
| Aprobación | ✅ Cada publicación pasa por tarjeta de aprobación de Alexey. Sin su OK no sale nada |
| Programación | ✅ Con fecha y hora futuras. Limitación: el contenido ya programado solo se edita/cancela desde la app de Instagram |
| Analítica | ✅ Insights oficiales por publicación y de cuenta: alcance, visualizaciones, guardados, compartidos, comentarios, visitas al perfil, seguidores |
| Automatización | ✅ Trabajos programados: producción diaria, investigación semanal, analítica semanal |
| Contraseña | ✅ Nunca se pide ni se almacena: la conexión es OAuth oficial de Meta |

### Límites reales que hay que conocer
- Instagram impone un **límite diario de publicación** por cuenta.
- No existe publicación 100 % desatendida: la aprobación de Alexey por publicación es un requisito de la plataforma, y además es el diseño correcto (control editorial).
- Las estadísticas de una publicación solo existen **después** de publicar; el sistema nunca inventa cifras.
- Las visualizaciones no equivalen a engagement: el sistema optimiza guardados, compartidos y comentarios.

## 2. Arquitectura del sistema

```
┌──────────────────────── DARK MUSCLE SOCIAL INTELLIGENCE ────────────────────────┐
│                                                                                  │
│  1. INVESTIGACIÓN        2. ESTRATEGIA           3. PRODUCCIÓN                   │
│  · Creadores en          · Banco de temas        · Carruseles 6-8 slides         │
│    crecimiento             anti-repetición         (fondos IA + tipografía)      │
│  · Formatos y ganchos    · Calendario editorial  · Guiones de Reel               │
│  · Tendencias y mitos    · Priorización por      · Caption + hashtags + CTA      │
│  · Datos vs hipótesis      evidencia y potencial · Checklist de calidad          │
│            │                       │                        │                    │
│            └───────────►  4. PANEL DE CONTROL  ◄────────────┘                    │
│                           · Investigaciones                                      │
│                           · Calendario                                           │
│                           · Pendientes: aprobar / rechazar                       │
│                           · Publicados                                           │
│                           · Estadísticas                                         │
│                                    │                                             │
│                           5. PUBLICACIÓN (Meta oficial)                          │
│                           · Programación con aprobación                          │
│                           · Registro de cada publicación                         │
│                                    │                                             │
│                           6. ANALÍTICA Y APRENDIZAJE                             │
│                           · Insights semanales                                   │
│                           · Qué temas/formatos funcionan                         │
│                           · Ajuste de estrategia                                 │
└──────────────────────────────────────────────────────────────────────────────────┘
```

### Módulos
1. **Investigación** (semanal): informe de mercado con datos observados separados de hipótesis; alimenta el banco de temas.
2. **Estrategia**: banco de temas con regla anti-repetición de 90 días; calendario editorial de 4 semanas; alternancia educación / culturismo / entrenamiento / mitos / curiosidades / práctico.
3. **Producción** (diaria): motor ya operativo del Content Factory — tema verificado con fuentes (PubMed, ISSN, metaanálisis), diseño premium negro/rojo, caption con CTA de guardados/compartidos/comentarios.
4. **Panel de control** (MVP en construcción): la plataforma donde Alexey consulta investigaciones, calendario, pendientes, publicados y estadísticas, y aprueba o rechaza cada publicación.
5. **Publicación**: integración oficial de Meta; programación tras aprobación; registro completo de cada publicación (fecha, tema, estado verificado).
6. **Analítica**: revisión semanal de resultados reales; los temas y ganchos que funcionan suben en prioridad.

### Rigor educativo (regla del sistema)
Toda afirmación sobre entrenamiento, anatomía, fisiología o nutrición se contrasta con fuentes fiables; se diferencia evidencia de opinión; se citan referencias en la ficha interna de cada publicación; sin promesas de resultados ni consejos médicos peligrosos. La ventaja TSAF de Alexey se convierte en contenido: anatomía aplicada, biomecánica y fisiología explicadas de forma sencilla.

## 3. Fases

- **Fase 1 (esta)**: viabilidad, arquitectura, primera investigación de mercado y MVP del panel. ✅ En marcha
- **Fase 2**: producción diaria conectada al panel (cada borrador aparece en Pendientes para aprobar/rechazar).
- **Fase 3**: analítica semanal automática con ajuste de estrategia y registro de aprendizaje.
- **Fase 4**: guiones de Reel y formatos adicionales (historias educativas, series por músculo).

## 4. Estado al 2026-12-14

- Motor de producción operativo: carrusel 001 programado para el 2026-12-15 a las 19:00 CET.
- Banco de 35 temas verificados y calendario de 4 semanas (20 carruseles).
- Primera investigación de mercado en curso.
- Panel de control MVP en construcción.
