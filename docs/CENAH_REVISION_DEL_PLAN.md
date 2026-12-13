# CENAH · Revisión del plan antes de ejecutarlo

> Documento de revisión. **No hay código del censo todavía.** Revisa el PDF
> *CENAH – Plan nacional de investigación, versión 1.0* (9 páginas) contra las
> reglas de [AGENTS.md](../AGENTS.md), contra lo que Tatewari ya hace y contra
> fuentes oficiales. Lo que no se pudo confirmar dice `NR`.
>
> Fecha de la revisión: 2026-12-13.

---

## 0. Veredicto en una línea

El plan es sólido en su lógica de evidencia (originales con SHA-256, texto
literal por artículo, bitácora, validación humana), pero **no se puede ejecutar
tal cual**: choca con la regla 5 de AGENTS.md, su calendario no alcanza para el
universo que declara y varias referencias jurídicas deben actualizarse.

---

## 1. Bloqueantes: resolver antes de escribir código

### 1.1 Choque con AGENTS.md, regla 5

La regla 5 permite solo **OpenAlex, Crossref, Unpaywall, arXiv y PMC**, más
AGROVOC y Wikidata para sugerir términos. El censo depende de fuentes que no
están en la lista: DOF, SIDOF, Cámara de Diputados, Orden Jurídico Nacional,
PLATIICA, CONAGUA, SEMARNAT, COFEPRIS, SCJN, INEGI, FAOLEX, los 32 periódicos
oficiales de los estados y las páginas de los ayuntamientos.

Todas son fuentes **legales y abiertas**, así que no hay objeción de fondo. Pero
la regla es una lista cerrada y AGENTS.md dice que ningún encargo la relaja: la
única vía limpia es que **la persona responsable edite AGENTS.md** y añada una
sección de fuentes jurídicas oficiales. Es el mismo punto en el que se detuvo
`PROPUESTA_BIBLIOTECA.md` (§7) con Semantic Scholar y DOAJ.

**Resuelto el 2026-12-13:** la persona responsable decidió que el censo va en Tatewari, y la regla 5 se amplió con este texto:

> Para el módulo jurídico (CENAH): publicaciones oficiales del Estado mexicano
> en sus sitios oficiales (DOF, SIDOF, Cámara de Diputados, Orden Jurídico
> Nacional, periódicos oficiales estatales, gacetas municipales), catálogos
> oficiales (INEGI, CONAGUA, PLATIICA, SCJN) y FAOLEX. Se descarga respetando
> `robots.txt`, los términos de uso y un ritmo de peticiones moderado; Tatewari
> se identifica siempre como Tatewari. Lo que no esté publicado en abierto se
> pide por transparencia, nunca se obtiene rodeando un control de acceso.

### 1.2 El calendario no alcanza para el universo declarado

312 horas repartidas entre 1 federación, 32 entidades y unos 2,478 municipios
dan **7.5 minutos por jurisdicción**. Eso, sin contar las NOM, las cuencas, los
acuíferos, la extracción de artículos ni la validación jurídica. El propio plan
lo admite en su criterio de cierre («no garantiza exhaustividad municipal»),
pero el cronograma sigue poniendo el censo municipal en los meses 3 a 6 como si
cupiera.

**Corrección:** separar alcance y calendario en dos fases con una compuerta
medible entre ellas.

| Fase | Alcance | Compuerta para pasar a la siguiente |
|---|---|---|
| **1 (26 semanas)** | Federal completo + NOM + 32 constituciones y leyes estatales de agua + **un estado piloto completo con todos sus municipios** | Tiempo medido por municipio en el piloto; acuerdo entre dos revisores ≥ umbral acordado (ver §2.4) |
| **2** | Resto de municipios, con calendario **calculado** con el tiempo medido en el piloto, no estimado | — |

El estado piloto debería ser uno con buen acceso documental y relación con el
laboratorio. San Luis Potosí es candidato natural. Su número de municipios se
toma del catálogo de INEGI vigente, no de memoria.

### 1.3 Falta OCR, y es indispensable

Muchos periódicos oficiales estatales y gacetas municipales, sobre todo los
históricos, son PDF escaneados. Tatewari **hoy no tiene OCR**: detecta la página
sin texto y avisa (`ROADMAP.md`). Sin un OCR local (Tesseract con el modelo de
español), una parte grande del universo estatal y municipal no se puede
procesar. Tiene que construirse **antes** de la fase estatal, no durante.

---

## 2. Correcciones metodológicas

### 2.1 Fecha de corte

El plan propone el 13 de diciembre de 2026 como fecha de corte, que es la fecha
de redacción, no la de cierre de la búsqueda. Se propone:

- **Fecha de corte normativa:** una sola, fijada al **iniciar** la recuperación y
  escrita en el protocolo. Lo publicado después va a una colección de
  actualizaciones con su fecha, no se mezcla.
- **Fecha de verificación:** una por documento, en la tabla `Versiones`. Ya
  estaba en el plan; se mantiene.

### 2.2 Vigencia: quién la certifica

El plan dice, con razón, que «la IA no certificará vigencia». Falta decir quién
lo hace y con qué evidencia. Se propone un campo `vigencia` con valores
cerrados (`vigente`, `reformada`, `abrogada`, `derogada parcialmente`,
`suspendida`, `NR`) y la obligación de que cada valor distinto de `NR` cite:

- el documento oficial que lo acredita (decreto de reforma o abrogación),
- quién lo verificó y en qué fecha.

Sin esa cita, el valor es `NR`. Es la regla 2 aplicada al derecho.

### 2.3 Relaciones entre instrumentos

La tabla `Versiones` guarda «relación con reforma o derogación» como un campo.
No basta: un decreto reforma varias leyes a la vez, y una ley es reformada por
muchos decretos. Hace falta una tabla de relaciones (muchos a muchos) con
`origen`, `destino`, `tipo` (`expide`, `reforma`, `adiciona`, `deroga`,
`abroga`, `reglamenta`) y el artículo transitorio que la establece.

### 2.4 Clasificación multietiqueta: medir el acuerdo

La taxonomía AG-01 a AG-30 es razonable, pero el plan no dice cómo se valida.
Es la misma pregunta del Reto B de `CONTRIBUTING.md`, aplicada al derecho:

- Una muestra doble-codificada por dos personas, con su acuerdo medido
  (kappa de Cohen por etiqueta, o alfa de Krippendorff para multietiqueta).
- El modelo local **propone** etiquetas. La regla 4 se aplica igual: lo dudoso
  va a revisión humana y lo descartado se audita por muestreo.
- Un **manual de codificación** con una definición operativa y ejemplos de
  inclusión y exclusión por cada línea AG. Sin él, AG-07 (agua potable),
  AG-08 (saneamiento) y AG-19 (uso doméstico) se van a solapar de forma
  inconsistente.

### 2.5 Territorio: municipio no equivale a cuenca

La tabla `Territorios` pone en una misma fila municipio, cuenca y acuífero. Pero
un municipio puede caer en varias cuencas y varios acuíferos, y la relación sale
de una **intersección espacial**, no de un catálogo. Se propone:

- tablas separadas: municipio (clave INEGI), cuenca, acuífero;
- una tabla de intersección calculada en QGIS o GeoPackage, con el porcentaje de
  área y la versión de cada capa usada.

### 2.6 «Sin resultados» no es «sin regulación»

El plan ya lo dice. Falta convertirlo en dato. Por cada jurisdicción se registra
un **estado de búsqueda** cerrado: `encontrado`, `buscado sin resultado`,
`fuente inaccesible`, `solicitado por transparencia` o `pendiente`. Es lo que
`PROPUESTA_BIBLIOTECA.md` llama «huecos», y es lo que permite publicar el
indicador de cobertura sin maquillarlo.

### 2.7 Jurisprudencia

Hay que distinguir **jurisprudencia** (obligatoria) de **tesis aisladas**
(orientadoras), y registrar época, registro digital e instancia. Si no, se
mezclan con el mismo peso.

---

## 3. Lo que Tatewari ya resuelve

No hace falta construirlo de nuevo:

| El plan pide | Tatewari ya tiene |
|---|---|
| Original con huella SHA-256 | `conocimiento/ingesta.py` |
| Texto literal del artículo, con su página | `conocimiento/extraccion.py` y la verificación literal de citas de `objetos.py` |
| Separar texto normativo de interpretación | La distinción «de la fuente» / «interpretación del modelo» |
| Validación humana con nombre | Estados DRAFT → REVIEW → APPROVED, `--autor` obligatorio |
| Bitácora literal | `search_log.csv`, regla 3, en `utf-8-sig` |
| Dato faltante visible | `"NR"`, regla 2 |
| SQLite reconstruible desde la evidencia | `biblioteca.py` y `esquema.sql` |
| Clasificación con modelo local | Ollama, elección automática según la VRAM |
| Diccionario de búsqueda ampliado | `tesauro` con AGROVOC |

**Corrección al plan:** el plan dice «Qwen local». Tatewari no fija el nombre de
un modelo: elige el que cabe en la tarjeta (hoy `qwen3:4b`) y deja la elección
configurable. Se mantiene así.

**Lo que no sirve tal cual:** el esquema de `biblioteca` es de artículos (DOI,
revista, autores). El censo necesita su propio esquema (instrumentos, versiones,
relaciones, disposiciones, territorio, normas y parámetros). Va en un archivo
aparte, sin tocar el de la revisión sistemática.

---

## 4. Verificación de hechos del plan

Dos subagentes verificaron el plan con búsquedas web el 2026-12-13. **Límite
importante:** desde el entorno de la revisión no se pudo abrir dof.gob.mx,
diputados.gob.mx, inegi.org.mx ni sidof.segob.gob.mx. Lo que sigue sale de
resultados de búsqueda y de fuentes secundarias, **no de leer el texto
oficial**. Cada fila se confirma en la fuente oficial antes de entrar al censo.

### 4.1 Lo que cambia el plan

| Afirmación del plan | Resultado | Corrección |
|---|---|---|
| 2,478 municipios y demarcaciones | **No confirmado** | El Censo Nacional de Gobiernos Municipales y Demarcaciones Territoriales 2023 de INEGI da **2,475**: 2,459 municipios y 16 alcaldías. La cifra de 2,478 solo aparece en una fuente secundaria. Se toma el Catálogo Único de INEGI vigente a la fecha de corte y se cita su versión. |
| Decreto de la Ley General de Aguas y reforma de la LAN, 11-dic-2025 | **Confirmado** (por fuente secundaria) | Entró en vigor el 12-dic-2025. Según un extracto citado, el transitorio segundo da **180 días naturales** a las entidades para armonizar, lo que vencía hacia el **10-jun-2026**. **Ese plazo ya pasó.** El censo debe registrar qué estados armonizaron y cuáles no: es un hallazgo, no un pendiente. Título literal y transitorios: `NR` hasta leerlos en el DOF. |
| Inventario federal: hidrocarburos y energía (AG-17, AG-18) | **Falta en el inventario** | Reforma energética del 18-mar-2025: la **Ley del Sector Hidrocarburos** y la **Ley del Sector Eléctrico** sustituyen a la Ley de Hidrocarburos y a la Ley de la Industria Eléctrica, que quedaron abrogadas. Se añaden las dos. |
| «Solicitarlos por transparencia» | **Cambió el marco** | Nueva Ley General de Transparencia (DOF 20-mar-2025): el INAI se extingue y la autoridad garante federal es Transparencia para el Pueblo (Secretaría Anticorrupción y Buen Gobierno). Las solicitudes siguen entrando por la Plataforma Nacional de Transparencia. |
| Instrumentos internacionales aplicables | **Sin listar** en el plan | Añadir el Tratado de Aguas de 1944 con EE. UU. y las Actas de la CILA (la más reciente que se encontró es la 331, de noviembre de 2024). La Convención de 1906 y el carácter vinculante de las Actas: `NR`. |

### 4.2 Lo que se confirma

| Afirmación del plan | Resultado | Nota |
|---|---|---|
| 13 regiones hidrológico-administrativas | Confirmado | Fuente secundaria de CONAGUA |
| 37 regiones hidrológicas | Confirmado | Acuerdo publicado en el DOF |
| 757 cuencas | Confirmado | Acuerdo de disponibilidad del 28-dic-2023 (fuente secundaria). Si hay uno posterior: `NR` |
| 653 acuíferos | Confirmado | Fecha DOF del acuerdo vigente: `NR` |
| NOM-001-SEMARNAT | Clave completa: **NOM-001-SEMARNAT-2021** | DOF 11-mar-2022; sustituyó a la de 1996 |
| NOM-002-SEMARNAT | **NOM-002-SEMARNAT-1996** | DOF 3-jun-1998; no se encontró versión nueva |
| NOM-003-SEMARNAT | **NOM-003-SEMARNAT-1997** | DOF 21-sep-1998; vigencia: `NR` |
| NOM-004-SEMARNAT | **NOM-004-SEMARNAT-2002** | DOF 15-ago-2003 |
| NOM-127-SSA1-2021 | Confirmada | DOF 2-may-2022; sustituyó a la de 1994 |
| PLATIICA | Activa | Catálogo Mexicano de Normas, con NOM y NMX |
| Ley de Minería | Vigente con ese nombre | Última reforma 8-may-2023 |
| Ley General de Pesca y Acuacultura Sustentables | Vigente con ese nombre | Reformas posteriores a 2024: `NR` |
| Ley General de Protección Civil | Vigente | No hay ley federal sustituta. «Gestión Integral de Riesgos» es el nombre de leyes estatales |
| LFRA, LGPGIR, LGDFS | Vigentes con esos nombres | Fecha de la última reforma de la LFRA: `NR` (las fuentes no coinciden) |
| Ley de Infraestructura de la Calidad | Sin indicio de abrogación | Última reforma: `NR` |

---

## 5. Primer hito, corregido

Orden propuesto. Cada paso tiene pruebas sin red (regla 6) y se puede usar por sí
solo:

1. **Decisión sobre la regla 5** (persona responsable). Sin ella, no hay paso 4.
2. **Protocolo del censo**: fecha de corte, manual de codificación AG-01 a AG-30
   y valores cerrados de vigencia y de estado de búsqueda.
3. **Esquema SQLite del censo** con relaciones entre instrumentos e
   intersección territorial, y sus pruebas.
4. **Piloto federal**: recuperar del DOF el decreto de la Ley General de Aguas y
   la LAN reformada; extraer sus artículos con página; validar a mano.
5. **OCR local** para PDF escaneados.
6. **Estado piloto completo**: medir el tiempo por municipio y el acuerdo entre
   revisores. Con esos dos números se recalcula el calendario de la fase 2.
