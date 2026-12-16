# FamilIA

Sistema de aprendizaje de **Medicina Familiar y Comunitaria** (asignatura 1960, 5.º del Grado en Medicina, Universidad Miguel Hernández de Elche), construido a partir de su guía docente del curso 2026-2027. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/familia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24128865.svg)](https://doi.org/10.5281/zenodo.24128865)

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

> **Versión 3.0, contenido pendiente de revisión.** Las 40 preguntas del banco, los 30 pacientes simulados, sus segundas visitas, las 30 preguntas del tutor oral y sus explicaciones se han redactado para esta app a partir de la guía docente y aún no los ha revisado el profesorado coautor. No son preguntas de examen reales ni sustituyen a la bibliografía ni a la docencia.

## Novedades de la versión 3.0 (petición del profesorado)

- **30 pacientes simulados** repartidos por las 8 unidades docentes de la guía (U1 4 · U2 3 · U3 6 · U4 5 · U5 3 · U6 4 · U7 2 · U8 3), con filtro por unidad en el cupo. Cada uno tiene guion de 14 temas, puntos docentes y los elementos clave del juicio clínico y del plan, en español, inglés y portugués. Incluyen incapacidad temporal, hiperfrecuentación, certificado de defunción, comunidad, incertidumbre, cribado con decisión compartida, diabetes, insuficiencia cardiaca, ánimo, EPOC, adolescencia, menopausia, violencia de pareja, posparto, inercia clínica, anticoagulación, alcohol, ejercicio, vacunas, valoración geriátrica, atención domiciliaria, final de vida y dolor oncológico.
- **Tutor oral con 30 preguntas cortas** (de 2 a 5 por unidad). El estudiante responde en voz alta o por escrito; el código comprueba qué ideas clave ha dicho y muestra la respuesta de referencia. Con clave, la IA comenta la respuesta (citas verificadas por el código) y repregunta. No pone notas.
- **Entrega evaluable.** En «Tu progreso», el estudiante descarga un JSON (`familia/3`) con su nombre, su grupo y todo su trabajo (respuestas, consultas, tutor oral, simulacros), sin texto libre. Lleva una huella SHA-256 que detecta cambios hechos a mano.
- **Panel del profesorado con clave.** Sección aparte (desde «La guía docente», o `?profesorado` en la URL). Se sube un lote de JSON y el panel recalcula todo desde los eventos: dominio por resultado de aprendizaje, pacientes atendidos por unidad, competencias de la entrevista, segundas visitas, tutor oral y simulacros. Da un índice orientativo con pesos editables (por defecto, 40 % conocimiento, 30 % consultas, 20 % tutor oral y 10 % simulacro), marca los archivos modificados o duplicados, y exporta CSV y Word. El estudiante ve en «Tu progreso» el mismo cálculo.

## Qué hace

- **Ruta adaptativa.** Diagnóstico inicial con una pregunta por cada uno de los 8 resultados de aprendizaje (texto literal de la guía). Después, el código elige la siguiente pregunta con reglas deterministas y explicables (repasos espaciados, resultado de aprendizaje con menos dominio, intercalado). El dominio se estima con un modelo tipo Elo.
- **Cupo de 30 pacientes simulados** por voz o por escrito; el paciente responde en voz alta. Consulta presencial o telefónica y modo ECOE con cronómetro (7 o 10 minutos). Al terminar: juicio clínico y plan, lista de competencias calculada por el código y puntos docentes. Carmen, Antonio, Rosa y Lucía vuelven en una segunda visita cuya evolución decide el código según lo explorado y acordado.
- **Tutor oral**, **laboratorio de decisiones** (valores predictivos, NNT y adherencia), **simulacro** con la regla de la guía, **progreso** con calculadora de la nota final, informe Word, CSV y JSON, y exportación del banco a Moodle (GIFT).

## Qué hace el código y qué hace la IA

El código hace la ruta, la corrección, los cálculos, la cobertura de la entrevista, la detección del juicio, del plan y de las ideas clave, la evolución entre visitas, la evaluación del panel y la verificación de citas. La IA (con la clave de OpenAI, Google Gemini o Anthropic Claude de cada persona) solo interpreta al paciente, comenta la entrevista y hace de tutor oral, si se pide. **La IA nunca pone notas**, y el índice del panel es orientativo: la nota la decide el profesorado.

## Privacidad

- Todo se guarda solo en el navegador (IndexedDB).
- Con clave de IA, lo que sale hacia el proveedor elegido va con correos, DNI/NIE y teléfonos enmascarados, y antes del primer envío se muestra lo que sale.
- El dictado por voz usa el reconocimiento del navegador: en Chrome y Edge el audio puede procesarse en servidores de Google o Microsoft.
- Los pacientes son ficticios: no deben escribirse datos de pacientes reales.
- La entrega al profesorado lleva el nombre que escribe el estudiante, pero nunca el texto que escribió o dijo. El JSON anónimo lleva solo un seudónimo.
- El panel del profesorado lee los archivos en el navegador del profesor: no se suben a ningún servidor. Los archivos con nombres son datos personales; guárdalos según la normativa de la universidad.

## Límites

- Contenido clínico pendiente de revisión por el profesorado.
- La detección de temas, del juicio y del plan, y de las ideas clave es por palabras clave: es orientativa. Una idea correcta dicha con otras palabras puede no reconocerse, y una lista de palabras clave sin sentido podría puntuar.
- **La clave del profesorado no es seguridad real**: está en una app pública de un solo fichero, y solo evita que los estudiantes entren al panel por accidente. El panel no da acceso a ningún dato que el profesor no haya subido él mismo.
- **La huella no es una firma**: detecta un JSON editado a mano, pero quien lea el código puede recalcularla. Para evaluación sumativa, conviene que la entrega se haga desde un ordenador supervisado o contrastarla con una prueba presencial.
- El índice de progreso mide el trabajo hecho en la app, no la competencia clínica, y su validez como instrumento de evaluación no se ha estudiado.
- Las segundas visitas tienen dos guiones por paciente (buena o mala evolución) y solo en 4 pacientes.
- Que la práctica de recuperación y espaciada funcione en general (Dunlosky et al., 2013, https://doi.org/10.1177/1529100612453266) no demuestra que esta app mejore el rendimiento. Para publicar resultados hace falta aprobación del comité de ética (OEP de la UMH), consentimiento informado y, idealmente, un diseño preregistrado con grupo de comparación.

## Pruebas realizadas

**v3.0:** lógica pura en Node: 30 pacientes con guion completo en tres idiomas; ningún guion usa sus propios términos prohibidos; cada etiqueta del juicio y del plan, y cada respuesta de referencia del tutor, se detecta con sus propias palabras clave en los tres idiomas; evaluación determinista, con pesos editables y la mejor consulta de cada paciente; huella que detecta un cambio de nombre o de datos; SHA-256 contrastado con el de Node. Además, 40 comprobaciones en Chromium con IA simulada: filtro por unidad, cierre y competencias de un caso nuevo, paciente con cuidadora, tutor con ideas clave, cita inventada y nota eliminada, entrega con nombre y sin texto libre, panel con clave incorrecta y correcta, y un lote con un archivo modificado, un duplicado antiguo, un JSON roto y uno de otra asignatura. También CSV y Word del lote, tres idiomas en las nueve pantallas, móvil sin desborde y CSP. Las comprobaciones de la v2.0 sobre consultas siguen pasando. No se ha probado con claves reales ni con usuarios.

## Autoría

- Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)
- Domingo Luis Orozco Beltrán (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-8231-2635](https://orcid.org/0000-0002-8231-2635)
- María Concepción Carratalá Munuera (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-1303-6294](https://orcid.org/0000-0002-1303-6294)
- Salvador Pertusa Martínez (Universidad Miguel Hernández de Elche)
- Juan Manuel Zazo Menargues (Universidad Miguel Hernández de Elche)
- Vicente Francisco Gil Guillén (Universidad Miguel Hernández de Elche) · ORCID [0000-0003-3793-9786](https://orcid.org/0000-0003-3793-9786)
- Manuel Sánchez Mollá (Universidad Miguel Hernández de Elche)
- Enrique Hermida Campa (Universidad Miguel Hernández de Elche)
- Adriana López-Pineda (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-2117-0178](https://orcid.org/0000-0002-2117-0178)
- Rafael Piñol Pleguezuelos (Universidad Miguel Hernández de Elche)
- Manuel Carlos Salas Tomás (Universidad Miguel Hernández de Elche)
- Concepción Sánchez Botella (Universidad Miguel Hernández de Elche)
- Rafael Gandulla Soriano (Universidad Miguel Hernández de Elche)
- María José Ramos Maestre (Universidad Miguel Hernández de Elche)
- Inmaculada Candela García (Universidad Miguel Hernández de Elche)
- Ana Margarita González Ferreño (Universidad Miguel Hernández de Elche)

Construida a partir de la Guía Docente de la asignatura 1960 Medicina Familiar y Comunitaria (curso 2026-2027). Roles (CRediT): Fernando Borrás Rocher, conceptualización y software; profesorado de la asignatura, recursos (guía docente) y validación del contenido (pendiente). Todos los autores aceptan la licencia MIT.

## Cómo citar

Borrás Rocher, F.; Orozco Beltrán, D.; Carratalá Munuera, M.; Pertusa Martínez, S.; Zazo Menargues, J.; Gil Guillén, V.; Sánchez Mollá, M.; Hermida Campa, E.; López-Pineda, A.; Piñol Pleguezuelos, R.; Salas Tomás, M.; Sánchez Botella, C.; Gandulla Soriano, R.; Ramos Maestre, M.; Candela García, I.; González Ferreño, A. (2026). *FamilIA* (v3.0.0) [Software]. DOI: [10.5281/zenodo.24128865](https://doi.org/10.5281/zenodo.24128865)

## Licencia

MIT. Véase [LICENSE](LICENSE). El contenido docente (preguntas y casos) se publica también bajo MIT a petición de los autores.
