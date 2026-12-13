# CENAH · Plan para trabajar desde tu computadora

La sesión en la nube no llega a Ollama. Este plan sigue el trabajo en una sesión
de **Claude Code abierta en tu computadora**, dentro de la carpeta `tatewari`,
donde sí están tus modelos. Antes de empezar, lee
[CENAH_REVISION_DEL_PLAN.md](CENAH_REVISION_DEL_PLAN.md): ahí están las
correcciones al plan y la verificación de hechos. Después lee
[CENAH_REVISION_INGE.md](CENAH_REVISION_INGE.md): recorta el alcance y
**manda sobre este plan donde difieran**.

---

## Paso 0. Traer el trabajo de la nube

En una terminal, dentro de `tatewari`:

```bash
git fetch origin claude/pensive-galileo-bvmot5
```

```bash
git checkout claude/pensive-galileo-bvmot5
```

```bash
.venv\Scripts\activate
```

```bash
python -m pytest -q
```

Todo debe salir en verde antes de seguir.

## Paso 1. Explorar los modelos (solo lectura)

```bash
ollama list
```

```bash
nvidia-smi
```

```bash
python -m tatewari conocimiento modelos
```

Se anota en una tabla: nombre, tamaño, cuantización, si cabe en la VRAM y qué
modelo elige Tatewari para cada tarea. **Solo lo que digan las órdenes**: lo que
no aparezca queda como `NR`.

## Paso 2. Probar los modelos con texto legal real

Se usa un texto **real**: el decreto de la Ley General de Aguas (DOF,
11-dic-2025) o la Ley de Aguas Nacionales, bajados de la fuente oficial. La
regla 5 ya lo permite. Se guarda el original con su huella SHA-256.

1. **Estándar de oro pequeño.** Tú clasificas a mano 20 artículos en las líneas
   AG-01 a AG-30 y marcas, en cada uno, la obligación y el sujeto obligado. Sin
   esto no hay con qué comparar.
2. **Misma tarea con cada modelo** que quepa en 4 GB (y uno grande como
   referencia, si lo tienes). Temperatura 0, `num_ctx` fijo, `think: false` y
   respuesta en JSON.
3. **Se mide**, no se opina:
   - acierto por etiqueta contra tu estándar;
   - respuestas que no se entendieron;
   - citas que no aparecen literalmente en el artículo (el modelo inventó);
   - segundos por artículo.
4. Resultado en `docs/CENAH_MODELOS.md`, con fecha, modelos y números. Si un
   modelo no sirve para algo, se dice.

Lo que no cambia, se mida lo que se mida: el modelo **propone** y tú validas
(regla 4). Ningún modelo certifica vigencia.

## Paso 3. Primer hito del censo

El orden de la §5 de la revisión, cada paso con pruebas sin red:

1. **Protocolo del censo**: fecha de corte, manual de codificación AG-01 a
   AG-30 (definición y ejemplos de inclusión y exclusión), valores cerrados de
   vigencia y de estado de búsqueda.
2. **Esquema SQLite propio** (aparte del de `biblioteca`): instrumentos,
   versiones, relaciones entre instrumentos (expide, reforma, deroga, abroga),
   disposiciones con página y texto literal, territorio y normas con sus
   parámetros.
3. **Piloto federal**: el decreto de la LGA y la LAN reformada, de punta a
   punta; recuperar, extraer artículos con página, clasificar con el modelo
   elegido en el paso 2 y validar a mano.
4. **OCR local** para PDF escaneados, antes de pasar a los estados.
5. **Estado piloto completo** (propuesta: San Luis Potosí): medir el tiempo por
   municipio y el acuerdo entre revisores, y con esos dos números recalcular el
   calendario.

Al terminar cada paso: pruebas en verde, commit en la rama y push.

---

## Para empezar la sesión local

Abre Claude Code en la carpeta `tatewari` y pega esto:

> Lee `AGENTS.md`, `docs/CENAH_REVISION_DEL_PLAN.md`, `docs/CENAH_REVISION_INGE.md`
> y `docs/CENAH_PLAN_LOCAL.md`.
> Estamos en la rama `claude/pensive-galileo-bvmot5`. Haz el paso 0 y el paso 1
> del plan local: explora qué modelos de Ollama tengo y cuánta VRAM hay, y dame
> la tabla. No cambies código todavía.
