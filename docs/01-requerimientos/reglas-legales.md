# Reglas legales (borrador)

Borrador para revisión de un abogado colegiado. No es asesoría legal. Ninguna regla está VALIDADA y, por las reglas del proyecto, ninguna puede convertirse en código hasta que un abogado humano la valide.

Alcance: proceso civil (el juicio entre particulares sobre deudas, contratos, propiedad, desalojos y similares), más las reglas transversales de datos personales y secreto profesional. Laboral, penal, familia, constitucional y administrativo (como proceso) no se han analizado: ningún plazo de este archivo vale para ellos.

## Cómo leer los ejemplos

- "Notificada el lunes 1 de marzo de 2027" significa la fecha en que la notificación **produce efecto**. Para la casilla electrónica esa fecha está en duda (RL-005) y para la cédula también (RL-007).
- Los ejemplos usan marzo y abril de 2027. En marzo de 2027 los feriados considerados son Jueves y Viernes Santo (25 y 26 de marzo). Se supone que no hay días no laborables ni suspensiones (ver RL-010).
- Todas las fechas, personas y casos son ficticios.

## Fuentes y sus límites

| Clave | Fuente | Límite de la verificación |
| --- | --- | --- |
| CPC | TUO del Código Procesal Civil (RM 010-93-JUS), [edición actualizada de El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007) | Abierto y leído. Actualizado al 07/06/2025. Una búsqueda web del 2026-12-23 no halló cambios posteriores en los artículos citados, pero eso no equivale a una verificación de vigencia |
| SPIJ | Sistema Peruano de Información Jurídica | No se pudo abrir (error 403). No se ha usado para verificar nada |
| LOPJ | [TUO de la Ley Orgánica del Poder Judicial, copia del Poder Judicial](https://anc.pj.gob.pe/contenido/normas/lopl.pdf) | Abierto. Es una versión antigua (aprox. 2006) que no incluye los arts. 155-A a 155-I. Vigencia actual de sus artículos no confirmada |

---

## A. Calendario y cómputo

### RL-001: Días hábiles civiles
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso civil son días hábiles los comprendidos entre lunes y viernes, salvo los feriados.
- Fuente: CPC, art. 141, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: el viernes 5 de marzo de 2027 es hábil; sábado 6 y domingo 7 no; el lunes 8 sí.
- Excepciones: feriados (RL-004), suspensión del despacho (RL-009 y RL-010), habilitación de días por el juez (CPC art. 142).
- Impacto si falla: crítico
- Validado por:

### RL-002: Inicio y conteo del plazo
- Estado: PROPUESTA
- Materia: civil
- Regla: El plazo se cuenta desde el día siguiente de notificada la resolución que lo fija (si es común a varias partes, desde la última notificación), sin contar los días inhábiles.
- Fuente: CPC, art. 147, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: plazo de 3 días, notificada el lunes 1 de marzo de 2027. Día 1: martes 2; día 2: miércoles 3; día 3: jueves 4. Vence el jueves 4. Si es plazo común y la otra parte fue notificada el miércoles 3, se cuenta desde el jueves 4 y vence el lunes 8.
- Excepciones: el "día en que se entiende notificada" depende del medio (RL-005, RL-007); término de la distancia (RL-012).
- Impacto si falla: crítico
- Validado por:

### RL-003: Plazos perentorios
- Estado: PROPUESTA
- Materia: civil
- Regla: Los plazos previstos en el Código Procesal Civil son perentorios (vencidos, se pierde la oportunidad).
- Fuente: CPC, art. 146, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: plazo que vence el jueves 4 de marzo de 2027; el escrito presentado el viernes 5 está fuera de plazo.
- Excepciones: interrupción y suspensión del plazo (CPC arts. 317 a 319); a falta de plazo legal lo fija el juez (art. 146). Sobre la prórroga por acuerdo de las partes ver RL-045.
- Impacto si falla: crítico
- Validado por:

### RL-004: Feriados nacionales
- Estado: PROPUESTA
- Materia: civil
- Regla: Son feriados el 1 de enero, Jueves y Viernes Santo, 1 de mayo, 7 de junio, 29 de junio, 23 de julio, 28 y 29 de julio, 6 de agosto, 30 de agosto, 8 de octubre, 1 de noviembre, 8 y 9 de diciembre y 25 de diciembre.
- Fuente: D.Leg. 713, art. 6, en el texto dado por la [Ley 31822](https://leyes.congreso.gob.pe/Documentos/2021_2026/ADLP/Texto_Consolidado/31822-TXM.pdf) (publicada 08/07/2023); su efecto sobre plazos civiles viene del CPC art. 141 ("salvo los feriados")
- Consultado: 2026-12-23
- Ejemplo: plazo de 3 días notificado el viernes 4 de junio de 2027: lunes 7 es feriado; cuentan martes 8, miércoles 9 y jueves 10. Vence el jueves 10.
- Excepciones: la lista puede cambiar por ley (no se halló cambio posterior a julio de 2023, pero no se confirmó en SPIJ; hay proyectos de ley para modificar feriados). Los días no laborables del sector público no son feriados (RL-010). La lista no puede quedar fija en el sistema.
- Impacto si falla: crítico
- Validado por:

### RL-005: Inicio del plazo con notificación por casilla electrónica (SINOE)
- Estado: DUDA
- Materia: civil
- Regla: La resolución notificada por casilla surte efecto desde el segundo día siguiente al ingreso de la notificación, y hay contradicción sobre qué día es el primero del plazo.
- Fuente: LOPJ art. 155-C, incorporado por [Ley 30229](https://www.leyes.congreso.gob.pe/Documentos/Leyes/Textos/30229.pdf), y CPC art. 147. Interpretaciones:
  - Lectura A (se cuenta desde el segundo día siguiente al ingreso): la sostienen el Acuerdo 15-2018-SPS de las Salas Penales de La Libertad y la Queja NCPP 640-2020 Lambayeque, según las cita el [auto del TC 03180-2021-PA/TC](https://tc.gob.pe/jurisprudencia/2022/03180-2021-AA%20Resolucion.pdf), fundamento 13.
  - Lectura B (surte efecto el segundo día hábil siguiente al ingreso y se cuenta desde el día hábil posterior): [auto del TC 03180-2021-PA/TC](https://tc.gob.pe/jurisprudencia/2022/03180-2021-AA%20Resolucion.pdf) (3 de agosto de 2022), fundamentos 14 a 22; la Corte Suprema falló en el mismo sentido en la Queja 1230-2021 Cajamarca según [nota de El Peruano](https://elperuano.pe/noticia/196092-corte-suprema-se-pronuncia-sobre-el-computo-del-plazo).
- Consultado: 2026-12-23
- Ejemplo: plazo de 3 días, marzo de 2027. El texto del art. 155-C dice "segundo día siguiente", sin la palabra "hábil"; la lectura B del TC sí habla de "segundo día hábil siguiente" (ver P-27).

  | Ingresa a la casilla | Lectura A, contando días hábiles | Lectura B, contando días hábiles | Si el "segundo día" fuera calendario (hipótesis sin fuente hallada) |
  | --- | --- | --- | --- |
  | lunes 1 | cuentan 3, 4 y 5; vence viernes 5 | surte efecto el 3; cuentan 4, 5 y 8; vence lunes 8 | igual que en hábiles |
  | jueves 4 | cuentan 8, 9 y 10; vence miércoles 10 | surte efecto el lunes 8; cuentan 9, 10 y 11; vence jueves 11 | cae sábado 6; con A o B cuentan 8, 9 y 10; vence miércoles 10 |
  | viernes 5 | cuentan 9, 10 y 11; vence jueves 11 | surte efecto el martes 9; cuentan 10, 11 y 12; vence viernes 12 | cae domingo 7; con A o B cuentan 8, 9 y 10; vence miércoles 10 |

  Ingreso en sábado, domingo, feriado o de noche: ver RL-046.
- Excepciones: resoluciones expedidas y notificadas en audiencia y las que van por cédula (art. 155-C; ver RL-006). Las sentencias penales citadas no son criterio civil; el auto del TC se dictó en un amparo y no consta que sea precedente vinculante. No se verificó ningún criterio de la Corte Suprema en materia civil ni modificaciones de los arts. 155-C y siguientes posteriores a 2014.
- Impacto si falla: crítico
- Validado por:

### RL-006: Resoluciones que además van por cédula
- Estado: DUDA
- Materia: civil
- Regla: Se notifican por cédula (documento físico entregado en el domicilio), además de lo electrónico, el emplazamiento de la demanda, la declaración de rebeldía, la medida cautelar y la sentencia o auto que pone fin al proceso en cualquier instancia.
- Fuente: LOPJ art. 155-E, incorporado por [Ley 30229](https://www.leyes.congreso.gob.pe/Documentos/Leyes/Textos/30229.pdf). Texto de 2014; no se verificó su texto vigente ni su aplicación por distrito judicial (una búsqueda menciona criterios del TC sobre notificación física de sentencias que no se abrieron)
- Consultado: 2026-12-23
- Ejemplo: sentencia ingresada a la casilla el lunes 1 de marzo de 2027 y entregada por cédula el viernes 5: no está claro desde cuál de las dos fechas se cuenta la apelación.
- Excepciones: las del art. 155-G (casos sin abogado obligatorio) y el calendario de implementación del Consejo Ejecutivo del Poder Judicial. El texto literal del art. 155-E es ambiguo: dice que, "sin perjuicio de la notificación electrónica", esas resoluciones se notifican "solo mediante cédula".
- Impacto si falla: crítico
- Validado por:

### RL-007: Cuándo surte efecto la cédula
- Estado: DUDA
- Materia: civil
- Regla: Hay dos lecturas sobre si el plazo de una notificación por cédula empieza el día hábil siguiente a la entrega o un día después.
- Fuente: Lectura A (se cuenta desde el día siguiente a la entrega): CPC art. 147, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007), y [auto TC 03180-2021-PA/TC](https://tc.gob.pe/jurisprudencia/2022/03180-2021-AA%20Resolucion.pdf), fundamentos 16 y 17. Lectura B (la cédula "surte efecto desde el día siguiente de notificada" y se cuenta después): LOPJ art. 155-E, [Ley 30229](https://www.leyes.congreso.gob.pe/Documentos/Leyes/Textos/30229.pdf)
- Consultado: 2026-12-23
- Ejemplo: plazo de 3 días, marzo de 2027. El texto del art. 155-E dice "día siguiente", sin la palabra "hábil" (ver P-27).

  | Cédula entregada | Lectura A | Lectura B, si "día siguiente" es hábil | Lectura B, si es calendario (hipótesis sin fuente hallada) |
  | --- | --- | --- | --- |
  | lunes 1 | cuentan 2, 3 y 4; vence jueves 4 | surte efecto el 2; cuentan 3, 4 y 5; vence viernes 5 | igual que en hábiles |
  | jueves 4 | cuentan 5, 8 y 9; vence martes 9 | surte efecto el viernes 5; cuentan 8, 9 y 10; vence miércoles 10 | igual que en hábiles |
  | viernes 5 | cuentan 8, 9 y 10; vence miércoles 10 | surte efecto el lunes 8; cuentan 9, 10 y 11; vence jueves 11 | surte efecto el sábado 6; cuentan 8, 9 y 10; vence miércoles 10 |

  Entrega en sábado, domingo, feriado o fuera de horario: ver RL-046.
- Excepciones: nulidad de notificación declarada infundada (CPC art. 170) y convalidación (art. 172).
- Impacto si falla: crítico
- Validado por:

### RL-008: Anticipación mínima entre notificación y actuación
- Estado: PROPUESTA
- Materia: civil
- Regla: Entre la notificación para una actuación procesal y su realización deben transcurrir por lo menos tres días hábiles, salvo disposición distinta del Código.
- Fuente: CPC art. 147, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; transcurren martes 2, miércoles 3 y jueves 4; la actuación sería como pronto el viernes 5 (lectura prudente, por confirmar).
- Excepciones: disposición distinta del propio Código.
- Impacto si falla: medio
- Validado por:

### RL-009: Días sin despacho propios del Poder Judicial
- Estado: DUDA
- Materia: civil
- Regla: No hay despacho judicial sábados, domingos, feriados, días de duelo nacional o judicial, inicio del Año Judicial y Día del Juez.
- Fuente: LOPJ art. 247, [copia del Poder Judicial](https://anc.pj.gob.pe/contenido/normas/lopl.pdf) (versión antigua, vigencia actual no confirmada; no se verificó la fecha del Día del Juez)
- Consultado: 2026-12-23
- Ejemplo: el inicio del Año Judicial es el primer día útil de enero según esa copia (art. 123): en 2027 sería el lunes 4 de enero; un plazo en curso no contaría ese día.
- Excepciones: el duelo judicial puede afectar solo a algunos distritos o instancias (art. 248).
- Impacto si falla: crítico
- Validado por:

### RL-010: Días no laborables y suspensión de plazos
- Estado: DUDA
- Materia: civil
- Regla: Que un día no laborable o un incidente suspenda o no los plazos depende de lo que disponga en cada caso el Poder Judicial.
- Fuente: RA 000370-2026-CE-PJ según [nota de El Peruano](https://elperuano.pe/noticia/308439-tienes-un-proceso-judicial-conoce-que-dispuso-el-poder-judicial-para-los-dias-no-laborables) (mantiene el cómputo regular en días no laborables de noviembre de 2026). RA 000227-2026-CE-PJ (suspendió plazos el 25/06/2026 por avería): solo se halló en un resultado de búsqueda, la página no se pudo abrir (403). No se abrió el texto oficial de ninguna de las dos
- Consultado: 2026-12-23
- Ejemplo: con RA 370-2026, el 16 de noviembre de 2026 contó para plazos en Lima aunque fue no laborable; con RA 227-2026, el 25 de junio de 2026 no habría contado.
- Excepciones: puede variar por distrito judicial, sede y órgano.
- Impacto si falla: crítico
- Validado por:

### RL-011: Presentación por Mesa de Partes Electrónica
- Estado: PROPUESTA
- Materia: civil
- Regla: Por Mesa de Partes Electrónica se puede presentar cualquier día del año de 00:00 a 23:59 y el escrito se considera presentado ese día para el cómputo de plazos.
- Fuente: RA 000177-2020-CE-PJ, artículo segundo, [El Peruano](https://busquedas.elperuano.pe/dispositivo/NL/1870265-7)
- Consultado: 2026-12-23
- Ejemplo: plazo que vence el jueves 4 de marzo de 2027; el escrito ingresado ese día a las 23:58 está dentro de plazo; a las 00:01 del viernes 5 está fuera.
- Excepciones: la página se consultó mediante una herramienta que devuelve un resumen; no se confirmó si hubo modificaciones ni si rige en todos los órganos. No aplica a la presentación física, sujeta a horario de atención.
- Impacto si falla: crítico
- Validado por:

### RL-012: Término de la distancia
- Estado: DUDA
- Materia: civil
- Regla: Cuando hay distancia geográfica se suman días adicionales según el Cuadro General de Términos de la Distancia.
- Fuente: CPC arts. 391 y 432, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007). El cuadro (RA 288-2015-CE-PJ) no se abrió ni se verificó su vigencia
- Consultado: 2026-12-23
- Ejemplo: casación notificada el lunes 1 de marzo de 2027: 10 días vencen el lunes 15; con un término de la distancia ficticio de 1 día vencería el martes 16.
- Excepciones: en qué actos procede y entre qué localidades depende del caso y del cuadro.
- Impacto si falla: crítico
- Validado por:

---

## B. Plazos por tipo de proceso

Un "proceso de conocimiento", "abreviado" o "sumarísimo" es la vía (el carril) por la que se tramita el juicio; cada una tiene plazos distintos. En conocimiento y abreviado el Código los llama plazos máximos: hay que leer lo que fije la resolución concreta.

Todas las fuentes de esta sección son el [CPC en El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007).

### RL-013: Tachas u oposiciones en conocimiento
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso de conocimiento las tachas u oposiciones a medios probatorios se interponen en un plazo máximo de 5 días.
- Fuente: CPC art. 478, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; cuenta desde el martes 2; vence el lunes 8.
- Excepciones: se cuenta desde la notificación de la resolución que tiene por ofrecidas las pruebas (art. 301).
- Impacto si falla: crítico
- Validado por:

### RL-014: Excepciones en conocimiento
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso de conocimiento las excepciones (defensas sobre fallas formales del juicio) se interponen en un plazo máximo de 10 días desde la notificación de la demanda o reconvención.
- Fuente: CPC art. 478, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: demanda notificada el lunes 1 de marzo de 2027; vence el lunes 15.
- Excepciones: término de la distancia y emplazamiento especial (arts. 432, 479).
- Impacto si falla: crítico
- Validado por:

### RL-015: Contestar la demanda en conocimiento
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso de conocimiento la demanda se contesta, y en su caso se reconviene (el demandado demanda a su vez), en un plazo máximo de 30 días.
- Fuente: CPC art. 478, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; cuentan 2 al 24 de marzo (17 días hábiles), se saltan 25 y 26, siguen 29 de marzo en adelante; vence el miércoles 14 de abril.
- Excepciones: demandado fuera del país o con domicilio ignorado (arts. 432, 435, 479); varios demandados en lugares distintos usan el plazo mayor (art. 434).
- Impacto si falla: crítico
- Validado por:

### RL-016: Apelar la sentencia en conocimiento
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso de conocimiento la sentencia se apela en un plazo máximo de 10 días contados desde el día siguiente de su notificación.
- Fuente: CPC arts. 373 y 478, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el lunes 15.
- Excepciones: fecha de notificación efectiva en duda (RL-005 a RL-007).
- Impacto si falla: crítico
- Validado por:

### RL-017: Contestar la demanda en abreviado
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso abreviado la demanda se contesta y se reconviene en un plazo máximo de 10 días.
- Fuente: CPC art. 491, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el lunes 15.
- Excepciones: término de la distancia y emplazamientos especiales.
- Impacto si falla: crítico
- Validado por:

### RL-018: Excepciones en abreviado
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso abreviado las excepciones se interponen en un plazo máximo de 5 días.
- Fuente: CPC art. 491, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: demanda notificada el lunes 1 de marzo de 2027; vence el lunes 8.
- Excepciones: las tachas en abreviado tienen un plazo propio de 3 días (mismo artículo).
- Impacto si falla: crítico
- Validado por:

### RL-019: Apelar la sentencia en abreviado
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso abreviado la sentencia se apela en un plazo máximo de 5 días.
- Fuente: CPC art. 491, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el lunes 8.
- Excepciones: fecha de notificación efectiva en duda (RL-005 a RL-007).
- Impacto si falla: crítico
- Validado por:

### RL-020: Contestar la demanda en sumarísimo
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso sumarísimo el demandado tiene 5 días para contestar la demanda, junto con la cual presenta las excepciones.
- Fuente: CPC arts. 552 y 554, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el lunes 8.
- Excepciones: no hay reconvención (art. 559). Algunos asuntos sumarísimos son de familia (alimentos) y pueden tener reglas propias no analizadas aquí.
- Impacto si falla: crítico
- Validado por:

### RL-021: Apelar la sentencia en sumarísimo
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso sumarísimo la sentencia, el auto que declara fundada una excepción y el que declara improcedente la demanda se apelan dentro del tercer día de notificados.
- Fuente: CPC art. 556 (modificado por Ley 31464), [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: la sentencia de alimentos se apela sin efecto suspensivo (sigue ejecutándose).
- Impacto si falla: crítico
- Validado por:

### RL-022: Subsanar demanda inadmisible (regla general)
- Estado: PROPUESTA
- Materia: civil
- Regla: Si la demanda es declarada inadmisible (tiene un defecto corregible), el juez da un plazo no mayor de 10 días para subsanar.
- Fuente: CPC art. 426, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: resolución con plazo de 10 días notificada el lunes 1 de marzo de 2027; vence el lunes 15.
- Excepciones: la resolución puede fijar menos días; sumarísimo (RL-023). Debe usarse el número de la resolución, no siempre 10.
- Impacto si falla: crítico
- Validado por:

### RL-023: Subsanar demanda inadmisible en sumarísimo
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso sumarísimo el demandante subsana la demanda inadmisible en 3 días.
- Fuente: CPC art. 551, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificada el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: ninguna identificada.
- Impacto si falla: crítico
- Validado por:

### RL-024: Contradicción en proceso de ejecución
- Estado: PROPUESTA
- Materia: civil
- Regla: En el proceso de ejecución (cobro apoyado en un documento que ya obliga a pagar) el ejecutado puede contradecir dentro de 5 días de notificado el mandato.
- Fuente: CPC art. 690-D, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: mandato notificado el lunes 1 de marzo de 2027; vence el lunes 8.
- Excepciones: si el título es de naturaleza judicial el plazo es de 3 días (vencería el jueves 4).
- Impacto si falla: crítico
- Validado por:

### RL-025: Reposición contra decretos
- Estado: PROPUESTA
- Materia: civil
- Regla: La reposición (pedir al mismo juez que revise un decreto de mero trámite) se interpone en 3 días desde la notificación.
- Fuente: CPC art. 363, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificado el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: si el decreto se dicta en audiencia, se interpone oralmente en el acto.
- Impacto si falla: medio
- Validado por:

### RL-026: Apelar autos dictados fuera de audiencia
- Estado: PROPUESTA
- Materia: civil
- Regla: El auto (resolución que decide un punto del juicio sin ser sentencia) dictado fuera de audiencia se apela en 3 días.
- Fuente: CPC arts. 376 y 377, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificado el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: el auto dictado en audiencia se apela en la misma audiencia; requiere tasa (art. 367).
- Impacto si falla: crítico
- Validado por:

### RL-027: Casación
- Estado: PROPUESTA
- Materia: civil
- Regla: La casación (recurso extraordinario ante la Corte Suprema) se interpone en 10 días contados desde el día siguiente de la notificación, más el término de la distancia cuando corresponda.
- Fuente: CPC art. 391 (modificado por Ley 31591), [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: sentencia de segunda instancia notificada el lunes 1 de marzo de 2027; vence el lunes 15 (sin distancia).
- Excepciones: solo procede con requisitos (arts. 386 a 388); requiere tasa.
- Impacto si falla: crítico
- Validado por:

### RL-028: Queja
- Estado: PROPUESTA
- Materia: civil
- Regla: La queja (reclamo porque negaron un recurso) se interpone dentro de 3 días contados desde el día siguiente de notificada la denegatoria.
- Fuente: CPC arts. 401 a 403, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: denegatoria notificada el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: requiere anexos y tasa propios.
- Impacto si falla: crítico
- Validado por:

### RL-029: Proponer puntos controvertidos
- Estado: PROPUESTA
- Materia: civil
- Regla: Notificado el auto de saneamiento (el que declara que el juicio está formalmente en orden), las partes proponen los puntos en discusión dentro del tercer día.
- Fuente: CPC art. 468, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: notificado el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: no verificada su aplicación en sumarísimo.
- Impacto si falla: medio
- Validado por:

### RL-030: Alegatos
- Estado: PROPUESTA
- Materia: civil
- Regla: En conocimiento y abreviado los alegatos (resumen escrito de por qué se debe ganar) se presentan en un plazo común no mayor de 5 días de concluida la audiencia de pruebas.
- Fuente: CPC art. 212, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: audiencia concluida el lunes 1 de marzo de 2027; vence el lunes 8.
- Excepciones: el plazo se cuenta desde la audiencia, no desde una notificación.
- Impacto si falla: medio
- Validado por:

### RL-031: Pedir informe oral en la vista de la causa
- Estado: PROPUESTA
- Materia: civil
- Regla: El abogado que quiera informar oralmente en la vista de la causa (audiencia ante el tribunal de apelación) lo comunica dentro del tercer día de notificada la fecha de la vista.
- Fuente: CPC art. 375, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: fecha de vista notificada el lunes 1 de marzo de 2027; vence el jueves 4.
- Excepciones: ninguna identificada.
- Impacto si falla: medio
- Validado por:

### RL-032: Abandono del proceso
- Estado: DUDA
- Materia: civil
- Regla: El proceso en primera instancia cae en abandono si permanece 4 meses sin acto que lo impulse.
- Fuente: CPC arts. 346, 348, 350 y 351, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007). La regla tiene fuente; queda en DUDA porque no se verificó cómo se computan los meses (inicio, días inhábiles, vencimiento en feriado)
- Consultado: 2026-12-23
- Ejemplo: último acto de impulso el lunes 1 de marzo de 2027; el abandono se produciría alrededor del 1 de julio de 2027 (fecha exacta por confirmar).
- Excepciones: procesos y situaciones excluidos (art. 350) y paralizaciones que no cuentan.
- Impacto si falla: crítico
- Validado por:

---

## C. Escritos y representación

### RL-033: Forma del escrito
- Estado: PROPUESTA
- Materia: civil
- Regla: El escrito va mecanografiado o impreso, con márgenes mínimos de 3 cm a la izquierda y 2 cm a la derecha, por una sola cara, a doble espacio, numerado correlativamente por cada parte, con sumilla arriba a la derecha y anexos identificados.
- Fuente: CPC art. 130, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: tercer escrito de una parte ficticia presentado el jueves 4 de marzo de 2027: lleva número 3 y sus anexos se identifican como 3-A, 3-B.
- Excepciones: cómo se aplican márgenes y espaciado a la presentación electrónica no se verificó; idioma castellano, o quechua o aimara si está autorizado.
- Impacto si falla: medio
- Validado por:

### RL-034: Firma de parte y de abogado
- Estado: PROPUESTA
- Materia: civil
- Regla: El escrito se firma bajo la fecha y debe estar autorizado por abogado colegiado, con su nombre claro y número de registro, o no se le da trámite.
- Fuente: CPC arts. 131 y 132, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: escrito del jueves 4 de marzo de 2027 sin firma de abogado: no se tramita, y si era el último día del plazo el riesgo es perderlo.
- Excepciones: casos sin defensa obligatoria (por ejemplo alimentos) y firma solo del abogado según LOPJ art. 290, no verificados en su texto vigente.
- Impacto si falla: crítico
- Validado por:

### RL-035: Facultades especiales del representante
- Estado: PROPUESTA
- Materia: civil
- Regla: Para demandar, reconvenir, contestar, desistirse, allanarse o conciliar en nombre de otro se requieren facultades especiales otorgadas expresamente.
- Fuente: CPC arts. 74 y 75, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: un poder ficticio firmado el lunes 1 de marzo de 2027 que solo da facultades generales no basta para contestar una demanda que vence el lunes 15.
- Excepciones: delegación de representación al abogado en el primer escrito (art. 80), cuyo alcance debe revisar el abogado.
- Impacto si falla: crítico
- Validado por:

### RL-036: Renuncia del abogado o apoderado
- Estado: PROPUESTA
- Materia: civil
- Regla: La renuncia del representante surte efecto 5 días después de notificada personalmente al representado.
- Fuente: CPC art. 79, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: cliente notificado de la renuncia el lunes 1 de marzo de 2027: hasta el lunes 8 el renunciante sigue respondiendo por el caso (conteo en días hábiles, por confirmar).
- Excepciones: la forma exacta del conteo y de la notificación debe confirmarse.
- Impacto si falla: medio
- Validado por:

---

## D. Secreto profesional y datos personales (transversales)

Fuente de la Ley 29733 y de su Reglamento: [edición actualizada de El Peruano al 30/11/2024](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23). Se abrió y se leyó; no se verificaron cambios posteriores a esa fecha.

### RL-037: Secreto profesional y confidencialidad
- Estado: PROPUESTA
- Materia: civil
- Regla: El abogado debe guardar el secreto profesional, y quien trate datos personales debe mantener la confidencialidad incluso después de terminada la relación.
- Fuente: LOPJ art. 288 inc. 4, [copia del Poder Judicial](https://anc.pj.gob.pe/contenido/normas/lopl.pdf) (versión antigua), y Ley 29733 art. 17, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: un caso ficticio cerrado el viernes 5 de marzo de 2027 sigue siendo confidencial al año siguiente.
- Excepciones: consentimiento del titular, resolución judicial firme y razones de defensa, seguridad o salud pública, sin perjuicio del secreto profesional (art. 17). La Constitución, el Código Penal y el Código de Ética del Abogado no se verificaron en texto oficial.
- Impacto si falla: crítico
- Validado por:

### RL-038: Medidas de seguridad en sistemas
- Estado: PROPUESTA
- Materia: administrativo
- Regla: El sistema que trata datos personales debe controlar accesos (alta, baja, autenticación y privilegios revisados al menos cada semestre) y conservar por 2 años como mínimo los registros de quién vio, cambió, exportó o borró datos.
- Fuente: Reglamento (DS 016-2024-JUS) art. 46, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: una consulta a un expediente ficticio hecha el lunes 1 de marzo de 2027 debe seguir registrada al menos hasta el 1 de marzo de 2029; una revisión de privilegios hecha ese día obliga a la siguiente a más tardar en septiembre de 2027.
- Excepciones: se requiere además documento de seguridad (RL-049) e impedir copias por personal no autorizado.
- Impacto si falla: crítico
- Validado por:

### RL-039: Copias de respaldo
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Los datos personales se respaldan como mínimo cada semana, salvo que no hayan cambiado, y se verifica la integridad y recuperación de las copias.
- Fuente: Reglamento art. 51, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: copia del lunes 1 de marzo de 2027; con cambios posteriores, la siguiente no puede pasar del lunes 8.
- Excepciones: semana sin actualizaciones. Es un mínimo legal, no una recomendación suficiente para un estudio.
- Impacto si falla: crítico
- Validado por:

### RL-040: Notificar incidentes de seguridad
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Un incidente con datos sensibles, gran volumen, muchos afectados o perjuicio evidente se notifica a la Autoridad de Protección de Datos dentro de las 48 horas de conocido, y al titular afectado en sus derechos también dentro de 48 horas.
- Fuente: Reglamento art. 34, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: incidente conocido el lunes 1 de marzo de 2027 a las 10:00; vence el miércoles 3 a las 10:00.
- Excepciones: fuera de plazo se notifica explicando la demora; si es digital se avisa además al Centro Nacional de Seguridad Digital; el encargado (proveedor) avisa de inmediato al responsable (art. 36). El reglamento no dice si las 48 horas saltan fines de semana.
- Impacto si falla: crítico
- Validado por:

### RL-041: Plazos para atender derechos del titular
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Las solicitudes del titular de los datos se responden en máximo 8 días (información), 20 días (acceso) y 10 días (rectificación, cancelación u oposición), contados en días hábiles desde el día siguiente.
- Fuente: Reglamento art. 69 y definición de "días", [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: solicitudes presentadas el lunes 1 de marzo de 2027: información vence el jueves 11; rectificación el lunes 15; acceso el miércoles 31.
- Excepciones: acceso y rectificación pueden ampliarse una vez por igual plazo con justificación (art. 71); se suspende mientras falte información del solicitante (art. 70).
- Impacto si falla: medio
- Validado por:

### RL-042: Flujo transfronterizo de datos
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Enviar o alojar datos personales en otro país exige que ese país tenga protección adecuada o que se den garantías, y comunicarlo a la Autoridad.
- Fuente: Ley 29733 art. 15 y Reglamento arts. 18 a 21, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: si desde el lunes 1 de marzo de 2027 los datos de un cliente ficticio se alojan fuera del Perú, la comunicación debe estar hecha y las garantías firmadas.
- Excepciones: las del art. 15 (por ejemplo, ejecución de un contrato en el que el titular es parte). Si aplican al estudio o al proveedor debe confirmarlo un abogado.
- Impacto si falla: medio
- Validado por:

### RL-043: Inscripción del banco de datos
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Quien cree un banco de datos personales debe inscribirlo en el Registro Nacional de Protección de Datos Personales.
- Fuente: Reglamento art. 42, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: un estudio ficticio que empieza a registrar clientes el lunes 1 de marzo de 2027 debe tramitar la inscripción de su banco de clientes.
- Excepciones: el artículo no fija en su texto un plazo en días.
- Impacto si falla: medio
- Validado por:

### RL-044: Conservación por el proveedor del servicio
- Estado: PROPUESTA
- Materia: administrativo
- Regla: Quien trata datos por encargo de otro los suprime al terminar el servicio, pudiendo conservarlos con autorización hasta 2 años desde el último encargo.
- Fuente: Ley 29733 art. 30 y Reglamento art. 31.2, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: un estudio ficticio deja la plataforma el lunes 1 de marzo de 2027; con autorización, sus datos no se conservan más allá del 1 de marzo de 2029.
- Excepciones: otra norma que obligue a conservar (en ese caso se devuelven al responsable). El proveedor además no puede apropiarse de los datos (art. 29).
- Impacto si falla: medio
- Validado por:

---

## E. Reglas añadidas en la vuelta 1 de revisión

### RL-045: Prórroga de plazos por acuerdo de las partes
- Estado: DUDA
- Materia: civil
- Regla: Las partes no pueden prorrogar los plazos "con relación a determinados actos procesales", pero el artículo no dice cuáles son esos actos.
- Fuente: CPC, art. 146, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007). Se leyó el artículo y no contiene la lista; no se buscó jurisprudencia que la precise
- Consultado: 2026-12-23
- Ejemplo: plazo de 10 días notificado el lunes 1 de marzo de 2027, vence el lunes 15; las partes acuerdan por escrito dar 5 días más: no está determinado en qué actos ese acuerdo carece de efecto ni si en otros lo tiene. Mientras no se responda, la fecha a vigilar es el lunes 15.
- Excepciones: la suspensión del proceso por acuerdo de las partes con aprobación del juez (art. 319) es una figura distinta y sí está regulada.
- Impacto si falla: crítico
- Validado por:

### RL-046: Notificación en día inhábil o fuera de horario
- Estado: DUDA
- Materia: civil
- Regla: No se halló norma que diga desde cuándo cuenta una notificación judicial que ingresa a la casilla o se entrega por cédula en día inhábil o fuera de horario.
- Fuente: ninguna norma resuelve el caso. Normas relacionadas: CPC art. 141 (días hábiles de lunes a viernes sin feriados; para actuaciones fuera del despacho, de 7:00 a 20:00), [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007); LOPJ art. 124 (horas hábiles de 6:00 a 20:00), [copia antigua del Poder Judicial](https://anc.pj.gob.pe/contenido/normas/lopl.pdf); LOPJ art. 155-C, [Ley 30229](https://www.leyes.congreso.gob.pe/Documentos/Leyes/Textos/30229.pdf), que no menciona días inhábiles ni horas. El Acuerdo 15-2018 de salas penales, citado en el [auto TC 03180-2021-PA/TC](https://tc.gob.pe/jurisprudencia/2022/03180-2021-AA%20Resolucion.pdf), f. 13, habla de ingreso "a cualquier hora"; no es criterio civil
- Consultado: 2026-12-23
- Ejemplo: plazo de 3 días. Casilla, ingreso sábado 6 de marzo de 2027: según la lectura que se adopte, vence el miércoles 10, jueves 11 o viernes 12; si se entendiera ingresada el lunes 8, vence el viernes 12 (lectura A) o el lunes 15 (lectura B). Casilla, ingreso jueves 4 a las 22:00: vence el miércoles 10 o jueves 11 si cuenta como jueves, y el jueves 11 o viernes 12 si pasa al viernes. Cédula entregada el sábado 6, con las dos lecturas de RL-007: en la lectura A vence el miércoles 10 si se cuenta desde el lunes 8, o el jueves 11 si se entiende entregada el lunes 8; en la lectura B con días hábiles vence el jueves 11 (surte efecto el lunes 8) o el viernes 12 si se entiende entregada el lunes 8 (surte efecto el martes 9). Si el "día siguiente" de la lectura B fuera calendario (hipótesis sin fuente hallada), con entrega el sábado 6 surtiría efecto el domingo 7 y vencería el miércoles 10.
- Excepciones: el juez puede habilitar días y horas (CPC arts. 142 y 143), y una cédula entregada en momento inhábil podría discutirse como nula. Los límites de 6:00 y 7:00 no coinciden; el CPC se aplica con preferencia en lo civil según sus disposiciones finales, pero debe confirmarlo un abogado. La Ley 31736, sobre casillas de la administración pública, no se aplica al proceso judicial.
- Impacto si falla: crítico
- Validado por:

### RL-047: Inasistencia de ambas partes a la audiencia de pruebas
- Estado: PROPUESTA
- Materia: civil
- Regla: Si ninguna de las dos partes concurre a la audiencia de pruebas, el juez da por concluido el proceso.
- Fuente: CPC art. 203 (modificado por Ley 29057), [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: audiencia fijada el lunes 1 de marzo de 2027 a las 10:00; no concurre ninguna parte: ese día corresponde dar por concluido el proceso. La fecha de la audiencia no se aplaza.
- Excepciones: si concurre una sola parte, la audiencia se realiza con ella. La asistencia es personal (las personas jurídicas, por representantes) y otro representante solo se admite por causa grave o justificada y acreditada. En sumarísimo la audiencia única se rige supletoriamente por las reglas de pruebas (art. 557) y admite apoderado (art. 554); su alcance exacto debe confirmarlo un abogado.
- Impacto si falla: crítico
- Validado por:

### RL-048: Cambio de norma procesal con plazos en curso
- Estado: PROPUESTA
- Materia: civil
- Regla: Las normas procesales se aplican de inmediato, incluso a procesos en trámite, pero los plazos que ya empezaron continúan rigiéndose por la norma anterior.
- Fuente: CPC, Segunda Disposición Final, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=120007)
- Consultado: 2026-12-23
- Ejemplo: plazo de 10 días notificado el lunes 1 de marzo de 2027, que empieza el martes 2; una ley ficticia vigente desde el miércoles 3 lo reduce a 5 días: se mantienen los 10 y vence el lunes 15.
- Excepciones: la misma disposición mantiene la norma anterior para competencia, recursos ya interpuestos y actos con principio de ejecución. Una ley modificatoria puede fijar su propia regla transitoria. No se verificó su aplicación a normas fuera del CPC (por ejemplo la LOPJ) ni a una notificación hecha cuyo plazo aún no empezó.
- Impacto si falla: crítico
- Validado por:

### RL-049: Documento de seguridad de datos personales
- Estado: PROPUESTA
- Materia: administrativo
- Regla: El responsable del tratamiento de datos personales debe tener un documento de seguridad aprobado formalmente, con fecha cierta (que se pueda probar), actualizado y obligatorio para su personal, que incluya como mínimo los procedimientos de gestión de accesos, de privilegios y de verificación periódica de privilegios.
- Fuente: Reglamento (DS 016-2024-JUS) arts. 47 y 58, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23)
- Consultado: 2026-12-23
- Ejemplo: un estudio ficticio aprueba su documento el lunes 1 de marzo de 2027; si el viernes 5 cambia la forma de dar permisos, debe actualizarlo. El art. 47 no fija un plazo en días.
- Excepciones: el artículo exige además políticas internas sobre el ciclo de vida de los datos e inventario de datos y sistemas, señalando los sensibles. No se verificó si el proveedor (encargado) debe tener un documento propio.
- Impacto si falla: medio
- Validado por:

### RL-050: Oficial de datos personales
- Estado: DUDA
- Materia: administrativo
- Regla: Debe designar un oficial de datos personales (persona encargada de vigilar el cumplimiento) el responsable o encargado que sea entidad pública, que trate grandes volúmenes de datos, datos sensibles o datos con perjuicio evidente o que puedan afectar a muchas personas, o cuya actividad principal incluya datos sensibles.
- Fuente: Reglamento (DS 016-2024-JUS) art. 37 y Primera Disposición Complementaria Final, [El Peruano](https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=23). La norma tiene fuente; queda en DUDA porque su aplicación depende de cada estudio y proveedor
- Consultado: 2026-12-23
- Ejemplo: para los supuestos de tratamiento (no para entidades públicas), la obligación entra por ventas anuales: más de 2300 UIT desde el 30/11/2025; más de 1700 hasta 2300 UIT desde el 30/11/2026; más de 150 hasta 1700 UIT desde el 30/11/2027; hasta 150 UIT (microempresas) desde el 30/11/2028. Un estudio ficticio con ventas de 500 UIT que trate datos sensibles tendría que designarlo a más tardar el 30/11/2027.
- Excepciones: el oficial puede ser externo y no dedicado solo a eso (art. 38); su designación se comunica a la Autoridad en 15 días hábiles (art. 37.5). Los tramos se refieren a empresas: no se verificó cómo se aplican a un abogado o estudio que no lo sea. No designarlo cuando corresponde es infracción leve (art. 132).
- Impacto si falla: medio
- Validado por:
