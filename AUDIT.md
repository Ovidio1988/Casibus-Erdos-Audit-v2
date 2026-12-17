# Casibus Perplexis · Guía de revisión de las tres aportaciones

**17 de diciembre de 2026 · Segunda auditoría técnica, edición 2.0.1.** Se conserva cada entrega en su revisión pública. La carpeta pinned/ contiene una selección reproducible de fuentes de cada revisión, sin cambiar sus bytes. Los manuscritos de esta edición se leen por separado. Ningún dictamen externo se presupone.

La [primera ejecución pública](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/actions/runs/50018756228) detectó un error de tipos en la declaración de una familia de conjuntos del adaptador nuevo de Mathlib para el 644. Esta edición utiliza la notación de conjunto por comprensión en esa línea. CLARIFICATIONS.md reúne las comprobaciones puntuales sobre los tres manuscritos.

## Qué puede comprobar un tercero

| Estudio | Afirmación comprobada con Lean estándar | Límite |
|---|---|---|
| 167, grado cuatro | En un grafo partido, si todos los vértices de la parte independiente tienen grado como máximo cuatro, el mínimo de aristas que corta todos los triángulos es como máximo dos veces el máximo de triángulos disjuntos en aristas. | No hay cota sobre el grado de los vértices de la parte completa. El antiguo caso B y el grado cinco general quedan fuera. |
| 167, ampliación | Se admite un vértice excepcional de grado arbitrario. Se demuestran otros criterios suficientes para varias excepciones y condiciones necesarias de un posible contraejemplo. | Para aplicar cada teorema hay que cumplir su propia hipótesis. No se ha cubierto todo grafo partido. |
| 644 | En familias de conjuntos de doce, si cada selección de hasta siete conjuntos se cubre con dos puntos, diez puntos bastan para toda la familia y a veces son necesarios. | Se fija un valor de la función. La cota inferior era conocida. Las preguntas sobre límites permanecen fuera del resultado. |

## De lo escrito a lo demostrado

Para los grafos, TuzaBridge.lean caracteriza los triángulos como conjuntos de exactamente tres vértices adyacentes dos a dos. Dos miembros de un empaquetamiento comparten a lo sumo un vértice. Al borrar una arista se eliminan sus dos orientaciones. El módulo transporta el enunciado entre listas numeradas y vértices de tipo arbitrario con partición finita. La prueba incluye el tipo vacío. TuzaExtras.lean transfiere los criterios de una excepción, número de vértices, suma de grados y unión de pares. Los certificados de densidad, mezcla, pivotes y obstrucción conservan su dominio numerado y sus premisas. El módulo TuzaControls.lean somete estas decisiones a siete ejemplos pequeños.

Para las familias de conjuntos, Bridge644.lean elimina la dependencia del orden de las listas mediante predicados extensionales. Prueba que una cota natural b sirve exactamente cuando b es al menos diez. También acredita la versión finita, con un testigo de 22 puntos. En la tabla que descarta contraejemplos, la primera petición fuerza D y la segunda determina la forma de E. Se vuelve a utilizar la segunda fila con la terna modificada para obtener F. El tamaño cuatro de la intersección de E y F ya estaba excluido. La tercera aplicación es indispensable en este argumento.

## Cómo interpretar las pruebas

1. **Integridad.** pins.json enlaza cada fuente de las tres revisiones con su identificador de objeto de Git y su SHA-256. SHA256SUMS cubre el contenido de la edición salvo el propio manifiesto. Se debe comparar el resumen del ZIP con el publicado en el mismo commit de GitHub.
2. **Lógica.** Los registros degree.log, split.log y sets.log en logs/ documentan las compilaciones aisladas, la inspección de axiomas y la repetición desde cero del verificador oficial. El lanzador exige que no cambien los objetos ni las fuentes entre el inicio y el fin de esa repetición. Es el mismo núcleo de Lean. El intento adicional local con Lean4Lean terminó con código 137 y no se contabiliza como verificación.
3. **Pruebas negativas.** El grafo completo de cuatro vértices impide sustituir el factor dos por uno. Se comprueba que Lean rechaza el cambio por la razón prevista. Las pruebas aritméticas alteran testigos y certificados, incluyen variantes equivalentes y detectan el fallo de las aserciones de Python bajo optimización. Se mantienen los originales en pinned/.
4. **Comprobación independiente de los cálculos.** Para el 167 se contrastan los tamaños exactos de los dos óptimos en matrices pequeñas, incluidos 213 casos contrastados además por enumeración de subconjuntos. Los seis grafos mayores aportan testigos, sin afirmar optimalidad. Para el 644 se verifica el certificado superior con un segundo lector y se contrasta la cota inferior enumerando perfiles por una vía distinta del certificado de pesos. Este código se desarrolló en el mismo proyecto y no constituye arbitraje independiente.
5. **Correspondencia externa.** Los archivos formal167.log y formal644.log acreditan el cotejo del texto seleccionado de Formal Conjectures. Los trabajos math167 y math644 en GitHub Actions comprueban por separado la compilación real de los adaptadores. El contraste de texto carece por sí solo de ese alcance. El proyecto de referencia y Mathlib se identifican por revisiones completas en los scripts.
6. **Novedad y revisión.** Antes de atribuir prioridad se debe contrastar cada hipótesis con las referencias de los manuscritos y pedir a un especialista que busque deducciones de resultados anteriores. Que una conjetura general esté abierta no establece que cada caso particular sea nuevo. Un acuse, una revisión automática y un dictamen científico son evidencias diferentes.

## Guía para una revisión adversarial

Buscar en primer lugar la hipótesis más débil que invalide un paso. Para el 167 revisar la financiación de los triángulos residuales, vértices aislados, orientaciones y propuestas que compiten por una arista. Para el 644 comprobar el orden de las exclusiones, el transporte de las etiquetas y la repetición de la fila 70. Pedir siempre un contraejemplo concreto o una referencia anterior con número de teorema e implicación detallada. Distinguir cualquier defecto de exposición de un error en la lógica.
