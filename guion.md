# Guion de la Defensa del TFG — PANOT

**Duración objetivo:** 15–20 minutos  
**Consejo general:** habla despacio, mira al tribunal, señala los diagramas. No leas el slide.

---

## 1. Portada (~20s)

> Buenos días. Mi nombre es Ángel Rodríguez Morán y voy a presentar mi Trabajo de Fin de Grado: PANOT, una plataforma móvil para la gestión de relaciones personales mediante la captura asistida de interacciones. Tutorizado por Elvira Amador Domínguez.

---

## 2. Motivación (~1:30)

> Empecemos por el problema que intenta resolver este proyecto.
>
> Nuestro cerebro no está diseñado para retener los detalles de todas nuestras interacciones sociales. Conocemos a alguien en un evento, hablamos de sus intereses, de su trabajo... y a las dos semanas se nos ha olvidado la mitad.
>
> ¿Qué herramientas existen hoy? Los CRMs tipo Salesforce, que están pensados para ventas, no para relaciones personales. Los contactos del teléfono, que son una agenda estática sin contexto. Y los PRM con inteligencia artificial como Monica o Dex, que son complejos y acaban transfiriendo la carga cognitiva al usuario.
>
> PANOT nace para cubrir ese hueco: una plataforma móvil que humaniza la gestión de relaciones personales. ¿Cómo? Mediante tres pilares: captura por voz, procesamiento con un sistema multi-agente, y un grafo de conocimiento que estructura toda la información.

---

## 3. Transición → Objetivos (~5s)

_(No hablar, solo dar tiempo a que se vea la estructura)_

---

## 4. Objetivos (~1:00)

> El objetivo general del TFG es desarrollar esta plataforma completa.
>
> Se desglosa en cuatro objetivos específicos: primero, desarrollar un motor de procesamiento semántico basado en agentes; segundo, diseñar una arquitectura local-first que funcione sin conexión; tercero, implementar una experiencia voice-first donde el usuario solo tenga que hablar; y cuarto, ejecutar el ciclo completo de lanzamiento en la App Store.

---

## 5. Contexto tecnológico (~40s)

> Este es el mapa tecnológico del proyecto. _(señalar el diagrama)_
>
> En el frontend usamos Expo con React Native para tener una app multiplataforma. En el backend, Supabase como BaaS con PostgreSQL. Para la observabilidad, PostHog y LangSmith. LangChain para orquestar el sistema multi-agente. Y Stripe para la gestión de pagos.

---

## 6. Transición → Análisis (~5s)

---

## 7. Metodología: Lean Startup (~1:00)

> El TFG sigue la metodología Lean Startup de Eric Ries. En concreto, materializa la fase de Construir del ciclo construir-medir-aprender.
>
> El éxito del proyecto no se mide por la cantidad de funcionalidades, sino por la capacidad de generar aprendizaje validado. Por eso, el objetivo es construir un producto mínimo viable, un artefacto que permita validar si la propuesta aporta valor real.

---

## 8. Hipótesis de Valor (~1:15)

> Para guiar el desarrollo del PMV, definimos tres premisas que hay que validar.
>
> Primera: captura sin fricción. Si el esfuerzo de registrar información no es cercano a cero, los usuarios no lo harán. La interfaz voice-first resuelve esto.
>
> Segunda: continuidad relacional. El usuario necesita una cronología estructurada de sus encuentros para eliminar la incertidumbre del "¿dónde lo dejamos?".
>
> Y tercera: entendimiento contextual. El valor de un contacto no son sus datos demográficos, sino su contexto: intereses, emociones, una relación que evoluciona.
>
> De estas tres premisas derivamos 9 historias de usuario y 17 requisitos funcionales organizados en 5 features.

---

## 9. Requisitos del Sistema (~45s)

> Aquí tenéis el resumen. A la izquierda, las 9 historias de usuario agrupadas por hipótesis: tres de captura, tres de continuidad y tres de entendimiento.
>
> A la derecha, los 17 requisitos funcionales organizados en 5 features: gestión de contactos, captura por voz, registro de interacciones, el motor semántico y el grafo de conocimiento. Más 8 requisitos no funcionales, de los cuales destacaría la disponibilidad offline del 100% y el coste por operación menor a un centavo.

---

## 10. Transición → Diseño (~5s)

---

## 11. Arquitectura del Sistema (~1:00)

> Esta es la arquitectura general del sistema. _(señalar las distintas capas/componentes del diagrama)_
>
> _(Adaptar según lo que muestre el diagrama: describir las capas principales, cómo fluye la información desde la app hasta el backend y de vuelta, dónde encaja el procesamiento con agentes, etc.)_

---

## 12. Decisiones de Diseño — ADRs (~1:15)

> La arquitectura se fundamenta en 5 decisiones de diseño documentadas como ADRs. Voy a destacar las tres más relevantes.
>
> La primera, y probablemente la más importante: arquitectura offline-first. La app se usa en contextos de networking —eventos, conferencias— donde la conexión es intermitente. Por eso, todos los datos se persisten localmente y se sincronizan con Supabase cuando hay conexión. Resultado: el 100% de las funcionalidades core disponibles sin internet.
>
> La segunda: un worker por usuario. Cada usuario tiene su propia cola de trabajo con procesamiento secuencial, para evitar condiciones de carrera sobre el grafo. Pero entre usuarios distintos, el procesamiento es paralelo.
>
> Y la tercera: sistema multi-agente. En lugar de un flujo lineal, un orquestador delega en agentes especializados. Esto hace el sistema modular y extensible.

---

## 13. Sistema Multi-Agente (~1:00)

> Aquí vemos el diagrama del sistema multi-agente. _(señalar el diagrama)_
>
> El flujo empieza cuando el usuario habla: la transcripción se hace on-device, sin conexión. Eso genera un trabajo que entra en la cola del usuario y despierta al worker. El worker envía el contenido al orquestador, que decide qué agentes necesita invocar. Hay dos agentes principales: el ContactAgent, que gestiona el CRUD de contactos, y el GraphAgent, que se encarga del grafo semántico.

---

## 14. Grafo de Conocimiento (~45s)

> El grafo de conocimiento es el corazón del sistema. _(señalar la captura)_
>
> Tiene dos tipos de nodos: los nodos Contact, uno por cada contacto del usuario, y los nodos Concept, que representan intereses, hobbies, empresas, emociones... Las aristas son relaciones semánticamente tipadas: "practica", "estudia_en", "le_interesa"...
>
> Un punto importante de implementación: está construido como graph-on-SQL sobre PostgreSQL, con pgvector para búsqueda vectorial. No necesitamos una base de datos de grafos dedicada.

---

## 15. Matching Semántico (~45s)

> Ahora viene la parte más interesante del sistema. Cuando el GraphAgent procesa un concepto nuevo, genera su embedding y calcula la similitud coseno con todos los nodos existentes.
>
> Si la similitud es mayor o igual a 0,90, reutiliza el nodo existente: son el mismo concepto. Si está entre 0,47 y 0,90, crea un nodo nuevo pero lo relaciona con el existente: son conceptos distintos pero vinculados. Y si es menor a 0,47, simplemente crea un nodo nuevo sin relación.
>
> Vamos a ver cómo funciona esto con un ejemplo real.

---

## 16. Ejemplo Real — Paso 1: Pedro (~20s)

> El usuario registra a Pedro por voz: dice que estudia en la Complutense ingeniería industrial, que le gusta el pádel y leer sobre estoicismo. El sistema transcribe, procesa y genera este grafo automáticamente.

---

## 17. Ejemplo Real — Paso 2: Pepe (~20s)

> Después, el usuario registra a Pepe: profesor en la Complutense, enseña física, juega al pádel. El sistema genera su grafo, pero además busca coincidencias con los nodos que ya existen.

---

## 18. Matching — Universidad Complutense (~30s)

> Y aquí es donde ocurre la magia. El sistema ejecuta findSimilarNodes y detecta que "Universidad Complutense" ya existe como concepto de Pedro, con una similitud de 0,89. Como está entre 0,47 y 0,90, crea un nodo nuevo para Pepe y lo relaciona con el existente mediante una arista RELACIONADO_CON. Se puede ver aquí en el grafo.

---

## 19. Matching — Pádel (~30s)

> Lo mismo ocurre con "pádel", pero esta vez la similitud es 0,99: prácticamente idéntico. Como es mayor a 0,90, directamente reutiliza el nodo existente. Ambos contactos quedan conectados a través del mismo nodo, sin que el usuario haya hecho nada.
>
> Esto es lo que valida la tercera hipótesis: el sistema descubre conexiones entre tus contactos de forma autónoma.

---

## 20. Transición → Implementación (~5s)

---

## 21. Ciclo de Desarrollo (~45s)

> Para el proceso de desarrollo seguí GitFlow con ramas feature efímeras y fusión mediante Pull Requests. La gestión del trabajo fue con un tablero Kanban con un límite de una tarea simultánea, lo que me permitió mantener el foco y la trazabilidad completa entre issues y PRs.

---

## 22. Evolución Cronológica (~45s)

> El desarrollo duró 4 meses. En octubre: la base offline-first, autenticación y el módulo de transcripción panot-speech. En noviembre: gestión de contactos, importación de agenda y creación por voz. En diciembre: el sistema multi-agente, la cola de trabajos, Stripe y observabilidad. Y en enero: la landing web, el cierre de producto, y el lanzamiento en App Store y Product Hunt.
>
> En total, 5 repositorios en la organización panot-hq. La app fue aprobada en la App Store tras 3 iteraciones con el equipo de revisión de Apple.

---

## 23. Transición → Resultados (~5s)

---

## 24. Verificación y Métricas (~1:00)

> En cuanto a resultados: se cumplen el 100% de los requisitos, tanto los 17 funcionales como los 8 no funcionales. La app está aprobada en la App Store y publicada en Product Hunt.
>
> En rendimiento: la latencia media del procesamiento es de 33 segundos, dentro del umbral de 35. Y el coste medio por operación es medio centavo, dejando un 50% de margen respecto al umbral de un centavo. Esto confirma la viabilidad económica del sistema.
>
> Importante: la latencia no afecta a la experiencia porque el procesamiento es asíncrono. El usuario no espera: la app funciona en local mientras la cola trabaja en segundo plano.

---

## 25. Transición → Demo (~5s)

---

## 27. Demo (~2:00–3:00)

> Vamos a ver el sistema funcionando.
>
> _(Hacer la demo: crear un contacto por voz, mostrar el grafo generado, crear otro contacto, mostrar cómo se detectan las conexiones. Tener preparado un vídeo como plan B.)_

---

## 28. Transición → Conclusiones (~5s)

---

## 29. Contribuciones y Trabajo Futuro (~1:00)

> Para terminar, las contribuciones de este TFG son cuatro.
>
> Primera: el diseño e implementación de un sistema multi-agente para procesamiento semántico de interacciones personales.
>
> Segunda: un grafo de conocimiento con matching semántico vectorial sobre PostgreSQL, que descubre conexiones entre contactos de forma autónoma.
>
> Tercera: una arquitectura offline-first con sincronización diferida, con el 100% de funcionalidades disponibles sin conexión.
>
> Y cuarta: un producto completo publicado en la App Store y lanzado en Product Hunt, validando el ciclo completo de desarrollo y lanzamiento.
>
> Como trabajo futuro: una versión Android con módulo nativo de transcripción, la migración a inferencia on-device con Apple Intelligence para privacidad total, y un backend propio para eliminar el vendor lock-in de Supabase.

---

## 30. ¿Preguntas? (~0s)

> Y con esto termino. Quedo a vuestra disposición para cualquier pregunta. Muchas gracias.

---

## Tiempos aproximados por sección

| Sección                                                        | Slides            | Tiempo     |
| -------------------------------------------------------------- | ----------------- | ---------- |
| Introducción (Motivación)                                      | 1                 | 1:30       |
| Objetivos + Contexto                                           | 2                 | 1:40       |
| Análisis (Metodología + Hipótesis + Requisitos)                | 3                 | 3:00       |
| Diseño (Arquitectura + ADRs + Multi-Agente + Grafo + Matching) | 5                 | 4:45       |
| Ejemplo Real (Pedro + Pepe + 2 matchings)                      | 4                 | 1:40       |
| Implementación (Ciclo + Cronología)                            | 2                 | 1:30       |
| Resultados (Métricas)                                          | 1                 | 1:00       |
| Demo                                                           | 1                 | 2:30       |
| Conclusiones                                                   | 1                 | 1:00       |
| **Total**                                                      | **~23 contenido** | **~18:00** |
