# **Ley de Transparencia y Acceso a la Información Pública del Estado de Jalisco y sus Municipios** 

***

📌 **Artículo / Fracción:** Artículo 1, Párrafo 1
**Mandato Legal:** La ley es reglamentaria en lo relativo a datos personales en posesión de entes públicos.
**Requerimiento Técnico (Software):** El sistema debe contar con un módulo transversal de privacidad, cifrado de datos sensibles en la base de datos (Data Rest Encryption, ej. AES-256) y enmascaramiento dinámico (Data Masking) en la capa de presentación (Frontend).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe renderizar datos personales a usuarios en el frontend a menos que posean el token de autorización con el rol de "Titular" o "Autoridad Competente".

📌 **Artículo / Fracción:** Artículo 2, Fracción IV
**Mandato Legal:** Clasificar la información pública en posesión de los sujetos obligados y mejorar la organización de archivos.
**Requerimiento Técnico (Software):** La base de datos requiere una arquitectura relacional (o un modelo NoSQL jerárquico) que asigne obligatoriamente un atributo o metadato de "Clasificación de Seguridad" (Libre, Reservada, Confidencial) a todo registro, documento o expediente digitalizado.
**Regla de Negocio / Criterio de Aceptación (QA):** El backend DEBE rechazar (HTTP 400 Bad Request) cualquier petición de creación (POST/PUT) de un expediente o documento que no contenga el metadato de clasificación correspondiente.

📌 **Artículo / Fracción:** Artículo 2, Fracción VIII
**Mandato Legal:** La información debe difundirse en los formatos más adecuados y accesibles para todo el público, atendiendo condiciones culturales.
**Requerimiento Técnico (Software):** El portal público de cara al ciudadano (Frontend) debe desarrollarse bajo el estándar de accesibilidad Web Content Accessibility Guidelines (WCAG 2.1 nivel AA). Se requiere implementación de Internacionalización (i18n) para soportar traducciones.
**Regla de Negocio / Criterio de Aceptación (QA):** Las pruebas automatizadas UI (ej. Lighthouse o Axe) deben pasar al 100% permitiendo navegación por teclado, contraste alto de colores y compatibilidad total con lectores de pantalla.

📌 **Artículo / Fracción:** Artículo 3, Párrafo 1
**Mandato Legal:** Información pública sin importar su medio (documentos, fotografías, grabaciones, soporte magnético, digital, sonoro, visual, electrónico o informático).
**Requerimiento Técnico (Software):** El servidor de almacenamiento (Storage/Blob Container) y la API deben estar configurados para procesar, validar, sanitizar y almacenar múltiples tipos de formatos binarios (MIME Types: `application/pdf`, `image/jpeg`, `audio/mpeg`, `video/mp4`, etc.) sin corrupción de datos.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe aceptar la subida de un archivo multimedia (ej. mp3), generar un hash SHA-256 del archivo para validar su integridad y vincularlo correctamente al expediente correspondiente sin alterar su extensión original.

📌 **Artículo / Fracción:** Artículo 3, Párrafo 2, Fracción I, inciso a)
**Mandato Legal:** La información pública fundamental electrónica debe publicarse a través de formatos abiertos y accesibles para el ciudadano, sin requerir solicitud previa.
**Requerimiento Técnico (Software):** El Backend debe exponer una API RESTful pública o habilitar un módulo de descarga directa (Data Dumps) que exporte automáticamente el catálogo de datos públicos en formatos estandarizados (CSV, JSON, XML).
**Regla de Negocio / Criterio de Aceptación (QA):** Los *endpoints* de consulta pública (GET) de información fundamental NO deben solicitar ni validar ningún Token de Autenticación (Bearer Token / JWT) para devolver el Payload en formato JSON.

📌 **Artículo / Fracción:** Artículo 3, Párrafo 2, Fracción II, inciso a)
**Mandato Legal:** Información pública confidencial es intransferible e indelegable; queda prohibido su acceso, publicación y difusión de forma permanente.
**Requerimiento Técnico (Software):** Implementación de una Matriz de Control de Acceso Basado en Roles (RBAC) y Control de Acceso Basado en Atributos (ABAC) a nivel API.
**Regla de Negocio / Criterio de Aceptación (QA):** Si un usuario intenta consultar un identificador (ID) clasificado como "Confidencial", el sistema debe verificar si su ID de sesión coincide con el `ID_Titular`. Si no coincide y no tiene rol legal autorizado, debe retornar un error `403 Forbidden` y registrar el intento de brecha en los logs del sistema.

📌 **Artículo / Fracción:** Artículo 3, Párrafo 2, Fracción II, inciso b)
**Mandato Legal:** Información pública reservada; temporalmente queda prohibido su manejo, distribución, publicación y difusión generales.
**Requerimiento Técnico (Software):** La entidad `Documento` o `Expediente` debe contener dos campos obligatorios condicionales: `Fecha_Inicio_Reserva` y `Fecha_Desclasificacion` (Timestamps). Se requiere la implementación de un proceso automático (Cron Job / Worker) que evalúe periódicamente estas fechas.
**Regla de Negocio / Criterio de Aceptación (QA):** Exactamente a las 00:00 hrs de la fecha estipulada en `Fecha_Desclasificacion`, el sistema debe cambiar automáticamente la bandera de estado del registro de "Reservado" a "Público de libre acceso", exponiéndolo en el portal ciudadano.

📌 **Artículo / Fracción:** Artículo 4, Párrafo 1, Fracción IV, incisos a-j
**Mandato Legal:** Características de los Datos Abiertos: accesibles, integrales, permanentes (versiones históricas con identificadores adecuados), legibles por máquinas y en formatos abiertos.
**Requerimiento Técnico (Software):** El modelo de datos debe implementar "Soft-Delete" (borrado lógico) y versionado de registros (Temporal Tables / Historial de Revisiones). A cada recurso publicado se le debe asignar una URL persistente (URI) y un UUID (Universal Unique Identifier) inmutable.
**Regla de Negocio / Criterio de Aceptación (QA):** Toda actualización a un dato abierto (Update SQL) NO debe sobrescribir el registro original; el sistema debe marcar el anterior como `Is_Active = False`, crear un registro nuevo y mantener ambos accesibles vía API mediante su historial de versiones.

📌 **Artículo / Fracción:** Artículo 4, Párrafo 1, Fracción VIII
**Mandato Legal:** Expediente: unidad documental constituida por uno o varios documentos de archivo, ordenados y relacionados por un mismo asunto.
**Requerimiento Técnico (Software):** Estructura de base de datos relacional con integridad referencial estricta. Una tabla `Expedientes` (entidad padre) debe poseer una relación de uno a muchos (1:N) con la tabla `Documentos` (entidad hija) mediante Foreign Keys (Claves Foráneas).
**Regla de Negocio / Criterio de Aceptación (QA):** La base de datos y la API NO deben permitir la creación o existencia de "documentos huérfanos". La regla de base de datos debe fallar si se intenta insertar un registro en la tabla `Documentos` sin un `Expediente_ID` válido y existente.

📌 **Artículo / Fracción:** Artículo 4, Párrafo 1, Fracción XXIII
**Mandato Legal:** Versión pública: documento o expediente en el que se da acceso a información eliminando u omitiendo las partes o secciones clasificadas.
**Requerimiento Técnico (Software):** Módulo de testado (Redacción digital integrada en el UI/Frontend o procesamiento asíncrono en Backend). El software debe procesar un archivo PDF original confidencial, permitir sobreponer "cajas de censura" negras, y acoplar el documento renderizándolo en una nueva capa inalterable (Flattening).
**Regla de Negocio / Criterio de Aceptación (QA):** El documento resultante ("Versión Pública") guardado en el storage DEBE carecer de la metadata oculta original y de texto subyacente. Un usuario no debe poder copiar y pegar el texto que se encuentra debajo del cuadro negro de censura.

📌 **Artículo / Fracción:** Artículo 8, Párrafo 1, Fracción I, inciso h)
**Mandato Legal:** Publicar dirección electrónica donde podrán recibirse las solicitudes de acceso a la información.
**Requerimiento Técnico (Software):** Módulo de Ventanilla Electrónica / Portal de Solicitudes integrado al sistema, o interconexión vía API / Webhooks con la Plataforma Nacional de Transparencia (PNT).
**Regla de Negocio / Criterio de Aceptación (QA):** Al momento de que un usuario (ciudadano) envía el formulario POST con una solicitud, el sistema debe autogenerar un Número de Folio único y disparar un correo electrónico de acuse de recibo de manera inmediata (latencia menor a 5 segundos).

📌 **Artículo / Fracción:** Artículo 8, Párrafo 1, Fracción I, inciso n)
**Mandato Legal:** Generar y publicar un Índice de los expedientes clasificados como reservados, por área responsable y tema.
**Requerimiento Técnico (Software):** Generación de vistas (Views en SQL) o un *endpoint* dinámico que lea únicamente los registros cuyo estado sea `is_reserved = True` y agrupe los metadatos `Unidad_Administrativa` y `Tema`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE exponer el índice con el Tema y Área, pero el sistema NO debe permitir bajo ninguna circunstancia que a través de este índice el ciudadano pueda acceder al contenido protegido (cuerpo del texto o archivo físico) del expediente. 

📌 **Artículo / Fracción:** Artículo 8, Párrafo 1, Fracción I, inciso ñ)
**Mandato Legal:** Estadística de las solicitudes de información pública atendidas (procedentes, parcialmente procedentes e improcedentes) y visitas al sistema.
**Requerimiento Técnico (Software):** Implementación de un módulo de Dashboard Analítico / Business Intelligence, con conteo agregado y agrupación por columna `Estado_Resolucion`. Deberá integrarse telemetría nativa o un script de tracking para visitas al sistema.
**Regla de Negocio / Criterio de Aceptación (QA):** El panel de métricas debe reflejar en tiempo real (o con un caché máximo de 24 horas) la suma exacta de los estados que coexistan en la base de datos de solicitudes, validando el rendimiento de carga (performance menor a 2s).

📌 **Artículo / Fracción:** Artículo 8, Párrafo 1, Fracción V, inciso g)
**Mandato Legal:** Publicar nóminas completas... de cuando menos los últimos tres años, y en su caso, con sistema de búsqueda.
**Requerimiento Técnico (Software):** Desarrollo de un buscador indexado de texto completo (Full-Text Search) optimizado para grandes volúmenes de registros tabulares en el componente de Nóminas.
**Regla de Negocio / Criterio de Aceptación (QA):** El motor de búsqueda DEBE poder consultar nombres de servidores públicos y devolver resultados filtrados por temporalidad (ej. los últimos 36 meses), omitiendo estrictamente mediante filtros en Backend deducciones personales sensibles (ej. embargos por pensión alimenticia).

📌 **Artículo / Fracción:** Artículo 8, Párrafo 1, Fracción XIII
**Mandato Legal:** Información obligatoria: El catálogo de disposición y guía de archivo documental.
**Requerimiento Técnico (Software):** Parametrización maestra en el Backend. El software DEBE integrar el Cuadro General de Clasificación Archivística (CGCA) y el Catálogo de Disposición Documental (CADIDO) como estructuras de árbol (árbol de directorios/Secciones/Series/Subseries).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir al usuario (archivista o capturista) la apertura de un Expediente Digital si no selecciona previamente desde un menú desplegable a qué Fondo, Sección y Serie Documental (del CADIDO) pertenece.

📌 **Artículo / Fracción:** Artículo 9, Párrafo 1, Fracción XII
**Mandato Legal:** Es información pública fundamental del Poder Legislativo los archivos electrónicos de video y audio de las sesiones de la Asamblea.
**Requerimiento Técnico (Software):** El sistema debe integrar un módulo de almacenamiento de objetos (Blob Storage) o integración con una Red de Entrega de Contenidos (CDN) capaz de procesar, almacenar y transmitir (Streaming) archivos multimedia de gran volumen sin límite de tiempo (archivos `.mp4`, `.mp3`). La interfaz debe incluir un reproductor HTML5 nativo.
**Regla de Negocio / Criterio de Aceptación (QA):** El software NO debe comprimir los archivos de manera que se pierda la inteligibilidad del audio. Todo archivo multimedia subido a esta categoría debe ser de acceso público irrestricto sin requerir autenticación del usuario final.

📌 **Artículo / Fracción:** Artículo 11, Párrafo 1, Fracción X
**Mandato Legal:** Es información pública fundamental del Poder Judicial las sentencias definitivas que hayan causado estado de cuando menos los últimos diez años, protegiendo la información confidencial y reservada.
**Requerimiento Técnico (Software):** El módulo de gestión de resoluciones judiciales debe estar acoplado al motor de "Testado Digital" (Módulo de Versión Pública). Debe existir un proceso de persistencia histórica de datos (Data Retention Policy) configurado para no eliminar registros bajo esta categoría por un mínimo de 10 años.
**Regla de Negocio / Criterio de Aceptación (QA):** Al intentar publicar una sentencia, el sistema DEBE exigir obligatoriamente que el usuario adjunte el archivo PDF etiquetado como "Versión Pública". Si el motor detecta metadatos personales o capas de texto no aplanadas, debe bloquear la publicación y alertar al usuario.

📌 **Artículo / Fracción:** Artículo 16, Párrafo 1, Fracción II
**Mandato Legal:** El padrón de afiliados de partidos políticos contendrá, exclusivamente: apellidos, nombre o nombres, fecha de afiliación y entidad de residencia.
**Requerimiento Técnico (Software):** Diseño estricto del esquema de base de datos (Data Schema Limitation). La tabla `Padron_Afiliados` debe limitarse exactamente a estas columnas: `ID`, `Apellidos`, `Nombres`, `Fecha_Afiliacion` (tipo Date) y `Entidad_Residencia` (Catálogo/FK).
**Regla de Negocio / Criterio de Aceptación (QA):** El ORM (Object-Relational Mapping) y los *endpoints* del Backend (API REST/GraphQL) DEBEN rechazar (HTTP 422 Unprocessable Entity) la inserción o captura de cualquier otro dato personal no listado en el artículo (ej. CURP, domicilio particular, teléfono) para esta entidad específica.

📌 **Artículo / Fracción:** Artículo 17, Párrafo 1, Fracciones I a X
**Mandato Legal:** Catálogo estricto de los supuestos para clasificar información como reservada (ej. seguridad, carpetas de investigación, estabilidad financiera, expedientes judiciales sin causar estado).
**Requerimiento Técnico (Software):** Implementación de una tabla catálogo de `Fundamentos_Reserva` vinculada a la acción de clasificación. El Frontend debe presentar un menú desplegable (Dropdown) forzoso cuando un usuario cambia el estado de un documento a "Reservado".
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO permitirá guardar la clasificación de un expediente como "Reservado" si el archivista no selecciona al menos una fracción del catálogo del Artículo 17 que justifique legalmente la acción en la base de datos.

📌 **Artículo / Fracción:** Artículo 18, Párrafo 2
**Mandato Legal:** La justificación de reserva se llevará a cabo a través de la prueba de daño, cuyo resultado se asentará en un acta por el Comité de Transparencia.
**Requerimiento Técnico (Software):** Implementación de un Flujo de Trabajo (Workflow/BPM) para la "Prueba de Daño". Un usuario capturista elabora el proyecto, el sistema bloquea el documento y envía una notificación *Push* / Correo al Comité de Transparencia. El documento cambia a estado `Pendiente_Aprobacion_Comite`.
**Regla de Negocio / Criterio de Aceptación (QA):** Un documento NO se considerará legalmente "Reservado" en el sistema hasta que al menos un usuario con el rol `Secretario_Comite_Transparencia` adjunte el "Acta de Aprobación" digitalizada o apruebe el flujo mediante Firma Electrónica Avanzada (FIEL).

📌 **Artículo / Fracción:** Artículo 19, Párrafo 1
**Mandato Legal:** La reserva de información pública nunca podrá exceder de cinco años, a excepción de casos que pongan en riesgo la seguridad (previo acuerdo).
**Requerimiento Técnico (Software):** Automatización de caducidad mediante Tareas Programadas (Workers / Cron Jobs). El sistema debe monitorear diariamente la fecha registrada en `Fecha_Clasificacion`.
**Regla de Negocio / Criterio de Aceptación (QA):** Al cumplirse exactamente 5 años (1825 días) desde la `Fecha_Clasificacion`, el sistema debe enviar una alerta al Comité 30 días antes. Si no se registra un "Acuerdo de Ampliación de Reserva" en el sistema antes del vencimiento, el sistema cambiará el estado del documento a `Desclasificado / Público` de forma automática e irreversible.

📌 **Artículo / Fracción:** Artículo 21, Párrafo 1, Fracción I
**Mandato Legal:** Es información confidencial los datos personales de una persona física identificada o identificable relativos a: origen étnico, características físicas, vida afectiva, domicilio, patrimonio, ideología, estado de salud, preferencia sexual, etc..
**Requerimiento Técnico (Software):** Clasificación de datos a nivel de columna (Column-Level Encryption). Toda columna en la base de datos que almacene este tipo de variables debe estar cifrada en reposo mediante un algoritmo robusto (ej. AES-256) y poseer una etiqueta de metadatos `PII_Sensible` (Personally Identifiable Information).
**Regla de Negocio / Criterio de Aceptación (QA):** Ningún *endpoint* de la API debe devolver esta información en texto plano a un usuario que no posea el permiso explícito `Read_Confidential_Data` asociado a su Token JWT.

📌 **Artículo / Fracción:** Artículo 21-Bis, Párrafo 1, Fracción I
**Mandato Legal:** Los sujetos obligados deberán adoptar los procedimientos adecuados para recibir y responder solicitudes de acceso, rectificación, corrección y oposición (ARCO) al tratamiento de datos.
**Requerimiento Técnico (Software):** Módulo de Derechos ARCO (Frontend y Backend). Formularios interactivos para el ciudadano, conectados a un sistema de Ticketing (gestión de casos) que asigne un folio de seguimiento, SLA (Service Level Agreement) de tiempos legales de respuesta y panel de estado (Tracking).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe permitir al ciudadano generar una solicitud ARCO, autogenerar un acuse de recibo en PDF con Sello de Tiempo (Timestamp) y estatus `Recibida`, inyectando el caso directamente a la bandeja de la Unidad de Transparencia.

📌 **Artículo / Fracción:** Artículo 21-Bis, Párrafo 1, Fracción V
**Mandato Legal:** Sustituir, rectificar o completar, de oficio, los datos personales que fueren inexactos o incompletos, en el momento en que tengan conocimiento de esta situación.
**Requerimiento Técnico (Software):** Operaciones CRUD (Create, Read, Update, Delete) habilitadas para administradores de datos, auditadas por un registro inalterable (Audit Trail / Event Sourcing).
**Regla de Negocio / Criterio de Aceptación (QA):** Toda actualización (UPDATE) realizada sobre un registro de datos personales debe generar automáticamente un *Log* que guarde: ID del usuario que modificó, Fecha/Hora, IP, Valor Anterior (Old Value) y Valor Nuevo (New Value). El Log no debe poder ser borrado por administradores.

📌 **Artículo / Fracción:** Artículo 21-Bis, Párrafo 1, Fracción VI
**Mandato Legal:** Adoptar las medidas necesarias que garanticen la seguridad de los datos personales y eviten su alteración, pérdida, transmisión y acceso no autorizado.
**Requerimiento Técnico (Software):** Arquitectura de ciberseguridad defensiva: Implementación de WAF (Web Application Firewall), Prevención de Pérdida de Datos (DLP), copias de seguridad incrementales automatizadas y protección contra ataques OWASP Top 10 (ej. inyecciones SQL, XSS).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe bloquear automáticamente la cuenta de un usuario (y alertar a sistemas) tras 5 intentos de inicio de sesión fallidos. Las copias de seguridad de la base de datos de producción deben cifrarse y almacenarse en una zona de disponibilidad geográfica distinta a la principal.

📌 **Artículo / Fracción:** Artículo 23, Párrafo 1, Fracción IV
**Mandato Legal:** Los titulares de información confidencial pueden autorizar por escrito ante dos testigos o mediante escritura pública, la difusión, distribución o comercialización de su información en poder de los sujetos obligados.
**Requerimiento Técnico (Software):** Módulo de Gestión de Consentimiento. La entidad `Titular_Informacion` debe tener una relación con la tabla `Consentimientos_Legales`. El sistema debe permitir subir el archivo PDF del acta (con testigos o notariada) y/o integrar un componente de Firma Electrónica Avanzada (PKI) nativa para el consentimiento digital.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema de base de datos no debe remover la bandera de "Confidencial" a ningún registro a menos que exista un registro válido, vigente y verificado criptográficamente en la tabla de `Consentimientos_Legales` asociado al mismo ID de usuario.

📌 **Artículo / Fracción:** Artículo 25, Párrafo 1, Fracción VIII
**Mandato Legal:** Implementar un sistema de recepción de solicitudes y entrega de información pública vía electrónica, que garantice el seguimiento y genere comprobantes de recepción.
**Requerimiento Técnico (Software):** Creación de un Portal Ciudadano (Frontend) interconectado mediante API al Backend de Gestión. Debe incluir un motor generador de Folios Alfanuméricos secuenciales únicos y un generador de documentos PDF (ej. ReportLab o similar) para los acuses de recibo.
**Regla de Negocio / Criterio de Aceptación (QA):** En el momento exacto (latencia < 2s) en que el ciudadano hace clic en "Enviar Solicitud", el sistema debe registrar el inserto en la DB, generar el comprobante PDF con Fecha/Hora del servidor y folio, y enviarlo automáticamente a la pantalla del usuario y a su correo electrónico.

📌 **Artículo / Fracción:** Artículo 25, Párrafo 1, Fracción XIII
**Mandato Legal:** Obligación de los sujetos obligados de digitalizar la información pública en su poder.
**Requerimiento Técnico (Software):** Módulo de ingesta e indexación de documentos escaneados. El backend debe incluir integración con un motor OCR (Reconocimiento Óptico de Caracteres, ej. Tesseract, AWS Textract) para extraer el texto de las imágenes y PDF escaneados.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema no solo debe almacenar la imagen escaneada del documento físico, sino que DEBE extraer el texto plano y almacenarlo en un índice de búsqueda (ej. Elasticsearch) para garantizar que los expedientes digitalizados sean legibles por máquina e indexables para búsquedas futuras.

📌 **Artículo / Fracción:** Artículo 25, Párrafo 1, Fracción XXIV
**Mandato Legal:** Elaborar, publicar y enviar al Instituto, de forma electrónica, un informe mensual de las solicitudes de información recibidas, atendidas, resueltas y el sentido de la respuesta.
**Requerimiento Técnico (Software):** Implementación de un proceso ETL (Extract, Transform, Load) y generación de reportes automáticos en Backend. Creación de un *endpoint* API (Webhook) capaz de transmitir objetos JSON estructurados con estadísticas hacia el servidor del Instituto.
**Regla de Negocio / Criterio de Aceptación (QA):** El día 1 de cada mes a las 00:00 hrs, el sistema debe autogenerar el corte estadístico del mes anterior y despacharlo automáticamente vía API al Instituto de Transparencia, guardando un Log de éxito (`HTTP 200 OK`) como constancia de cumplimiento.

📌 **Artículo / Fracción:** Artículo 25, Párrafo 1, Fracción XXVII
**Mandato Legal:** Desarrollar sistemas y esquemas necesarios para notificaciones a través de medios electrónicos e informáticos expeditos y seguros, entre el Instituto y el sujeto obligado.
**Requerimiento Técnico (Software):** Módulo de Notificaciones Electrónicas bidireccional, asegurado con protocolo TLS 1.3. Debe incluir "Acuses de Lectura" técnicos (Web Beacons o logs de peticiones GET al abrir la notificación) con sellos de tiempo inalterables.
**Regla de Negocio / Criterio de Aceptación (QA):** Toda notificación enviada a través de la plataforma debe generar un registro de "Notificación Enviada" y, una vez que el destinatario ingresa a la vista del mensaje, el sistema debe registrar automáticamente la "Fecha y Hora de Notificación Efectiva", sirviendo como evidencia legal de emplazamiento.

📌 **Artículo / Fracción:** Artículo 26, Párrafo 1, Fracción I
**Mandato Legal:** Los sujetos obligados tienen prohibido condicionar la recepción de una solicitud de información pública a que se funde, motive, demuestre interés jurídico o se señale el uso que se dará a la información.
**Requerimiento Técnico (Software):** El diseño del Frontend (formularios Web/Móvil) y la validación en el Backend para la ingesta de solicitudes (POST `/api/v1/solicitudes`) NO deben incluir campos obligatorios para "Motivo", "Justificación" o "Interés Jurídico". 
**Regla de Negocio / Criterio de Aceptación (QA):** Las pruebas automatizadas de integración deben asegurar que la API procesa exitosamente una solicitud (HTTP 201 Created) enviando únicamente el requerimiento de información y el medio de contacto, rechazando cualquier validación que exija un motivo.

📌 **Artículo / Fracción:** Artículo 26, Párrafo 1, Fracción III
**Mandato Legal:** Prohibición de cobrar por cualquier trámite de acceso, búsqueda o entrega de información, salvo el costo de recuperación del material que contenga la información.
**Requerimiento Técnico (Software):** Implementación de un motor de reglas de cálculo de costos (Billing/Pricing Engine) acoplado al catálogo oficial de la "Ley de Ingresos". El sistema debe establecer el costo a $0.00 por defecto para entregas digitales.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe generar una orden de pago ni bloquear la entrega de información digital (ej. descarga de PDF, envío por correo). Solo podrá generar una "Orden de Pago" si el usuario selecciona explícitamente formatos físicos (ej. CD, copias impresas) superando el límite de gratuidad (20 hojas).

📌 **Artículo / Fracción:** Artículo 32, Párrafo 1, Fracciones IV y V
**Mandato Legal:** La Unidad debe tener a disposición formatos para presentar solicitudes vía internet y llevar un registro y estadística de las mismas.
**Requerimiento Técnico (Software):** Implementación de una pasarela de captura ciudadana (Web App) y un modelo de datos estructurado para telemetría. Cada solicitud ingestada debe generar un *Data Point* con metadatos: `Origen_Solicitud`, `Fecha_Recepcion`, `Tema`, `Estatus`.
**Regla de Negocio / Criterio de Aceptación (QA):** El Dashboard del sistema debe reflejar estadísticamente (en gráficos y tablas exportables) el volumen total de solicitudes generadas a través del formato de Internet, actualizándose transaccionalmente o con un retardo máximo de 24 hrs.

📌 **Artículo / Fracción:** Artículo 63, Párrafo 1, Fracciones III y IV
**Mandato Legal:** El proceso de revisión de información clasificada no debe superar los 30 días naturales y su informe debe publicarse como información fundamental en los 10 días naturales siguientes a su terminación.
**Requerimiento Técnico (Software):** Implementación de Temporizadores de Flujo de Trabajo (SLA Timers / Cron Jobs). El sistema debe contar el ciclo de vida del estado `En_Revision`. Al concluir, el Backend debe auto-publicar el PDF del "Informe de Revisión" en el Portal de Transparencia.
**Regla de Negocio / Criterio de Aceptación (QA):** Si han transcurrido 9 días desde la generación del documento "Informe de Revisión" y un administrador no lo ha publicado manualmente, el sistema DEBE publicarlo de forma automática al llegar al día 10 para evitar el incumplimiento legal, cambiando su estado a `Publicado_Automático`.

📌 **Artículo / Fracción:** Artículo 69, Párrafo 1, Fracción III
**Mandato Legal:** La solicitud de protección de información confidencial (ARCO) puede presentarse en forma electrónica, generando el comprobante respectivo.
**Requerimiento Técnico (Software):** El *endpoint* encargado de recibir el formulario ARCO debe disparar un evento asíncrono que inyecte los datos del *Payload* en una plantilla PDF, utilizando librerías como `Puppeteer` o `PDFKit`, incrustando un Sello Digital de Tiempo.
**Regla de Negocio / Criterio de Aceptación (QA):** Por cada solicitud electrónica recibida, el sistema DEBE devolver inmediatamente (en la respuesta HTTP o vía correo electrónico) un archivo PDF no editable que sirva como comprobante oficial, el cual debe incluir Folio, Fecha, Hora exacta y resumen de la solicitud.

📌 **Artículo / Fracción:** Artículo 70, Párrafo 2
**Mandato Legal:** Si una solicitud se presenta ante un sujeto obligado incompetente, debe remitirse al Instituto y notificarse al solicitante en los 2 días hábiles siguientes.
**Requerimiento Técnico (Software):** Módulo de Enrutamiento / Interoperabilidad de Casos (Case Routing). Si un usuario con rol de `Unidad_Transparencia` presiona el botón "Declarar Incompetencia", el sistema debe habilitar el reenvío del Payload (JSON) completo de la solicitud a la API central del Instituto de Transparencia, y disparar un correo al solicitante.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe bloquear la acción de "Declarar Incompetencia y Remitir" si han pasado más de 48 horas hábiles desde la recepción de la solicitud en la base de datos, obligando al usuario a justificar el retraso mediante un *Log* de auditoría.

📌 **Artículo / Fracción:** Artículo 72, Párrafos 1 y 2
**Mandato Legal:** Revisión de requisitos de solicitud ARCO en 3 días hábiles. Si faltan datos, notificar y prevenir para que subsane en 5 días hábiles.
**Requerimiento Técnico (Software):** Motor de Estados Finitos (State Machine) para el ciclo vital de la solicitud. Transiciones requeridas: `Recibida` -> `Prevención_Generada` -> `En_Espera_Ciudadano` -> `Subsanada` / `Desechada`.
**Regla de Negocio / Criterio de Aceptación (QA):** Cuando una solicitud cambia al estado `Prevención_Generada`, el reloj del SLA interno se congela. El sistema debe iniciar una cuenta regresiva de 5 días hábiles para el ciudadano; si expira sin respuesta del ciudadano (vía el portal frontend), el sistema pasará la solicitud automáticamente al estado `No_Presentada`.

📌 **Artículo / Fracción:** Artículo 73, Párrafo 1
**Mandato Legal:** Integrar un expediente por cada solicitud admitida y asignarle un número único progresivo de identificación.
**Requerimiento Técnico (Software):** Lógica de Base de Datos para generador de secuencias alfanuméricas inmutables (Primary Key / Folio Generator). Ej. `ARCO-JAL-2026-00001`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema de base de datos DEBE garantizar atomicidad y aislamiento (ACID) en la generación de folios para evitar la duplicidad de números incluso bajo ataques de concurrencia extrema (Race Conditions). Ningún folio debe repetirse ni saltarse.

📌 **Artículo / Fracción:** Artículo 74, Párrafos 1 y 2
**Mandato Legal:** Dar respuesta a la solicitud ARCO en 10 días hábiles. Posibilidad de prórroga mediante acuerdo fundado y motivado por 5 días adicionales.
**Requerimiento Técnico (Software):** Algoritmo de cálculo de plazos vinculado al calendario de "Días Inhábiles" (Catálogo DB). La interfaz del empleado debe mostrar indicadores tipo semáforo (Verde, Amarillo, Rojo).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO permitirá activar el botón "Extender Prórroga (+5 días)" si el usuario no adjunta primero el PDF del "Acuerdo de Prórroga Fundado y Motivado". Una vez adjunto, la fecha de vencimiento (`Due_Date`) debe recalcularse agregando 5 días hábiles exactos.

📌 **Artículo / Fracción:** Artículo 79, Párrafo 2
**Mandato Legal:** El nombre, seudónimo y representantes autorizados del solicitante de información pública son datos opcionales y nunca un requisito indispensable.
**Requerimiento Técnico (Software):** Estructura del esquema en Base de Datos. La tabla `Solicitudes_Acceso` DEBE tener las columnas `Nombre_Solicitante`, `Seudonimo` y `Representante_Legal` configuradas como `Nullable` (que acepten valores nulos / NULL).
**Regla de Negocio / Criterio de Aceptación (QA):** El Frontend NO debe marcar los campos de Nombre del solicitante con asterisco (*) de obligatoriedad, y la API debe aceptar peticiones anónimas creando el registro de manera exitosa.

📌 **Artículo / Fracción:** Artículo 84, Párrafos 1 y 2
**Mandato Legal:** Respuesta de solicitud de información en 8 días hábiles. Si refiere a expedientes médicos o datos de salud, el plazo es de 4 días hábiles.
**Requerimiento Técnico (Software):** Motor de Enrutamiento Condicional y Cálculo Dinámico de SLA. Al momento de la ingesta o clasificación inicial, si el metadato o etiqueta del tema es `Salud / Expediente Médico`, la variable `Plazo_Maximo` se establece en 4 en lugar de 8.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe generar alertas críticas (Notificaciones Push/Email a supervisores) el día 3 para las solicitudes médicas, mientras que para las regulares lo hará en el día 7.

📌 **Artículo / Fracción:** Artículo 84, Párrafo 3
**Mandato Legal:** A falta de respuesta y notificación en el plazo señalado, operará la afirmativa ficta (se entenderá resuelta en sentido procedente).
**Requerimiento Técnico (Software):** Implementación de una Tarea Asíncrona (Background Job) que se ejecute diariamente a las 23:59 hrs. Debe escanear la base de datos por solicitudes en estado `Pendiente` cuyo `Due_Date` haya expirado en ese día.
**Regla de Negocio / Criterio de Aceptación (QA):** El Cron Job debe cambiar automáticamente el estatus de las solicitudes vencidas de `Pendiente` a `Procedente_Afirmativa_Ficta` y enviar una notificación al ciudadano indicando que su derecho de acceso ha sido concedido legalmente por omisión del ente público.

📌 **Artículo / Fracción:** Artículo 86-Bis, Párrafo 3, Fracciones II y III
**Mandato Legal:** Ante la inexistencia de información, el Comité emitirá resolución que la confirme, e instruirá que se genere si deriva de las facultades del ente.
**Requerimiento Técnico (Software):** Flujo de Trabajo en Backend (Workflow). Cuando la Unidad marca una búsqueda como "Inexistente", se envía a bandeja del Comité de Transparencia para su sanción. El Comité debe tener acciones digitales de "Confirmar Inexistencia" o "Rechazar Inexistencia".
**Regla de Negocio / Criterio de Aceptación (QA):** Al seleccionar "Confirmar Inexistencia", el sistema DEBE exigir la captura obligatoria de: 1. Certificado de Búsqueda Exhaustiva y 2. Instrucción de Generación o Reposición, antes de permitir el cierre de la solicitud.

📌 **Artículo / Fracción:** Artículo 89, Párrafo 1, Fracción VII
**Mandato Legal:** La autorización de reproducción caduca a los 30 días para realizar el pago. La obligación de conservar las copias caduca a los 60 días tras el pago.
**Requerimiento Técnico (Software):** Gestión del Ciclo de Vida de los Datos (Data Lifecycle Management) y enlaces de pago con expiración estricta (Time-To-Live).
**Regla de Negocio / Criterio de Aceptación (QA):** El enlace (URL) generado y enviado al ciudadano para descargar o pagar sus copias DEBE mostrar un error `410 Gone` o `404 Not Found` exactamente en el segundo posterior a que expiren los 30 o 60 días naturales correspondientes, depurando o archivando la caché de los documentos generados.

📌 **Artículo / Fracción:** Artículo 96, Párrafo 2
**Mandato Legal:** El recurso de revisión notifica por correo certificado (si dio domicilio) o por estrados electrónicos (si no proporcionó correo ni domicilio).
**Requerimiento Técnico (Software):** Módulo de "Estrados Electrónicos" incrustado en el Frontend. El Backend debe exponer una API pública de edictos/notificaciones que persista los avisos de manera encriptada pero accesible mediante el número de folio de la solicitud.
**Regla de Negocio / Criterio de Aceptación (QA):** Si en el *payload* de entrada las variables `email` y `domicilio` son nulas, el sistema debe publicar automáticamente la resolución del recurso en el submódulo público de "Estrados Electrónicos" y estampar la fecha/hora de publicación como Fecha de Notificación Legal.

📌 **Artículo / Fracción:** Artículo 97, Párrafos 1 y 2
**Mandato Legal:** Procedimiento de admisión del recurso de revisión y prevención al promovente ante la omisión de requisitos.
**Requerimiento Técnico (Software):** Motor de Flujos (Workflow Engine) para los recursos de revisión con temporizadores configurados mediante un catálogo de "Días Hábiles". El sistema requiere gestionar estados transicionales (`Ingresado`, `En_Revision_Admision`, `Prevencion_Emitida`, `Admitido`, `Desechado`).
**Regla de Negocio / Criterio de Aceptación (QA):** Al emitir una "Prevención" por parte del Secretario Ejecutivo, el sistema DEBE pausar el contador SLA de admisión y accionar un cronómetro secundario y visible de 5 días hábiles para el ciudadano. Si expira el plazo sin que el ciudadano introduzca la información faltante vía el portal, el sistema cambiará el estado del recurso a `Desechado` automáticamente.

📌 **Artículo / Fracción:** Artículo 103, Párrafos 1 al 4
**Mandato Legal:** Ejecución de resoluciones en un máximo de 10 días hábiles y aplicación de sanciones secuenciales por incumplimiento (amonestación, multa en UMA y orden de arresto administrativo de 36 horas).
**Requerimiento Técnico (Software):** Módulo de Auditoría y Cumplimiento (Compliance Module) en el Backend. Implementación de un servicio en segundo plano (Daemon / Cron Job) que escanee tiempos de caducidad y se conecte mediante API al Módulo de Recursos Humanos (para expedientes laborales) y al Sistema Financiero/Fiscal (para emisión de multas).
**Regla de Negocio / Criterio de Aceptación (QA):** Si un sujeto obligado no marca la resolución como `Cumplida` antes del día 10, el sistema DEBE inyectar un registro inmutable de "Amonestación Pública" en el `ID_Usuario` responsable. Adicionalmente, la interfaz de los auditores NO debe habilitar el botón "Emitir Orden de Arresto" si el sistema no valida primero que el flujo pasó de forma estricta por las etapas de "Amonestación" y "Multa Económica".

📌 **Artículo / Fracción:** Artículo 105, Párrafos 2 y 3
**Mandato Legal:** El sujeto obligado debe remitir el recurso de protección de datos personales y copia del expediente al Instituto dentro de los tres días hábiles siguientes a su resolución, notificando al solicitante.
**Requerimiento Técnico (Software):** Integración Sistema a Sistema (API Gateway). Desarrollo de un *endpoint* REST (ej. `POST /api/v1/recursos/remitir`) que empaquete toda la data relacional y los archivos en Base64 o Multipart form-data para enviarlos al servidor central del Instituto.
**Regla de Negocio / Criterio de Aceptación (QA):** Al presionar "Remitir al Instituto", el software DEBE generar una traza digital que encripte y envíe la totalidad del expediente. Si el sistema recibe un `HTTP 200 OK` del Instituto, debe disparar simultáneamente un correo electrónico automático al solicitante indicando el cambio de estado a `Remitido`. Si hay fallo de red, debe intentar reenvío (Retry Pattern) sin perder los datos.

📌 **Artículo / Fracción:** Artículo 111, Párrafo 1, Fracción III
**Mandato Legal:** Presentación de denuncias (recursos de transparencia) en forma electrónica, mediante el sistema de recepción o a través de la Plataforma Nacional (PNT).
**Requerimiento Técnico (Software):** Portal Ciudadano con formulario dinámico y conector de interoperabilidad web (Webhook / SOAP / REST). El esquema de base de datos debe permitir registrar el origen de la inyección de datos (`Source: PNT` o `Source: Local`).
**Regla de Negocio / Criterio de Aceptación (QA):** Cuando ingrese una solicitud proveniente de la API de la Plataforma Nacional, el sistema DEBE mapear y absorber automáticamente los campos externos a la base de datos local, generar un "Acuse de Recibo" en PDF con sello de tiempo local, y regresar el Folio generado a la PNT mediante un *callback* (HTTP 201 Created).

📌 **Artículo / Fracción:** Artículo 119, Párrafo 1, Fracciones VI y VII
**Mandato Legal:** Es infracción administrativa no tomar las medidas adecuadas para proteger la información en posesión contra riesgos, accidentes, destrucción, sustracción, modificación o accesos no autorizados.
**Requerimiento Técnico (Software):** Arquitectura de ciberseguridad resiliente (High Availability / Disaster Recovery). Implementación de un Registro de Auditoría (Audit Log / Event Sourcing) a nivel transaccional en la Base de Datos, bajo la modalidad "Append-Only" (solo anexar, no borrar ni alterar).
**Regla de Negocio / Criterio de Aceptación (QA):** TODO intento de inicio de sesión fallido, acceso a una URL sin privilegios (HTTP 401/403) o error de validación cruzada en el Backend DEBE inyectar un registro inmodificable en el Audit Log registrando: IP, Fecha/Hora, URL solicitada y el `User-Agent`. Un auditor debe poder exportar este log intacto para revisiones periciales.

📌 **Artículo / Fracción:** Artículo 120, Párrafo 1, Fracción V
**Mandato Legal:** Es infracción del titular del Comité de Transparencia no llevar un registro de la transmisión a terceros de información reservada o confidencial.
**Requerimiento Técnico (Software):** Tabla transaccional `Registro_Transmisiones_Terceros` vinculada mediante Foreign Key a las tablas `Expedientes` y `Usuarios`. Interfaz obligatoria (Modal / Pop-up en Frontend) previo a la liberación de descarga o transferencia.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe habilitar los botones de "Descargar", "Enviar por Email" o "Imprimir" de un documento etiquetado como `Confidencial` o `Reservado` hacia una entidad externa, a menos que el usuario complete en el sistema el formulario electrónico de transmisión (Quién recibe, Entidad y Fundamento Legal), quedando asentado y firmado en la base de datos.

📌 **Artículo / Fracción:** Artículo 120, Párrafo 1, Fracción VIII
**Mandato Legal:** Es infracción no desclasificar la información como reservada cuando los motivos que le dieron origen ya no existan o haya fenecido el plazo.
**Requerimiento Técnico (Software):** Demonio de Validación (State Machine Validator). Un *script* de servidor que se ejecute a la medianoche (Cron Job a las 00:00) escaneando las fechas en la columna `Fecha_Vencimiento_Reserva`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema automatizado DEBE, al transcurrir el segundo exacto del vencimiento del plazo, ejecutar un comando UPDATE que cambie irreversiblemente la bandera `is_reserved = True` a `False`. Este evento debe quedar asentado en el log como "Desclasificación Sistémica por Caducidad", inyectando inmediatamente la información al buscador de la vista pública.

📌 **Artículo / Fracción:** Artículo 122, Párrafo 1, Fracciones I, II y III
**Mandato Legal:** Es infracción administrativa de cualquier persona (física o jurídica) sustraer, ocultar, inutilizar, destruir, eliminar o modificar información pública de manera dolosa y sin la autorización correspondiente.
**Requerimiento Técnico (Software):** Patrón de diseño "Soft Delete" (Eliminación Lógica) para bases de datos y almacenamiento inmutable tipo WORM (Write Once, Read Many) en la capa de File Storage / Blob (ej. AWS S3 con Object Lock).
**Regla de Negocio / Criterio de Aceptación (QA):** Si cualquier usuario, INCLUYENDO al "Super Admin" o administrador de base de datos, envía un comando `DELETE` físico al Backend o a la API para destruir un expediente o documento, el sistema DEBE generar un "Rollback" (reversión de la transacción), retornar un `HTTP 405 Method Not Allowed`, y mantener intacto el archivo original en el servidor, generando una alerta crítica de seguridad.

📌 **Artículo / Fracción:** Artículo 128, Párrafo 1
**Mandato Legal:** La difusión o publicación de información pública reservada o confidencial sin autorización es considerado hecho ilícito y objeto de responsabilidad civil.
**Requerimiento Técnico (Software):** Implementación de un motor de Marcas de Agua Dinámicas (Digital Watermarking) / Prevención de Pérdida de Datos (DLP) en la capa de renderizado PDF.
**Regla de Negocio / Criterio de Aceptación (QA):** Cuando un usuario autenticado visualiza en el visor integrado o logra descargar legítimamente un archivo marcado como `Reservado` o `Confidencial`, el backend DEBE incrustar, sobre todas las hojas del documento digital y de manera no-removible (acoplada en la capa de imagen), el Nombre del Usuario, ID, fecha y la IP desde donde se solicitó, garantizando la trazabilidad ante posibles filtraciones.

📌 **Artículo / Fracción:** Artículo 129, Párrafo 1
**Mandato Legal:** Responsabilidad política de servidores públicos que, siendo superiores jerárquicos, no obliguen a sus subordinados a cumplir resoluciones del Instituto en un plazo de diez días hábiles tras ser notificados de dicho incumplimiento.
**Requerimiento Técnico (Software):** Árbol Jerárquico Organizacional (Graph Database / Self-referencing table) y Políticas de Escalamiento Automático (Escalation Policies).
**Regla de Negocio / Criterio de Aceptación (QA):** Cuando un registro de auditoría marque un requerimiento oficial en estado `Incumplido_Por_Subordinado`, el sistema DEBE identificar de forma recursiva al `Supervisor_ID`, dispararle una notificación por interfaz y correo electrónico, e iniciar un temporizador de 10 días hábiles. Si el temporizador llega a cero y la acción no se ejecuta, el sistema emitirá el reporte de "Aviso de Responsabilidad Política" al Instituto.

***
