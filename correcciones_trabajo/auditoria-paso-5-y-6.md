# Auditoría de los Pasos 5 y 6 — Entrega 1 (PetTracker)

**Fecha de auditoría:** 2026-12-03  
**Base normativa y de referencia:** `Rúbrica Entrega 1.md`, `ISO/IEC/IEEE 12207:2017`, `Una Introducción a CMMI` (Villagra, 2006) y plantillas modelo `02a` y `04a`.

---

## 1. Resumen de autoría y cambios revisados

Los cambios recientes correspondientes a los Pasos 5 y 6 se encuentran en el repositorio de la wiki (`entrega1-grupo-11.wiki`):

| Artefacto | Líder / Autor en commits | Estado general |
|---|---|---|
| `05a-Intro-Gestion-Riesgos.md` | Manuel Restrepo (`@manuelrestrepo23`) | Sólido y bien situado en PetTracker; requiere 4 ajustes menores de rigor normativo y formato |
| `06a-Intro-Estimacion.md` | Samuel Abreu (`@elhalconsas`) *(+ 1 ajuste menor de `@manuelrestrepo23`)* | Requiere corrección prioritaria en citas textuales de ISO 12207/CMMI, limpieza de plantilla y narrativa |
| `06b-Presupuesto-Curva-S.md` | Samuel Abreu (`@elhalconsas`) | Aritmética exacta; requiere desglose del Costo Base, enlace a `[RSG-XX]` y limpieza de formato |

> **Alcance de esta auditoría:** Se revisaron los archivos locales de la wiki y del repositorio principal. Los artefactos alojados exclusivamente en la plataforma GitHub (Issues `[RSG-XX]` y `[ACT-XX]`, *Milestones*, vistas *Registro de Riesgos* y *Roadmap* del Project, hojas internas de `Estimacion-Esfuerzos-PetTracker.xlsx` y el render visual de la Curva S) quedan listados en la sección 5 como verificación pendiente en web.

---

## 2. Auditoría del Paso 5 — `05a-Intro-Gestion-Riesgos.md`

### 2.1 Fortalezas
- **Coherencia situada en PetTracker (Componente B):** 8 categorías de riesgo (C1–C8) trazadas a `RI-01`–`RI-09`, `RNF-01`–`RNF-18`, `RF-27`–`RF-28`, paquetes de la EDT (`1.1`, `1.1.3`, `1.4.1–1.4.2`, `1.6.4`) y Etapa 3 / Integración (`6.4.8`) de `04c-Modelo-Ciclo-Vida`.
- **Consistencia cruzada:** Mantiene los umbrales de `01` y `04b` (`24 h + 6 h` de batería, `≥ 95 %` notificaciones, `0 %` pérdida en buffer de 180 registros, `SUS ≥ 80`, reemplazo de E2E por TLS 1.3 / AES-256 / anonimización) y conecta riesgos altos (`6–9`) con la reserva de contingencia del Paso 6.
- **Transparencia metodológica (§2.4):** Declara limitaciones razonadas (CMMI v1.1 sin activos organizacionales, aplicación con GG 2 y convención para registrar oportunidades en el formulario `riesgo.yml`).

### 2.2 Inconsistencias y mejoras identificadas
1. **Citas textuales truncadas en ISO/IEC/IEEE 12207:2017 (§2.2):**
   - `6.3.4.3 d.2` (línea 71) dice *"Implement risk treatment alternatives"*, omitiendo el resto de la cláusula: `"Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."`
   - `6.3.4.3 d.3` (línea 72) inicia a mitad de oración en minúscula (*"consider it a high priority and monitor it continually"*). Texto completo: `"When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed."`
   - `6.3.4.3 e.1` (línea 74) dice *"Continually monitor risks and the risk management context for changes"*, omitiendo `"and evaluate the risks when their state has changed."`
2. **Omisión de `GP 2.3` y `GP 2.10` en CMMI GG 2 (§2.3):**
   - De las 10 prácticas genéricas de `GG 2` (`GP 2.1`–`GP 2.10`), el documento incluye `GP 2.2, 2.4, 2.6, 2.7` y descarta `GP 2.1, 2.5, 2.8, 2.9`, pero **omite por completo `GP 2.3 Proveer Recursos` y `GP 2.10 Revisar el estado con la alta gerencia`**.
   - Se debe incorporar `GP 2.3` como aplicada (GitHub Issues/Project, matriz 3×3, tiempo del equipo) y declarar si `GP 2.10` aplica (revisión con docente/comité evaluador) o se omite con justificación.
   - En `SG1`, `SG2` y `SG3` (líneas 88–90), agregar además la cita textual de la descripción de cada objetivo según *Una Introducción a CMMI* (p. 33).
3. **Falta de narrativa con caso concreto (§4 vs. modelos `02a`/`04a`):**
   - La sección 3 define muy bien la estrategia operativa, pero la sección 4 es un resumen de 5 líneas sin un caso práctico narrado que integre en prosa todas las cláusulas seleccionadas (ej. seguir un riesgo real de PetTracker —como retraso del SDK del proveedor o consumo energético del collar— desde su identificación hasta el plan de acción y disparador).
4. **Formato menor:** En la tabla de roles (líneas 174–178), los usuarios aparecen como `[@Gmiercrack]` con corchetes literales sin enlace; conviene dejarlos como `@Gmiercrack` o `` `@Gmiercrack` ``.

---

## 3. Auditoría del Paso 6 (Parte 1) — `06a-Intro-Estimacion.md`

### 3.1 Inconsistencias críticas en el tailoring normativo
1. **Citas NO textuales y errores de numeración en ISO/IEC/IEEE 12207:2017 (§2):**
   - La rúbrica (§1.2, Paso 6) exige citar textualmente las cláusulas con el mismo rigor del Paso 7, pero `06a` coloca **traducciones/paráfrasis en español** entre comillas en lugar del texto oficial en inglés de la norma.
   - En `6.3.1.3 b)` (*Plan project and technical management*, pp. 39–40 de la norma), la norma define **7 tareas**, pero `06a` listó solo **6** porque **omitió la tarea `b) 4)`** (*"Define roles, responsibilities, accountabilities, and authorities."*) y corrió la numeración de las siguientes:
     - `b) 1)` *"Define and maintain a project schedule based on management and technical objectives and work estimates."* → En `06a` traducida.
     - `b) 2)` *"Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs."* → En `06a` texto alterado (*"criterios de entrada y salida de las etapas"*).
     - `b) 3)` *"Define the costs and plan a budget."* → En `06a` dice *"estimaciones de costo y esfuerzo"* (esfuerzo no está en el enunciado de `b) 3)`).
     - **`b) 4)` *"Define roles, responsibilities, accountabilities, and authorities."*** → **Omitida en `06a`.**
     - `b) 5)` *"Define the infrastructure and services required."* → Corrida a `tarea 4` con texto mezclado.
     - `b) 6)` *"Plan the acquisition of materials and enabling systems and services supplied from outside the project."* → Corrida a `tarea 5` con texto alterado.
     - `b) 7)` *"Generate and communicate a plan for project and technical management and execution, including reviews."* → Corrida a `tarea 6` con texto alterado.
   - En `6.3.2.3 b)` (línea 32), `06a` cita `tarea 1` como *"Evaluar el alineamiento del avance del proyecto con los planes y cronogramas"*, pero `6.3.2.3 b) 1)` dice *"Assess alignment of project objectives and plans with the project context."* El control de avance frente a planes corresponde a **`6.3.2.3 b) 3)`** (*"Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances."*) y **`6.3.2.3 b) 6)`** (*"Assess progress using measured achievement and milestone completion."*).
   - Faltan las citas de **Propósito (`6.3.1.1`, `6.3.2.1`)** y **Resultados esperados (`6.3.1.2`, `6.3.2.2`)**.
2. **CMMI sin citas textuales completas y choque con `04a` (§3):**
   - `GG 2` (línea 38) agrupa 6 prácticas (`GP 2.2, 2.3, 2.4, 2.6, 2.7, 2.10`) en una sola fila sin citar sus nombres textuales ni el enunciado de `GG 2 Institucionalizar un proceso administrado`.
   - En `PP`, `SP 1.2` y `SP 2.1` omiten las palabras *"del proyecto"* al final del nombre oficial, y faltan las descripciones de `SG 1` y `SG 2`.
   - `GP 2.10` se justifica en `06a` como *"revisión interna previa a la entrega"*, lo cual contradice su significado (*"Revisar el estado con la alta gerencia"*) y la interpretación de `04a` (revisión con el docente/comité evaluador en reemplazo de `SG 3`).
3. **Textos guía de plantilla, líder sin nombrar y falta de narrativa:**
   - Las líneas **3–13** y **53–55** conservan instrucciones literales de `wiki-plantillas/06a-Intro-Estimacion.md`.
   - No se nombra explícitamente a **Samuel Abreu (`@elhalconsas`)** como líder del ejercicio dentro de `06a`.
   - La sección 4 (*Cómo lo aborda el equipo*) tiene 3 líneas, no cita cláusulas de ISO 12207 y no desarrolla una narrativa concreta paso a paso como exigen `02a`, `04a` y `07b`.

### 3.2 Revisión de la estimación de esfuerzos (FPA + Planning Poker)
- **Aritmética verificada:**
  - **FPA:** `TDI = 57` → `VAF = 0,65 + 0,01 × 57 = 1,22`; `268 UFP × 1,22 = 326,96 ≈ 327 AFP`; `327 AFP × 7 h/AFP = 2.289 horas-persona`. El conteo `(7 ILF, 3 EIF, 19 EI, 13 EO, 10 EQ)` es consistente con pesos IFPUG medios.
  - **Planning Poker:** `156 SP × 15 h/SP = 2.340 horas-persona` (brecha de solo `2,2 %` frente a FPA, coherente con `26 semanas × 90 h/semana`).
- **Aclaración recomendada:** Explicar brevemente por qué figuran `3 EIF` frente a las `9` interfaces de `02e-Requisitos-Interfaz` (en FPA solo son EIF los archivos/fuentes externas consultadas como datos lógicos, no canales de salida como push, correo, navegador o tiendas).

---

## 4. Auditoría del Paso 6 (Parte 2) — `06b-Presupuesto-Curva-S.md`

### 4.1 Verificación financiera (correcta)
- Costo base: `$139.930.000 COP`.
- Reserva de contingencia (`10 %`): `$13.993.000 COP` → Línea base del presupuesto: `$153.923.000 COP`.
- Reserva de gestión (`5 %`): `$6.996.500 COP` → Presupuesto total: `$160.919.500 COP`.
- Suma mensual de la Curva S (`19.649.300 + 27.398.950 + 32.698.250 + 32.698.250 + 25.598.950 + 15.879.300`) = **`$153.923.000 COP`** exactos, con porcentajes acumulados (`12,8 %`, `30,6 %`, `51,8 %`, `73,1 %`, `89,7 %`, `100,0 %`) exactos y `26 semanas` (`4+4+5+5+4+4`).

### 4.2 Inconsistencias y mejoras identificadas
1. **Falta el desglose del Costo Base (`$139.930.000 COP`):** El monto aparece solo entre paréntesis (línea 14), sin una tabla resumen en `06b` que muestre horas-persona y tarifas por rol (`2.340 h`), costo unitario/cantidad de collares comerciales (`6.1.1`) e infraestructura/cuentas de tiendas, ni un enlace al Excel de `06a`.
2. **Reserva de contingencia sin trazabilidad a `[RSG-XX]`:** La justificación (línea 7) usa ejemplos genéricos sin citar los códigos `[RSG-XX]` de exposición alta (`6–9`) del Paso 5, pese a que `05a` establece esa relación.
3. **Supuesto de dedicación semanal implícito:** `90 h/semana` entre 5 integrantes equivale a **18 h/semana por persona** (dedicación parcial). Conviene declararlo explícitamente como supuesto presupuestal para defenderlo en sustentación.
4. **Limpieza de Markdown:**
   - Líneas **10 y 12:** Encabezado `## Curva S` duplicado.
   - Línea **27:** Imagen con `alt="Code_Generated_Image"` en lugar de un texto descriptivo (`Curva S — Presupuesto PetTracker`).
   - Línea **43:** Guion suelto `- ` al final del archivo.

---

## 5. Consistencia global y verificaciones pendientes en GitHub

1. **Tablero `Home.md`:** Las filas de los Pasos 5 y 6 (líneas 32–36) siguen marcadas con `⬜`; actualizarlas a `✅` al cerrar las correcciones.
2. **Evidencia de revisión cruzada:** En el historial de `entrega1-grupo-11.wiki`, `05a` solo tiene commits de Manuel y `06b` solo de Samuel. Falta evidencia de revisión por otro integrante (commits de verificación en wiki y comentarios en Issues).
3. **Checklist de verificación en plataforma GitHub (fuera del clon local):**
   - **Paso 5:** Confirmar creación de todos los `[RSG-XX]` (`label:riesgo`), `Assignee`, campos completos (incluido disparador observable y trazabilidad a EDT/RF/RNF) y visibilidad en la vista *Registro de Riesgos*.
   - **Paso 6:** Confirmar los 7 *Milestones* (`1.1`–`1.7`), Issues `[ACT-XX]` (`label:actividad`, `Start date`, `Target date`, valores PERT/CPM completos y `label:ruta-critica` coherente con el cierre en 26 semanas / 130 días laborables en la vista *Roadmap*). *(Nota: como `actividad.yml` no incluye campos separados para predecesoras ni semana de inicio/fin, verificar que queden registrados dentro de "Descripción de la actividad").*
   - **Adjuntos:** Validar que el gráfico de Curva S en `06b` coincida con `$153.923.000 COP` al Mes 6 y que `Estimacion-Esfuerzos-PetTracker.xlsx` contenga el detalle de FPA, Planning Poker, PERT/CPM y el desglose de los `$139.930.000 COP`.
