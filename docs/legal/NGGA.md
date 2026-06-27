# normas generales para la gestión de archivos y el fomento del gobierno abierto


📌 **Artículo 2, Fracción I (Accesibilidad y Ajustes Razonables)**
*   **Mandato Legal**: La información debe presentarse de tal manera que todas las personas puedan consultarla y utilizarla independientemente de sus capacidades técnicas, cognitivas o físicas, considerando ajustes razonables.
*   **Requerimiento Técnico (Software)**: El frontend (interfaz de usuario) del sistema debe ser desarrollado cumpliendo con las pautas de accesibilidad web (WCAG 2.1 nivel AA). Debe implementar soporte para lectores de pantalla (ARiA tags), atajos de teclado, opciones de alto contraste visual y tipografía escalable dinámicamente.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema NO debe ser liberado a producción si las herramientas de auditoría automatizada (ej. Lighthouse o Axe) reportan un puntaje de accesibilidad menor al 95%. Las interfaces de consulta de documentos deben contar con un modo de lectura de alto contraste activable por el usuario.

📌 **Artículo 2, Fracción I (Acta de baja documental y Acta de transferencia secundaria)**
*   **Mandato Legal**: Documentos oficiales que certifican la prescripción de valores o la posesión de valores secundarios, permitiendo la destrucción o transferencia a un archivo histórico.
*   **Requerimiento Técnico (Software)**: El backend debe poseer un motor de flujos de trabajo (Workflow Engine) capaz de autogenerar documentos XML/PDF que fungirán como las "Actas". Estas actas deben ser objetos de base de datos (`Entities`) enlazados referencialmente a los expedientes afectados, almacenando el estado de certificación.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema NO debe permitir ejecutar un algoritmo de purga (eliminación de binarios) o mover lógicamente un expediente al repositorio "Histórico" si no existe un objeto "Acta" vinculado, debidamente autorizado y con estado "Firmado".

📌 **Artículo 2, Fracción I (Actualidad)**
*   **Mandato Legal**: Última versión de la información resultante de adición, modificación o generación de datos en el ejercicio de funciones.
*   **Requerimiento Técnico (Software)**: Implementación de esquemas de Control de Versiones en la Base de Datos (Event Sourcing o Tablas Temporales/Auditoría). Cada registro core debe contener estampas de tiempo granulares (`created_at`, `updated_at`, `deleted_at` para soft-deletes).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Todo intento de modificación sobre un documento o expediente a través de la API, debe generar invariablemente un nuevo registro de versión (V2, V3...). El sistema NUNCA sobrescribirá destructivamente (Hard Delete/Update) la información original previa a la modificación.

📌 **Artículo 2, Fracción I (Archivo de concentración, de trámite e histórico)**
*   **Mandato Legal**: Unidades responsables de administrar los documentos según su uso: cotidiano (trámite), de consulta esporádica hasta su destino final (concentración) y de memoria de relevancia permanente de acceso público (histórico).
*   **Requerimiento Técnico (Software)**: La arquitectura de almacenamiento debe estar particionada lógicamente en tres módulos o *Tiers* (Trámite, Concentración, Histórico). Cada *Tier* requerirá un subsistema de permisos de Control de Acceso Basado en Roles (RBAC). El módulo "Histórico" deberá incluir una pasarela o portal público externo (frontend separado) para el consumo de la memoria documental permanente.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Un documento o expediente NO puede tener un estado dual activo (por ejemplo, "Trámite" y "Concentración" al mismo tiempo). Solo procesos controlados de "Transferencia" pueden mutar el ID del estado de almacenamiento del objeto.

📌 **Artículo 2, Fracción I (Catálogo de disposición documental y Cuadro general de clasificación archivística)**
*   **Mandato Legal**: Registro sistemático que establece valores documentales, vigencia, plazos y destino final (Catálogo), y el instrumento técnico que refleja la producción documental basada en funciones (Cuadro).
*   **Requerimiento Técnico (Software)**: Diseño de modelos de configuración maestros relacionales. Tabla `CuadroGeneralClasificacion` estructurada jerárquicamente (Fondo -> Sección -> Serie) tipo árbol (Adjacency List). Tabla `CatalogoDisposicionDocumental` enlazada a las "Series", incluyendo campos transaccionales de metadatos: `años_vigencia_tramite`, `años_vigencia_concentracion`, `valor_documental` (Enum), `destino_final` (Enum).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema NO permitirá la creación de un Expediente si el usuario no selecciona previamente un nodo tipo "Serie" válido, activo y vigente desde el `CuadroGeneralClasificacion`.

📌 **Artículo 2, Fracción I (Clasificación archivística)**
*   **Mandato Legal**: Identificación y agrupación de expedientes mediante una clave alfanumérica estructurada a partir del Cuadro general.
*   **Requerimiento Técnico (Software)**: Microservicio interno autogenerador de claves. Debe concatenar secuencialmente el código de las jerarquías superiores (Fondo, Sección, Serie) más un identificador serial incrementable asegurando condiciones de carrera y exclusión mutua (Mutex) a nivel de base de datos.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El formulario UI DEBE deshabilitar el campo de clave alfanumérica del expediente para el usuario (solo lectura). La clave solo puede ser asignada automáticamente por el backend para evitar duplicidades o inconsistencias en la máscara de formato.

📌 **Artículo 2, Fracción I (Consulta de documentos)**
*   **Mandato Legal**: Implementación de controles de acceso a los documentos organizados, garantizando el derecho de los usuarios mediante atención de requerimientos.
*   **Requerimiento Técnico (Software)**: Servicio de Autorización intermedio (Middleware ABAC - Attribute Based Access Control) y Módulo de Logs de Auditoría con captura de trazas: ID de Usuario, ID del Documento, Timestamp, IP y tipo de operación (Read, Download).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: La carga útil (Payload/Binary) del documento NUNCA se enviará al cliente HTTP si el módulo de seguridad no valida activamente que el usuario autenticado tiene el requerimiento o perfil correspondiente asignado; guardando inmediatamente un registro del evento.

📌 **Artículo 2, Fracción I (Documento de archivo electrónico)**
*   **Mandato Legal**: Registro que requiere de un dispositivo para su almacenamiento, acceso, lectura, transmisión, respaldo y preservación.
*   **Requerimiento Técnico (Software)**: Integración de un Object Storage cifrado (ej. Amazon S3 o FileSystem cifrado con AES-256 en reposo) y un pipeline automatizado de respaldos (Jobs cron/Scheduler) hacia un servidor de contingencia.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El alta del documento no se considera completada (Commit a la DB) hasta que se reciba el código `HTTP 200 OK` de la escritura en el sistema de almacenamiento de archivos principal Y en la cola asíncrona de replicación para respaldo.

📌 **Artículo 2, Fracción I (Expediente y Glosa)**
*   **Mandato Legal**: Unidad documental ordenada lógica y cronológicamente; debiendo integrarse de esa forma los documentos (Glosa).
*   **Requerimiento Técnico (Software)**: Modelo relacional 1:N entre la tabla `Expedientes` y la tabla `Documentos`. La consulta API principal de un expediente requerirá un `ORDER BY created_at ASC` inmodificable, así como una interfaz de pre-visualización encadenada.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Al "glosar" (agregar) un nuevo documento en el sistema dentro del expediente, el motor debe estampar su timestamp real del servidor (NTP sincronizado). El sistema RECHAZARÁ la inserción manual o alteración de fechas hacia el pasado para forzar un orden alterado.

📌 **Artículo 2, Fracción I (Firma Electrónica Avanzada e Integridad)**
*   **Mandato Legal**: Vinculación exclusiva a los datos que permite detectar modificación ulterior y otorga inalterabilidad/integridad a la información.
*   **Requerimiento Técnico (Software)**: Integración de un módulo de Criptografía Asimétrica e Infraestructura de Clave Pública (PKI). Todo documento finalizado debe procesarse por una función hash criptográfica (ej. SHA-256 o SHA-3). La firma envolvente XML (XAdES) o PDF (PAdES) debe almacenarse resguardando la estampa de tiempo del certificado X.509 de la Autoridad Certificadora.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Al intentar abrir, transferir o visualizar un documento que posee estatus "Firmado", el backend DEBE recalcular dinámicamente el hash del archivo y compararlo con el original. Si la validación falla, se debe mostrar un candado rojo/alerta de "Documento Corrupto/Alterado" y enviar una notificación de incidente a los auditores del sistema.

📌 **Artículo 2, Fracción I (Metadato)**
*   **Mandato Legal**: Conjunto de datos que describen el contexto, contenido y estructura de los documentos para facilitar búsqueda, administración y control de acceso.
*   **Requerimiento Técnico (Software)**: Creación de esquemas de datos clave-valor acoplados a la tabla de Documentos/Expedientes. Integración de un motor de indexación de texto completo (como Elasticsearch o Apache Solr) para búsquedas avanzadas facetadas utilizando estas etiquetas estructuradas.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El motor de carga fallará arrojando un error de validación (HTTP 400 Bad Request) si el payload de un nuevo documento no contiene llenados obligatoriamente los campos predefinidos como "Metadatos Mínimos" (Ej. Origen, Fecha, Autor, Tema) de acuerdo a la configuración del archivo central.

📌 **Artículo 2, Fracción I (Muestreo)**
*   **Mandato Legal**: Operaciones por las que, en el curso de una selección documental, se retienen algunos documentos siguiendo criterios determinados a fin de inferir el valor del conjunto.
*   **Requerimiento Técnico (Software)**: El módulo de valoración documental debe contar con un motor de reglas (Rule Engine) o un creador de consultas dinámicas que permita ejecutar algoritmos de selección aleatoria, sistemática o estratificada sobre la base de datos de expedientes (Ej. scripts con `ORDER BY RANDOM() LIMIT X` o selección por rangos de fecha/atributos).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema debe permitir al "Grupo Interdisciplinario" extraer un subconjunto estadístico (muestra) de una Serie Documental, generando un reporte inmutable (Log/Dataset en formato CSV/PDF) con los IDs seleccionados que servirá como evidencia de la técnica de muestreo aplicada.

📌 **Artículo 2, Fracción I (Oportunidad)**
*   **Mandato Legal**: Información publicada a tiempo para preservar su valor y utilidad para la toma de decisiones de los usuarios.
*   **Requerimiento Técnico (Software)**: Implementación de un programador de tareas (Scheduler / Jobs en segundo plano vía CRON, Celery o similar) acoplado al módulo de Transparencia Proactiva. Los documentos tendrán atributos de metadatos `fecha_programada_publicacion` y `fecha_expiracion`.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema deberá publicar automáticamente (cambiar de estado "Privado" a "Público") el documento exactamente en el timestamp indicado. Si falla, debe emitir una alerta crítica de "Brecha de Oportunidad" al administrador.

📌 **Artículo 2, Fracción I (Organización documental)**
*   **Mandato Legal**: Conjunto de operaciones intelectuales y mecánicas destinadas a la identificación, clasificación, ordenación y descripción de los distintos grupos documentales.
*   **Requerimiento Técnico (Software)**: Interfaz de usuario (UI) integral que unifique tres submódulos obligatorios: 1) Clasificación (menú jerárquico anclado al Cuadro General), 2) Ordenación (grid o drag-and-drop lógico-cronológico) y 3) Descripción (formulario estructurado de metadatos tipo ISAD-G o Dublin Core).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El motor de validación del backend (API) rechazará la creación o cierre de cualquier "Grupo Documental" (Expediente/Serie) con un error `HTTP 422 Unprocessable Entity` si falta la validación cruzada de las tres fases (Identificador válido, orden temporal coherente, campos de descripción mínimos llenos).

📌 **Artículo 2, Fracción I (Registro Central)**
*   **Mandato Legal**: Sistema de control que comprende las actividades encaminadas a custodiar y proteger el acervo histórico, con el objeto de registrar información útil para los usuarios.
*   **Requerimiento Técnico (Software)**: Módulo y Base de Datos independiente o lógicamente aislada (Esquema `ArchivoHistorico`) optimizado para indexación y búsqueda masiva (ej. ElasticSearch o Apache Solr). Incluirá interfaces públicas (OPAC - Online Public Access Catalog).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Todos los registros en el "Registro Central" se tratarán a nivel de base de datos como "WORM" (Write Once, Read Many). Las transacciones `UPDATE` o `DELETE` estarán bloqueadas a nivel base de datos para usuarios estándar, reservando permisos de super-administrador de histórico solo para emergencias documentadas.

📌 **Artículo 2, Fracción I (Responsables de archivo: concentración, trámite, histórico)**
*   **Mandato Legal**: Servidores públicos designados encargados de los acervos documentales en sus respectivas fases (uso cotidiano, semiactivo y valores secundarios).
*   **Requerimiento Técnico (Software)**: Subsistema de Gestión de Identidad y Accesos (IAM / RBAC). La tabla de usuarios deberá relacionarse con una tabla de `Roles` y `Permisos`. Deben existir como mínimo los roles por defecto: `ROLE_RESP_TRAMITE`, `ROLE_RESP_CONCENTRACION`, `ROLE_RESP_HISTORICO`.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El acceso a los endpoints de la API debe estar fuertemente tipado. Un token JWT autenticado con el rol `ROLE_RESP_TRAMITE` NO podrá realizar operaciones sobre el repositorio de "Concentración" (arrojará `HTTP 403 Forbidden`), garantizando la segregación de funciones.

📌 **Artículo 2, Fracción I (Sección y Serie)**
*   **Mandato Legal**: Divisiones jerárquicas del fondo; la Sección basada en atribuciones y la Serie como conjunto de documentos de una misma materia o asunto específico.
*   **Requerimiento Técnico (Software)**: Diseño del Modelo Entidad-Relación (ER) para el Cuadro General de Clasificación. Tablas: `Fondo`, `Secciones`, `Series`. Las relaciones serán jerárquicas con llaves foráneas (`Fondo_ID` en `Secciones`; `Seccion_ID` en `Series`).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El motor de base de datos (RDBMS) debe tener `ON DELETE RESTRICT` (restricciones de integridad referencial). El sistema NO permitirá bajo ninguna circunstancia eliminar una "Sección" si existen "Series" activas dependientes de la misma.

📌 **Artículo 2, Fracción I (Sistema de gestión de documentos)**
*   **Mandato Legal**: Aplicación informática de gestión y control para la organización y conservación de documentos de archivo en soporte papel y electrónico.
*   **Requerimiento Técnico (Software)**: Arquitectura dual para el mapeo de activos. La entidad base `Documento` debe requerir un metadato discriminatorio: `tipo_soporte` (Booleano o Enum: `FÍSICO`, `ELECTRÓNICO`, `HÍBRIDO`). 
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Si el usuario selecciona la creación de un documento `ELECTRÓNICO`, la carga del archivo binario (`file_upload`) es obligatoria. Si selecciona `FÍSICO`, el formulario ocultará la carga del archivo, pero hará campos de "Ubicación Topográfica" (Estante, Nivel, Caja) estrictamente obligatorios.

📌 **Artículo 2, Fracción I (Sistema institucional de archivos)**
*   **Mandato Legal**: Conjunto de registros, procesos, procedimientos, criterios, estructuras, herramientas y funciones que desarrolla cada dependencia.
*   **Requerimiento Técnico (Software)**: Desarrollo de un Módulo de Parametrización y Configuración (Panel de Control). El sistema debe funcionar como un ERP documental, permitiendo la creación de flujos de trabajo personalizados (BPMN), plantillas dinámicas y organigramas.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Cualquier cambio en la estructura del "Sistema Institucional" (modificar un flujo, cambiar un criterio de valoración, reestructurar áreas) debe ser guardado en una tabla inmutable de `Audit_Trail` registrando: Quién, Qué, Cuándo, y el Objeto JSON anterior/nuevo.

📌 **Artículo 2, Fracción I (Transferencia: primaria y secundaria)**
*   **Mandato Legal**: Traslado controlado y sistemático de expedientes. Del de trámite al de concentración (primaria) y del de concentración al histórico (secundaria).
*   **Requerimiento Técnico (Software)**: Implementación de una Máquina de Estados (State Machine) a nivel Backend para el objeto `Expediente`. Los estados permitidos y estrictamente direccionales son: `EN_TRAMITE` -> `TRANS_PRIMARIA_PENDIENTE` -> `EN_CONCENTRACION` -> `TRANS_SECUNDARIA_PENDIENTE` -> `EN_HISTORICO`.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El controlador API DEBE rechazar intentos de salto de estados. Un expediente en estado `EN_TRAMITE` NUNCA podrá ser actualizado directamente a `EN_HISTORICO`. Toda transición debe generar un "Inventario de Transferencia" firmado digitalmente como comprobante.

📌 **Artículo 2, Fracción I (Valor documental)**
*   **Mandato Legal**: Condición de los documentos que les confiere características (primarios: administrativos, legales, fiscales, contables; secundarios: evidenciales, testimoniales, informativas).
*   **Requerimiento Técnico (Software)**: Atributos estructurales obligatorios en el modelo de la base de datos (Clase/Tabla `SeriesDocumentales` y `Expedientes`). Se requieren checkboxes o arreglos de valores para Valores Primarios (ADM, LEG, FIS, CON) y Valores Secundarios (EVI, TES, INF).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Si la serie a la que pertenece un expediente tiene marcado como `TRUE` cualquier "Valor Secundario", la UI del sistema DESHABILITARÁ el botón y el endpoint bloqueando la "Petición de Baja Documental (Destrucción)", obligando forzosamente a iniciar un flujo de "Transferencia Secundaria".

📌 **Artículo 2, Fracción I (Vigencia documental)**
*   **Mandato Legal**: Periodo durante el cual un documento de archivo mantiene sus valores administrativos, legales, fiscales o contables.
*   **Requerimiento Técnico (Software)**: Motor de cálculo temporal (Job Scheduler/Daemon) y campos numéricos enteros (`vigencia_tramite_anios`, `vigencia_concentracion_anios`) parametrizables en el Catálogo de Disposición Documental. 
*   **Regla de Negocio / Criterio de Aceptación (QA)**: A las 00:00 horas (NTP local), el sistema ejecutará un barrido en la BD: Si `fecha_cierre_expediente` + `vigencia_tramite_anios` <= `fecha_actual`, el sistema debe enviar automáticamente una alerta UI/Email al "Responsable de Trámite" indicando que los expedientes listados han caducado e iniciar sugerencias de transferencia.

📌 **Artículo 4, Fracción II (Resoluciones del INAI y Acceso a la Información)**
*   **Mandato Legal**: Propiciar y verificar que se cumplan las determinaciones del INAI en materia de acceso a la información y protección de datos.
*   **Requerimiento Técnico (Software)**: Integración de un Módulo de Anonimización / Testado (Redaction Tool) de documentos electrónicos (PDF). Funcionalidad de enmascaramiento dinámico o "Test de daño".
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Al clasificar un expediente o documento como "Confidencial" (que contenga datos personales), el sistema DEBE exigir la carga de un archivo derivado marcado como "Versión Pública". Las consultas externas o descargas estándar solo devolverán el binario de la "Versión Pública".

📌 **Artículo 7, Fracciones I y II (Estructura de Coordinación y Operativa)**
*   **Mandato Legal**: Prever que los Sistemas cuenten con estructura organizacional (coordinador y áreas operativas) con perfiles de planeación y control.
*   **Requerimiento Técnico (Software)**: Módulo de Gestión de Unidades Administrativas (CRUD Jerárquico) acoplado a la Base de Datos de Usuarios. Capacidad para definir el organigrama y nombrar "Nodos" como "Área Coordinadora" o "Área Operativa".
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema NO permitirá iniciar las operaciones de "Recepción de Correspondencia" o "Apertura de Expedientes" si el administrador global (SuperAdmin) no ha mapeado y asignado usuarios a las Unidades Operativas mínimas requeridas.

📌 **Artículo 8, Fracciones I, II, III y IV (Catálogo de disposición documental e Instrumentos)**
*   **Mandato Legal**: Elaborar el Catálogo (CADIDO) a partir del Cuadro, vinculando funciones, valorando vigencias y documentando estructura (Introducción, Ámbito, Metodología, Fichas de valoración). Presentarlo al Comité para autorización.
*   **Requerimiento Técnico (Software)**: Generador de Documentos/Reportes Complejos en PDF. UI con diseño en "Asistente (Wizard)" paso a paso para consolidar las tablas dinámicas de `Secciones`, `Series`, `Vigencias` y combinarlas con campos de texto enriquecido (Metodología, Marco Jurídico) en un solo documento consolidado.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El estado interno del Catálogo no puede cambiar a `ACTIVO/VIGENTE` hasta que todos los miembros del "Comité" designados en el sistema inserten su Firma Electrónica o autorización por token en la "Hoja de Cierre" generada por el software.

📌 **Artículo 9, Fracciones I y II (Actualización del Catálogo)**
*   **Mandato Legal**: La actualización del Catálogo deberá llevarse a cabo por cambios en control interno o reconsideración de valoración debidamente fundada.
*   **Requerimiento Técnico (Software)**: Control de Versionamiento Semántico (ej. v1.0, v1.1) a nivel de la tabla principal del `CatalogoDisposicionDocumental`. Implementación del patrón de diseño arquitectónico "Event Sourcing" o Tablas de Auditoría Inmutables.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Todo cambio autorizado en las Series, Valores o Plazos NO sobrescribirá (Update) la versión actual. El sistema generará un nuevo registro de Catálogo clonado (v.2), preservando históricamente la v.1 para que los expedientes ya cerrados bajo la regla anterior conserven su trazabilidad jurídica intacta.

📌 **Artículo 11 (Comunicación Exclusiva con el Archivo General de la Nación)**
*   **Mandato Legal**: Los comunicados y el intercambio de información con el Archivo General de la Nación (AGN) deben realizarse de manera exclusiva a través del coordinador de archivos.
*   **Requerimiento Técnico (Software)**: El sistema debe contar con un módulo de integración/comunicación API con el AGN. Este módulo debe estar protegido por un middleware de autorización estricta (RBAC) que valide el rol del usuario que ejecuta la petición HTTP. 
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Cualquier intento de envío de metadatos, catálogos o actas al endpoint externo del AGN será rechazado con un error `403 Forbidden` si el JWT o sesión del usuario no tiene asignado explícitamente el rol `ROLE_COORDINADOR_ARCHIVOS`. 

📌 **Artículo 13, Párrafo Segundo (Convocatoria del Grupo Interdisciplinario)**
*   **Mandato Legal**: La convocatoria y la información sobre los asuntos a tratar en las reuniones del Grupo Interdisciplinario deben entregarse con al menos tres días hábiles de anticipación.
*   **Requerimiento Técnico (Software)**: Implementación de un módulo de agenda y notificaciones (Push/Email vía SMTP). Al crear una "Sesión de Valoración", el sistema debe calcular la fecha considerando un calendario de días hábiles (excluyendo fines de semana y días festivos parametrizables).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El formulario de creación de "Reunión del Grupo Interdisciplinario" deshabilitará a nivel frontend y rechazará en backend cualquier fecha seleccionada en el selector de calendario (`datetime-picker`) que sea menor a `Now() + 3 días hábiles`.

📌 **Artículo 14, Fracción II (Criterios de Valoración Documental)**
*   **Mandato Legal**: El análisis de valoración debe considerar criterios de Procedencia, Diplomático, Contexto, Contenido y Utilización.
*   **Requerimiento Técnico (Software)**: El modelo de datos de la `Ficha_Tecnica_Valoracion` (JSON o Tabla Relacional) debe requerir forzosamente campos de texto enriquecido o selectores paramétricos para justificar cada uno de estos cinco criterios legales de forma independiente.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El motor del sistema no permitirá cambiar el estado de una Serie Documental a "Valorada" o "Aprobada" si los campos `criterio_procedencia`, `criterio_diplomatico`, `criterio_contexto`, `criterio_contenido`, y `criterio_utilizacion` están nulos o contienen menos de un número mínimo de caracteres configurado.

📌 **Artículo 16, Fracción II (Sistema de Recepción de Correspondencia - Oficialía de Partes)**
*   **Mandato Legal**: El sistema informático para recepción de correspondencia debe asignar folios consecutivos, fecha/hora, destinatario, remitente, tipo de documento, número de documento, asunto, observaciones y anexos.
*   **Requerimiento Técnico (Software)**: Creación de la tabla transaccional `Correspondencia_Entrante`. El backend debe autogenerar un `folio` (Unique/Secuencial, reiniciable anualmente) y estampar el `created_at` del servidor. Los campos exigidos por la ley deben mapearse como columnas obligatorias (`NOT NULL`) en la base de datos, con una relación 1:N para el campo de "Anexos" (carga de metadatos de archivos binarios).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: La API de inserción de nueva correspondencia entrante devolverá `HTTP 400` si faltan en el payload JSON las claves `destinatario_id`, `remitente`, `tipo_documento` o `asunto`. El folio y la fecha NO deben poder ser inyectados o manipulados por el usuario desde el frontend.

📌 **Artículo 16, Fracción III (Sistema de Despacho de Correspondencia)**
*   **Mandato Legal**: Para envíos, el sistema debe registrar área solicitante, tipo de documento, número, fecha, nivel de importancia, número de guía y modalidad de entrega.
*   **Requerimiento Técnico (Software)**: Creación de la tabla transaccional `Correspondencia_Saliente`. Debe incluir campos tipo Enum para `nivel_importancia` (Ej. Ordinario, Urgente, Extra-urgente) y `modalidad_entrega` (Ej. Físico, Mensajería, Correo Certificado, Notificación Electrónica).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Si la `modalidad_entrega` seleccionada en el frontend corresponde a un servicio de paquetería externa, el sistema hará dinámicamente obligatorio el campo alfanumérico `numero_guia`. Sin este campo, la transacción de envío no procederá.

📌 **Artículo 16, Fracción VI y Artículo 21, Fracción III (Mensajería y Préstamos de Información Clasificada)**
*   **Mandato Legal**: Tratamiento especial a documentos con leyenda de clasificado, reservado o confidencial, permitiendo el registro de datos mínimos en correspondencia; y para su consulta posterior, exigir acreditación previa del servidor público.
*   **Requerimiento Técnico (Software)**: El objeto documental debe poseer un metadato de "Nivel de Clasificación" (`PÚBLICO`, `RESERVADO`, `CONFIDENCIAL`). El Módulo de Préstamos Electrónicos e Históricos debe interrogar un subsistema de acreditaciones (ACL - Access Control List) para comparar la acreditación de seguridad del usuario autenticado contra el nivel del documento.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Cuando se escanea y sube a sistema un documento etiquetado como `CONFIDENCIAL`, el sistema ofuscará la vista previa y bloqueará la solicitud de "Préstamo Digital/Físico" emitiendo una alerta si el usuario no tiene la bandera booleana `acreditacion_informacion_clasificada = TRUE` aprobada en su perfil.

📌 **Artículo 17, Fracciones II y IV (Glosa Cronológica y Foliado de Expedientes)**
*   **Mandato Legal**: Los documentos deben integrarse a expedientes en forma cronológica para dar trazabilidad (evitando minutarios) y deben foliarse.
*   **Requerimiento Técnico (Software)**: El visor de expedientes electrónicos (Frontend) debe forzar una vista ordenada ascendente basada en el `fecha_creacion_documento`. El backend debe ejecutar un Job de Auto-Foliación digital, estampando un número secuencial virtual en las esquinas de los PDFs integrados al expediente mediante manipulación de binarios (ej. usando bibliotecas como iText o PDFBox).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El usuario NO puede reordenar manualmente los documentos dentro de un expediente (Drag & Drop inhabilitado para fechas de creación divergentes). Al descargar o imprimir un expediente digital completo, el sistema generará un PDF consolidado donde cada página tendrá un número de folio correlativo inalterable impreso por el sistema.

📌 **Artículo 18, Fracciones I, II y III (Documentos de Comprobación Administrativa Inmediata)**
*   **Mandato Legal**: Documentos no fundamentales cuya vigencia no excederá un año. Deben eliminarse con base en un listado general sin requerir dictamen de destino final del AGN, y no deben transferirse al archivo de concentración.
*   **Requerimiento Técnico (Software)**: El Catálogo de Disposición Documental (CADIDO) digital debe permitir etiquetar ciertas Tipologías Documentales con un flag `es_comprobacion_inmediata`. El cronjob de caducidades forzará el campo `vigencia_tramite_anios` a un máximo de 1 año. 
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema EXCLUIRÁ sistemáticamente todos los expedientes/documentos con este flag de las propuestas automatizadas de "Transferencia Primaria". Al cumplirse el año, habilitará el botón de "Eliminación Directa" (Baja) saltándose el flujo de firmas de autorización del AGN, requiriendo únicamente el acta interna.

📌 **Artículo 22 (Devolución de Préstamos ante Baja de Personal)**
*   **Mandato Legal**: Los servidores públicos que causen baja o se separen deben devolver los expedientes en préstamo, emitiendo una constancia de no existencia de préstamos.
*   **Requerimiento Técnico (Software)**: Interoperabilidad con el sistema de Recursos Humanos (HRIS) o un módulo propio de "Bajas de Personal". Generación dinámica de un certificado PDF "Constancia de Liberación de Archivo" consultando la tabla de préstamos activos (`where status = 'EN_PRESTAMO' and user_id = X`).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El administrador del sistema NO podrá deshabilitar la cuenta de un usuario (Soft Delete o deactivar login) ni emitir su "Constancia de Liberación", si la consulta de base de datos arroja que tiene 1 o más expedientes prestados sin registrar fecha de devolución.

📌 **Artículo 24, Fracción II, Incisos a - f (Preservación de Documentos Electrónicos e Inalterabilidad)**
*   **Mandato Legal**: Garantizar legibilidad futura, recuperabilidad, comprensión mediante metadatos, y autenticidad (mecanismos de transferencia, entorno de almacenamiento estable, protección contra alteraciones mediante algoritmos de cifrado o firmas electrónicas).
*   **Requerimiento Técnico (Software)**: 
    1.  **Formatos**: Validación estricta de MIME-Types al subir archivos (forzar conversiones a formatos de preservación como PDF/A).
    2.  **Almacenamiento**: Configuración de almacenamiento tipo WORM (Write Once, Read Many) a nivel Cloud (ej. AWS S3 Object Lock) o SAN, que impida borrados a nivel infraestructura.
    3.  **Seguridad**: Encriptación AES-256 GCM en reposo. Función Hash Criptográfica (SHA-256) registrada en base de datos al momento de la ingesta (Checksum).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Todo binario inyectado al sistema será procesado por un worker que validará que sea un formato de archivo preservable (ej. PDF/A, XML, TIFF). El sistema bloqueará subidas de macros o ejecutables. Cada vez que se recupere un archivo para visualización, el sistema recalculará su hash SHA-256 en memoria y lo comparará con el guardado en la base de datos; si difiere, emitirá una alerta crítica de alteración.

📌 **Artículo 26, Fracciones V, VI y VII (Administración de Proyectos de Digitalización)**
*   **Mandato Legal**: Administrar los digitalizados en un sistema automatizado vinculándolos al soporte papel, asegurar inalterabilidad entre soporte físico y digital.
*   **Requerimiento Técnico (Software)**: Mapeo de gemelos digitales. Todo objeto `Documento_Electronico` ingresado por "Proceso de Digitalización" debe heredar obligatoriamente el metadato referencial de `Clave_Topografica_Fisica` (Estante, Nivel, Caja, Carpeta) de su equivalente en papel.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: La interfaz de carga de lotes de digitalización requerirá doble factor de validación: subir el binario e ingresar el código alfanumérico del expediente físico destino. El sistema auditará que la clave topográfica sea válida en el padrón físico.

📌 **Artículo 29, Fracción II (Plantillas y Mapeo de Correos Electrónicos Institucionales)**
*   **Mandato Legal**: Gestión de correos electrónicos de archivo utilizando plantillas predeterminadas con campos fijos (Cuenta, Unidad productora, Fecha, Destinatarios, Número de correspondencia, Anexos, Mensaje, Siglas, Restricciones, etc.).
*   **Requerimiento Técnico (Software)**: Implementación de un servicio de ingesta de correos (Email Parser vía IMAP/Graph API). El sistema debe extraer las cabeceras estándar de los correos EML/MSG y contar con una UI para que el usuario complete los metadatos archivísticos (Unidad, Referencia, Siglas, Restricción de acceso) antes de convertirlos en un "Documento de Archivo" formal.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Si un correo es seleccionado para integrarse a un expediente, el parser debe desensamblar los archivos adjuntos (anexos) y asociarlos automáticamente al registro padre del correo electrónico en la base de datos. Ningún correo podrá guardarse sin mapear la "Unidad productora" y asignar el "Número de correspondencia de salida".

📌 **Artículos 39 y 42 (Gobierno Abierto, Datos Abiertos y Plataforma Nacional de Transparencia)**
*   **Mandato Legal**: Publicar información de manera proactiva en formatos abiertos (datos.gob.mx) y automatizar la carga/actualización en la Plataforma Nacional de Transparencia (PNT).
*   **Requerimiento Técnico (Software)**: Desarrollo de una capa de Servicios Web RESTful (Endpoints de Integración Externa). El backend requerirá serializadores para transformar los metadatos públicos de expedientes a formato JSON y CSV de acuerdo a la Norma Técnica de Datos Abiertos. Deberán crearse Webhooks o Jobs nocturnos para empujar `payloads` a las APIs del INAI/PNT.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Los endpoints de exportación de Open Data filtrarán estrictamente a nivel de consulta SQL cualquier expediente, documento o metadato marcado como `RESERVADO` o `CONFIDENCIAL`, garantizando que únicamente la información marcada como `PÚBLICA` o sus `Versiones Públicas Testadas` puedan ser extraídas en los archivos CSV/JSON o consumidas por la Plataforma Nacional.

📌 **Anexo Único, Numeral 5.1.1 (Recepción de correspondencia externa)**
*   **Mandato Legal**: Recepción, registro y control de correspondencia. Verificación de envases, destinatario, anexos, asignación de folio, fecha, hora de recepción y acuse de recibo. Identificación de nivel de prioridad (urgente, confidencial).
*   **Requerimiento Técnico (Software)**: Desarrollo de un Módulo de "Oficialía de Partes / Correspondencia Entrante". La tabla `Correspondencia_Entrante` debe autogenerar un `folio_recepcion` único y un `timestamp` inalterable. El formulario UI debe obligar el registro de remitente, destinatario interno, tipo de documento, asunto y un booleano `contiene_anexos`. Se requiere un campo tipo `Enum` para clasificar la prioridad (`ORDINARIA`, `URGENTE`, `CONFIDENCIAL`).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema NO permitirá la edición de la fecha y hora de recepción bajo ninguna circunstancia. Si el usuario marca el check `contiene_anexos = TRUE`, el sistema exigirá forzosamente la carga de al menos un archivo binario o la descripción en texto del anexo físico antes de guardar el registro y emitir el "Acuse de Recibo" (PDF/XML).

📌 **Anexo Único, Numeral 5.1.2 (Despacho de correspondencia interna/externa)**
*   **Mandato Legal**: Despacho de correspondencia oficial validando firmas autógrafas/electrónicas, datos del destinatario, y asignación de folio consecutivo de salida (reiniciable cada año). Registro de la modalidad de envío (mensajería, correo ordinario) y número de guía.
*   **Requerimiento Técnico (Software)**: Creación de la tabla `Correspondencia_Saliente`. Implementación de un generador de secuencias para el `folio_salida` que se reinicie automáticamente a 1 cada 1 de enero a las 00:00 hrs. El formulario debe incluir un selector de `modalidad_envio` y un campo alfanumérico para `numero_guia_rastreo`.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Si la `modalidad_envio` seleccionada es "Paquetería Acelerada" o "Correo Certificado", el campo `numero_guia_rastreo` se vuelve obligatoriamente requerido (NOT NULL). El sistema bloqueará el despacho si el documento principal no cuenta con la validación de estatus `FIRMADO`.

📌 **Anexo Único, Numeral 5.2.1.1 (Organización de documentos en Archivo de Trámite)**
*   **Mandato Legal**: Identificación, registro, glosa (integración lógica y cronológica) al expediente, elaboración de portada (guarda exterior), integración al inventario documental y asignación de clave topográfica.
*   **Requerimiento Técnico (Software)**: Interfaz de "Gestor de Expedientes". Función de "Glosa Electrónica" que relacione el ID del documento con el ID del expediente. Motor de plantillas dinámicas para autogenerar el archivo PDF de la "Portada del Expediente" heredando: Fondo, Sección, Serie, Número de Expediente, Asunto y Fechas extremas.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Al agregar (glosar) un documento a un expediente, el sistema validará que la `fecha_creacion` del documento se encuentre dentro de las fechas de vigencia activas del expediente. Si el documento es más antiguo que el último glosado, el sistema advertirá sobre una "Inconsistencia Cronológica" en el log de auditoría.

📌 **Anexo Único, Numeral 5.2.1.2 (Eliminación de documentos de comprobación administrativa inmediata)**
*   **Mandato Legal**: Eliminación de documentos transitorios (vales de copias, minutas menores) cuya vigencia no exceda un año, excluyéndolos del dictamen del AGN, pero requiriendo una "Relación Simple" y un "Acta Administrativa" interna.
*   **Requerimiento Técnico (Software)**: Módulo de "Bajas Sumarias". Algoritmo que filtre documentos con el flag `es_comprobacion_inmediata = TRUE` y cuya `fecha_creacion` > 365 días. Generador automático de reporte "Relación Simple" y flujo de firmas electrónicas (Workflow) para el "Acta Administrativa" entre el RAT (Responsable Archivo Trámite), CA (Coordinador) y OIC (Órgano Interno de Control).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema permitirá ejecutar el "Hard Delete" o "Purga de Binarios" de estos documentos ESPECÍFICOS sin validar la existencia de un "Dictamen del AGN", SI Y SOLO SI el Acta Administrativa generada en el sistema cuenta con las tres firmas electrónicas requeridas (RAT, CA, OIC).

📌 **Anexo Único, Numeral 5.2.1.3 y 5.2.1.4 (Préstamo, Consulta y Seguimiento de Expedientes)**
*   **Mandato Legal**: Autorización de préstamos, emisión de "Vale de Préstamo", seguimiento de expedientes no devueltos y notificación preventiva 5 días antes del vencimiento del plazo.
*   **Requerimiento Técnico (Software)**: Módulo Transaccional de `Prestamos_Expedientes` (Entidades: `Expediente_ID`, `Usuario_Solicitante_ID`, `Fecha_Prestamo`, `Fecha_Devolucion_Esperada`, `Estatus`). Tarea programada (Cron Job/Worker) que se ejecute diariamente para calcular `Fecha_Devolucion_Esperada - 5 días`.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Un expediente con estatus `EN_PRESTAMO` NO puede ser solicitado por otro usuario ni transferido de archivo. El Cron Job deberá disparar un correo electrónico y una notificación in-app (Push/Alerta UI) al usuario solicitante exactamente 5 días hábiles antes de la fecha de vencimiento.

📌 **Anexo Único, Numeral 5.2.1.5 (Transferencia Primaria)**
*   **Mandato Legal**: Traslado de expedientes de Trámite a Concentración una vez concluida su vigencia. Generación de inventario de transferencia, cotejo físico vs documental, y reasignación de ubicación topográfica.
*   **Requerimiento Técnico (Software)**: Asistente (Wizard) de Transferencia Primaria. El backend debe consultar `Expedientes` donde `estado = 'TRAMITE'` y `fecha_cierre_expediente + vigencia_tramite_anios <= NOW()`. Generación masiva del "Inventario de Transferencia Primaria". Actualización en lote (Batch Update) del atributo `ubicacion_topografica` asignado por el Archivo de Concentración.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: La transición de estado a `EN_CONCENTRACION` se aplicará de forma atómica (Database Transaction). Si un solo expediente del bloque es rechazado durante el "Cotejo" por el RAC, se debe permitir la exclusión individual del expediente del inventario (rollback parcial) antes de finalizar la transferencia.

📌 **Anexo Único, Numeral 5.2.2.3.1 y 5.2.2.3.2 (Baja Documental y Baja Contable)**
*   **Mandato Legal**: Trámite para eliminar documentos sin valor secundario. Requiere Inventario de Baja, Ficha Técnica de Prevaloración, Declaratoria de Prevaloración y Dictamen del AGN. *Excepción*: Si es documentación contable, requiere adicionalmente autorización de la Unidad de Contabilidad Gubernamental (UCG).
*   **Requerimiento Técnico (Software)**: Flujo de Trabajo Bifurcado (BPMN). Si la serie documental del expediente tiene el atributo `valor_primario = 'CONTABLE'`, el flujo exigirá la inyección (carga o validación API) del objeto `Cédula de control de baja de archivo contable UCG` como paso previo obligatorio antes de generar la petición de destino final hacia el AGN. Generación automatizada de la "Declaratoria de Prevaloración" como un PDF inmutable.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El motor de UI bloqueará el botón "Enviar Solicitud al AGN" para cualquier expediente contable si en la base de datos la columna `documento_autorizacion_ucg_id` es `NULL`.

📌 **Anexo Único, Numeral 5.2.2.3.4 (Transferencia Secundaria)**
*   **Mandato Legal**: Traslado sistemático de expedientes con valores históricos (secundarios) al Archivo Histórico o AGN al cumplir vigencia en concentración.
*   **Requerimiento Técnico (Software)**: Consulta de filtrado estricta: `SELECT * FROM Expedientes WHERE estado = 'CONCENTRACION' AND valor_secundario = TRUE AND (fecha_cierre + vigencia_tramite + vigencia_concentracion) <= FECHA_ACTUAL`. Generación de "Inventario de Transferencia Secundaria".
*   **Regla de Negocio / Criterio de Aceptación (QA)**: Cualquier expediente etiquetado desde el Cuadro General con un valor `HISTÓRICO`, `TESTIMONIAL` o `EVIDENCIAL`, tendrá inhabilitada a nivel backend la ruta (Endpoint) de "Baja Documental (Destrucción)". Su único camino final posible en la máquina de estados es `TRANS_SECUNDARIA_PENDIENTE`.

📌 **Anexo Único, Numeral 5.2.3.2 (Conservación en Archivo Histórico)**
*   **Mandato Legal**: Monitoreo de las condiciones ambientales (temperatura y humedad) en las áreas de depósito del acervo histórico, generación de reportes y detección de factores de riesgo.
*   **Requerimiento Técnico (Software)**: Módulo de "Gestión de Infraestructura / Repositorios". La base de datos debe tener una tabla `Monitoreo_Ambiental` (`Area_ID`, `Temperatura`, `Humedad`, `Timestamp`). Puede requerir endpoints tipo API REST / MQTT para ingestar telemetría automática desde sensores IoT, o un formulario para captura manual diaria por el RAH.
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema debe evaluar las lecturas de Temperatura y Humedad al insertarse. Si superan los umbrales configurados como "Factor de Riesgo" (ej. humedad > 60%), el sistema debe disparar automáticamente un Webhook o Alerta de Alta Prioridad a los roles `ROLE_COORDINADOR_ARCHIVOS` y `ROLE_RESP_HISTORICO`.

📌 **Anexo Único, Numeral 5.2.3.3 (Servicio de Consulta Pública en Archivo Histórico)**
*   **Mandato Legal**: Registro de usuarios externos con identificación oficial, uso de instrumentos de consulta (catálogos) y elaboración de boleta de control de consulta física.
*   **Requerimiento Técnico (Software)**: Módulo Frontend "Portal Público / Sala de Consulta". Tabla `Investigadores_Usuarios` vinculada a carga de `Identificacion_Oficial_Base64`. Creador de `Boleta_Consulta_Fisica` que enlace al usuario, el `Expediente_Historico_ID` y la estampa de tiempo de "Salida a sala" y "Retorno a bóveda".
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El sistema no permitirá a un investigador tener más de 'X' (configurable) expedientes en estado "En Consulta Activa" simultáneamente. El expediente histórico debe retornar al estado "Disponible" para poder ser prestado a otro usuario.

📌 **Anexo Único, Numeral 5.7 (Formatos para la gestión documental - Validaciones Estructurales)**
*   **Mandato Legal**: Requisitos obligatorios de contenido para los diversos formatos (Inventarios, Vales, Declaratorias, Fichas de Control), exigiendo campos específicos como "Tradición Documental", "Condiciones de Acceso", "Peso aproximado kg", "Metros lineales".
*   **Requerimiento Técnico (Software)**: La Base de Datos DEBE modelar estas columnas específicas para soportar la generación dinámica de estos formatos. Entidad `Expedientes`/`Transferencias` debe poseer campos: `tradicion_documental` (Enum: Original, Copia), `peso_kg` (Decimal), `metros_lineales` (Decimal), `condiciones_acceso` (Enum: Pública, Reservada, Confidencial).
*   **Regla de Negocio / Criterio de Aceptación (QA)**: El generador de reportes (ej. JasperReports, PDFKit) lanzará una excepción `500 Internal Server Error` o `422 Unprocessable Entity` si se intenta generar un "Inventario de Transferencia" o "Baja" y los campos de `peso_kg` o `metros_lineales` de las cajas asociadas están vacíos (Null), garantizando que el documento legal nunca se imprima incompleto.
