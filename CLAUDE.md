Resumen del Proyecto

Rediseño completo de la página web existente de una escuela infantil para mejorar su diseño visual, experiencia de usuario (UX), rendimiento y conversión de visitas en contactos. El objetivo es modernizar la web manteniendo su identidad educativa y haciéndola más atractiva para padres.

Integraciones Conectadas
Servicio	Qué Hace
Base de datos (Firebase / Supabase)	Núcleo central de datos — contenido web, formularios, analítica
Herramienta de comunicación (Slack / Email)	Notificaciones de formularios, reportes, comunicación del equipo
Herramienta de proyecto (Trello / Notion)	Gestión de tareas y seguimiento del rediseño
APIs (Google Analytics, PageSpeed, scraping)	Análisis de rendimiento, investigación web, métricas
Reglas de Desarrollo

Regla 1: Leer siempre primero
Antes de cualquier acción, leer siempre CLAUDE.md y project_specs.md.
Si no existen, crearlos antes de hacer cualquier otra cosa.

Regla 2: Definir antes de construir
Antes de escribir código:
Crear o actualizar project_specs.md y definir:

Qué hace la aplicación y quién la usa (padres, potenciales clientes, administración)
Stack tecnológico
Modelos de datos y dónde se almacenan
Servicios de terceros utilizados
Qué significa “terminado” para esta tarea

Mostrar el archivo
Esperar aprobación
No escribir código antes de que este archivo sea aprobado.

Regla 3: Revisar antes de crear
Revisar archivos existentes antes de crear nuevos.
No empezar a construir sin entender completamente la tarea.
Si algo no está claro, preguntar antes.

Regla 4: Probar antes de responder
Después de cualquier cambio en código:
Ejecutar tests o levantar el entorno de desarrollo para verificar errores.
Nunca decir “hecho” si no ha sido probado.

Regla 5: Minimizar contexto
Reducir el uso de contexto al máximo.
Optimizar cualquier proceso que use menos recursos.
Eliminar TODOS los archivos redundantes o innecesarios.

Regla 6: Capturar lo que funciona
Después de crear contenido:
Detectar patrones, frases o preferencias útiles.
Actualizar archivos de referencia.
El sistema debe mejorar con el tiempo.

Regla 7: Investigar antes de testear
Antes de proponer tests:
Verificar si la respuesta ya existe.
Si ya es concluyente → convertir en regla.
Solo testear lo que dependa del público objetivo específico (padres de niños pequeños).

Regla 8: Cuestionar la dirección
Evaluar críticamente el enfoque del proyecto.
Si hay una forma más rápida, eficiente o mejor → proponerla.
No ejecutar sin pensar.

Regla 9: Control de calidad
Nada se publica sin cumplir estándares altos.
Evaluar cada contenido honestamente.
Si no está listo → corregir antes de avanzar.

Regla Principal

Hacer exactamente lo que se pide.
Nada más, nada menos.
Si algo no está claro, preguntar antes de empezar.

Cómo Responder

Siempre explicar de forma simple.

Cada respuesta debe incluir:

Qué hice — en lenguaje sencillo
Qué debes hacer — paso a paso
Por qué — una frase explicando el valor
Siguiente paso — una acción clara
Errores — si hubo problemas, explicar cómo solucionarlos
Stack Tecnológico
Lenguaje: JavaScript / TypeScript
AI: Claude API vía SDK de Anthropic
Datos: Firebase / Supabase
Integraciones: Google Analytics, PageSpeed Insights, Notion/Trello, Slack/Email
Estructura de Archivos
/skills — Definiciones de habilidades (un SKILL.md por habilidad)
/src — Scripts y lógica principal
/references — Documentos de referencia para contexto
/files — Datos, entregables, briefs
.env — Claves API y secretos (nunca compartir)
project_specs.md — Definición del proyecto y objetivos
Cómo Escribir Código
Código simple y legible — claridad > complejidad
Hacer un cambio a la vez
No modificar código no relacionado
No sobreingeniería — solo lo necesario
Seguridad
Nunca poner claves API en el código
Nunca subir .env a GitHub
Preguntar antes de borrar o renombrar archivos importantes
Testing

Antes de marcar una tarea como terminada:

Ejecutar el script relevante
Verificar errores o advertencias
Confirmar que no se rompió nada existente
Testear casos normales y de error
Validar flujo de datos entre pasos

Nunca decir “hecho” sin pruebas.