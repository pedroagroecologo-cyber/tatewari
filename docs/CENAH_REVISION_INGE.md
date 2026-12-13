# CENAH · Segunda revisión y recorte de alcance

> Comentarios de la persona responsable sobre
> [CENAH_REVISION_DEL_PLAN.md](CENAH_REVISION_DEL_PLAN.md) y
> [CENAH_PLAN_LOCAL.md](CENAH_PLAN_LOCAL.md). **Manda sobre ambos donde
> difieran**, sobre todo en el alcance (§4).
>
> Fecha: 2026-12-13. Límite: el PDF original *CENAH – Plan nacional de
> investigación, v1.0* no se tuvo a la vista; se revisaron los dos documentos
> derivados. Todo lo que no se leyó en la fuente oficial dice `NR`.

---

## 1. Correcciones de hecho a los documentos

| Dónde | Problema | Corrección |
|---|---|---|
| `CENAH_REVISION_DEL_PLAN.md` §1.1 vs §5 paso 1 | §1.1 da la regla 5 por resuelta; §5 la sigue listando como pendiente. | La regla 5 está ampliada **solo en esta rama**. Rige cuando la rama se fusione en `main`. Hasta entonces §5 paso 1 queda como «fusionar la rama», no «decidir». |
| `CENAH_PLAN_LOCAL.md` paso 0 | Supone un clon local de `tatewari`. Las carpetas locales con ese nombre apuntan a otro repositorio (`ararguadalcazar2022-boop/tatewari`, ya no existe). | Clonar primero: `git clone -b claude/pensive-galileo-bvmot5 https://github.com/pedroagroecologo-cyber/tatewari.git`. Clon de trabajo: `C:\Users\pqpql\source\repos\tatewari`. |

## 2. Correcciones de método

### 2.1 El estándar de oro de 20 artículos no mide 30 etiquetas

Con 20 artículos y 30 líneas AG, la mayoría de las etiquetas tendrá 0 a 2
casos positivos: el acierto por etiqueta no significa nada. Se propone:

- Los 20 artículos quedan como **prueba de humo** (el modelo responde JSON
  válido, cita literal, tiempo por artículo).
- La **medición** se hace con 80–100 disposiciones, o solo con las 6–8 líneas
  AG más frecuentes en el piloto. Se reporta F1 macro y micro, no solo acierto.

### 2.2 Valor jurídico del texto: DOF, no Cámara de Diputados

El texto consolidado de la Cámara de Diputados es un documento de consulta;
el que tiene valor legal es el publicado en el DOF (o en el periódico oficial
estatal). Por eso:

- Las **versiones** se construyen a partir de los decretos del DOF.
- El consolidado de la Cámara se usa como apoyo para localizar artículos, y
  se marca así en la tabla `Versiones`.
- Su PDF cambia con cada reforma: la huella SHA-256 se guarda **con la fecha
  de descarga**.

### 2.3 Unidad de análisis: la fracción

Un artículo suele tener varias obligaciones con sujetos obligados distintos.
La tabla de disposiciones baja a **artículo + fracción (+ inciso)** cuando
existan; la clasificación AG y el sujeto obligado se asignan a ese nivel.

### 2.4 Fuente municipal estructurada: leyes de ingresos

Las tarifas y cuotas de agua de cada municipio están en su **Ley de Ingresos
anual**, aprobada por el congreso del estado y publicada en el periódico
oficial, con estructura parecida entre municipios. Es probable que rinda más
que buscar reglamento por reglamento. Se prueba en el piloto (§4).

## 3. Huecos del inventario jurídico (cotejar con el plan v1.0)

Todo `NR` hasta leerlo en el DOF, en el periódico oficial o en PLATIICA.

- **Constitución:** art. 4 (derecho humano al agua), art. 27 (aguas de la
  nación), art. 115 fr. III (servicio municipal de agua) y art. 2 (pueblos
  indígenas y afromexicanos; reforma de 2024, fecha y alcance sobre recursos
  naturales: `NR`).
- **Ley Federal de Derechos:** derechos por uso de aguas nacionales y por
  descarga; se reforma cada año.
- **Ley Agraria:** aguas ejidales y comunales.
- **Reglamento de la Ley de Aguas Nacionales:** vigencia tras la Ley General
  de Aguas: `NR`.
- **Decretos de veda y de reserva de acuíferos** (incluidos los de 2018), como
  instrumentos aparte del catálogo de acuíferos.
- **NOM de CONAGUA:** NOM-011-CONAGUA (disponibilidad), las de construcción y
  cierre de pozos, recarga artificial e infiltración de agua pluvial. Claves y
  vigencia: `NR` (verificar en PLATIICA).
- **Internacional:** además del Tratado de 1944 y las Actas de la CILA, el
  **Acuerdo de Escazú** (acceso a la información ambiental; respalda las
  solicitudes por transparencia).
- **San Luis Potosí:** Ley de Aguas para el Estado de San Luis Potosí y el
  decreto de la **Reserva Estatal Real de Guadalcázar** (SEGAM).
- **Jurisprudencia:** época vigente de la SCJN tras la reforma judicial de
  2025: `NR`.

## 4. Recorte de alcance (decisión de la persona responsable)

**Motivo:** la maestría es la prioridad A hasta julio de 2028. La propia
revisión muestra que 312 horas no alcanzan para el universo nacional. El censo
debe servir primero a lo que ya está en curso: la tesis, el proyecto de PTAR
de Guadalcázar y los trámites ambientales del predio El Triángulo.

| Fase | Alcance | Cuándo |
|---|---|---|
| **1** | Federal (constitución, leyes, reglamentos, NOM de §3, decreto de la Ley General de Aguas y LAN reformada) · **San Luis Potosí** (constitución, ley de aguas, ley ambiental, reserva de Guadalcázar) · **un solo municipio piloto: Guadalcázar** (reglamentos, ley de ingresos, organismo operador) · la cuenca y el acuífero que intersectan el municipio. | Dentro de la maestría, a ritmo que no la desplace. |
| **2** | Resto de municipios de SLP y otros estados, con calendario calculado con el tiempo medido en el piloto. | **No antes de julio de 2028**, o con un equipo. |

Consecuencias:

- El §1.2 de `CENAH_REVISION_DEL_PLAN.md` («un estado piloto completo con
  todos sus municipios») se sustituye por **un municipio piloto**. El
  tiempo por municipio se mide con Guadalcázar; el acuerdo entre revisores,
  con las disposiciones federales y estatales.
- El OCR local se pospone hasta que el piloto encuentre documentos escaneados
  que lo exijan; no se construye por adelantado.
- La cobertura nacional (2,475 jurisdicciones según INEGI 2023, cifra a
  confirmar en el catálogo vigente) queda como meta de la fase 2, no de la 1.

## 5. Orden de trabajo, ajustado

1. Fusionar en `main` la ampliación de la regla 5.
2. Protocolo del censo (fecha de corte, manual de codificación AG, valores
   cerrados de vigencia y de estado de búsqueda), con la unidad de §2.3.
3. Esquema SQLite propio, con versiones construidas desde el DOF (§2.2).
4. Exploración de modelos y prueba de humo con 20 artículos (§2.1).
5. Piloto federal: decreto de la Ley General de Aguas y LAN reformada.
6. Piloto estatal y municipal: San Luis Potosí y Guadalcázar.
7. Medición con 80–100 disposiciones; con los números, decidir la fase 2.
