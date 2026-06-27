# Lineamientos oficiales emitidos por el Archivo General de la Nación para regular la organización y conservación de los documentos en el Poder Ejecutivo Federal de México. 

📌 Artículo / Fracción: Lineamiento Primero
Mandato Legal: Los lineamientos establecen los criterios de organización y conservación para que los archivos del Poder Ejecutivo Federal sean preservados íntegros, disponibles y faciliten el acceso a la información.
Requerimiento Técnico (Software): El sistema backend debe implementar mecanismos de alta disponibilidad (High Availability) y redundancia de datos. Para la integridad, todo archivo digital ingresado debe generar automáticamente un hash criptográfico (ej. SHA-256) en la base de datos para detectar cualquier alteración posterior. Debe existir un motor de búsqueda indexado (ej. Elasticsearch) que garantice la disponibilidad inmediata de los metadatos públicos.
Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe permitir la modificación silenciosa de ningún documento cargado; cualquier alteración de bytes debe invalidar el hash original y generar una alerta de seguridad (Critical) en el log de auditoría.

📌 Artículo / Fracción: Lineamiento Tercero
Mandato Legal: La organización debe asegurar la disponibilidad, localización expedita, integridad y conservación de los documentos de archivo en posesión de las dependencias.
Requerimiento Técnico (Software): El frontend debe incluir un módulo de "Búsqueda Expedita" que permita consultas multicriterio (full-text search, por metadatos, por fechas y por área). A nivel de base de datos, las tablas principales de documentos deben contar con índices optimizados. Para la conservación, el almacenamiento en la nube o en servidores on-premise debe incluir rutinas de backup automatizadas e inmutables (WORM - Write Once Read Many) para evitar la pérdida de información.
Regla de Negocio / Criterio de Aceptación (QA): El tiempo de respuesta de una consulta documental (localización expedita) en la interfaz de usuario no debe superar los 2 segundos, incluso con más de 1 millón de registros indexados.

📌 Artículo / Fracción: Lineamiento Cuarto, Fracción I
Mandato Legal: El responsable del área coordinadora debe participar en medidas dirigidas a la conservación de documentos en los archivos de trámite, concentración e históricos.
Requerimiento Técnico (Software): El sistema debe modelar una arquitectura de almacenamiento por niveles (Tiered Storage) que refleje el ciclo vital del documento. La base de datos debe asignar una etiqueta de "Fase de Archivo" (Enum: TRAMITE, CONCENTRACION, HISTORICO) a cada expediente, moviendo físicamente los archivos a particiones de almacenamiento más económicas/frías conforme pasan a la fase histórica, sin perder la referencia en la base de datos relacional.
Regla de Negocio / Criterio de Aceptación (QA): Un documento etiquetado en "Archivo Histórico" debe ser de solo lectura (Read-Only) a nivel de sistema de archivos y base de datos; el sistema rechazará cualquier intento de edición (HTTP 403 Forbidden).

📌 Artículo / Fracción: Lineamiento Cuarto, Fracción II
Mandato Legal: Solicitar la difusión en el Portal de Obligaciones de Transparencia de los acuerdos, criterios y políticas aprobados por el Comité de Información.
Requerimiento Técnico (Software): El backend debe exponer una API RESTful pública o contar con un módulo de integración (Webhooks/ETL) que permita sincronizar automáticamente los documentos catalogados como "Acuerdos/Políticas Públicas" con la Plataforma Nacional de Transparencia (PNT) o el portal institucional.
Regla de Negocio / Criterio de Aceptación (QA): Al marcar un documento normativo como "Aprobado por el Comité" en el flujo de trabajo, el sistema debe disparar automáticamente la publicación de sus metadatos e hipervínculo público hacia la API del portal de transparencia.

📌 Artículo / Fracción: Lineamiento Cuarto, Fracción III
Mandato Legal: Actualizar los instrumentos de control y consulta archivística en coordinación con los responsables de los archivos.
Requerimiento Técnico (Software): Desarrollo de un "Módulo de Instrumentos de Control" que permita operaciones CRUD (Crear, Leer, Actualizar, Borrar) sobre el Cuadro General de Clasificación Archivística (CGCA) y el Catálogo de Disposición Documental (CADIDO). Esta interfaz debe contar con control de concurrencia y un historial de versiones (Versioning) para auditar qué administrador modificó los códigos o vigencias.
Regla de Negocio / Criterio de Aceptación (QA): Cualquier actualización en las series documentales del CADIDO debe generar un registro en la tabla de historial de versiones y NO debe corromper los expedientes históricos ya clasificados con versiones anteriores del catálogo.

📌 Artículo / Fracción: Lineamiento Cuarto, Fracción IV
Mandato Legal: Elaborar un calendario anual de transferencias documentales para cumplir con las vigencias y plazos de conservación del catálogo de disposición documental.
Requerimiento Técnico (Software): Implementación de un motor de reglas (Cron Jobs / Tareas programadas) en el backend que escanee diariamente la fecha de cierre de los expedientes. El sistema debe cruzar esta fecha con la vigencia estipulada en la tabla `CADIDO` y generar automáticamente alertas en el Dashboard y un reporte pre-calculado ("Calendario de Transferencias Propuesto") para los administradores.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe impedir la transferencia de un expediente al Archivo de Concentración si la vigencia documental en Trámite (calculada desde la fecha de cierre del expediente) no se ha cumplido exactamente en días naturales.

📌 Artículo / Fracción: Lineamiento Cuarto, Fracción V
Mandato Legal: Elaborar y actualizar el registro de los responsables de los archivos.
Requerimiento Técnico (Software): Módulo de Identidad y Accesos (IAM / RBAC - Role Based Access Control) en el cual se debe mantener un padrón estructurado de los responsables. La base de datos debe relacionar obligatoriamente a un usuario del sistema (User_ID) con un tipo de archivo (Trámite, Concentración, Histórico) y una Unidad Administrativa.
Regla de Negocio / Criterio de Aceptación (QA): El sistema no debe permitir que exista una "Unidad Administrativa" activa sin al menos un "Responsable de Archivo de Trámite" asignado en la base de datos.

📌 Artículo / Fracción: Lineamiento Quinto
Mandato Legal: Elaborar la guía simple de archivos que describa sus series y relacione los archivos, especificando nombre, cargo, dirección, teléfono y correo electrónico del responsable.
Requerimiento Técnico (Software): Creación de una tabla `Guia_Simple` en la base de datos que realice un JOIN con la tabla de `Usuarios` y la tabla del `CGCA`. El frontend debe tener un generador dinámico de reportes que exporte la Guía Simple en formatos abiertos (PDF, CSV, XML) validando que los campos: `Nombre_Completo`, `Cargo`, `Direccion_Fisica`, `Telefono` y `Email_Institucional` tengan formato válido (Regex para correos y teléfonos).
Regla de Negocio / Criterio de Aceptación (QA): Si al generar el reporte de la Guía Simple falta el correo electrónico o el teléfono de un responsable asignado, el sistema debe arrojar un error de validación (Missing Fields) y requerir la actualización del perfil de usuario antes de generar el documento.

📌 Artículo / Fracción: Lineamiento Sexto
Mandato Legal: Todo documento de archivo generado en el desarrollo de funciones debe estar vinculado con las series registradas en los instrumentos de control (CGCA).
Requerimiento Técnico (Software): Restricción de base de datos a nivel de esquema. La tabla `Documentos` o `Expedientes` debe tener una Llave Foránea (Foreign Key) obligatoria `id_serie_documental` que apunte a la tabla del `Cuadro_Clasificacion`. La interfaz de carga de documentos debe mostrar un menú desplegable (Dropdown) anidado de Fondo -> Sección -> Serie, siendo imposible guardar el registro sin esta selección.
Regla de Negocio / Criterio de Aceptación (QA): Un usuario no podrá realizar el POST a la API para crear un nuevo expediente si el payload no incluye un UUID válido correspondiente a una serie documental activa en el sistema.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción I
Mandato Legal: Establecer un área de control para registrar y controlar la entrada, salida y distribución de correspondencia.
Requerimiento Técnico (Software): Desarrollo de un módulo de "Oficialía de Partes Digital / Ventanilla Única". Debe incluir bandejas de entrada (Inbox) y salida (Outbox) institucionales. La base de datos registrará el tipo de flujo (Entrada/Salida/Interno) e implementará una máquina de estados (Status: Recibido, Enrutado, Despachado).
Regla de Negocio / Criterio de Aceptación (QA): Cada registro de correspondencia debe generar automáticamente un acuse de recibo digital (PDF) inviolable con estampa de tiempo del servidor al cambiar el estado a "Recibido".

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción II
Mandato Legal: Asignar un número de folio consecutivo a cada documento, reiniciando anualmente, identificando asunto, fecha y hora de recepción, nombre y cargo de remitente y destinatario.
Requerimiento Técnico (Software): Servicio de autoincremento seguro para folios que prevenga condiciones de carrera (Race Conditions) en concurrencia masiva. El formato del folio debe incluir el año en curso y reiniciar a 0001 el 1 de enero a las 00:00:00 horas del servidor. El modelo de datos (`Correspondencia`) exigirá los campos `Folio`, `Asunto` (Varchar), `Fecha_Hora` (Timestamp), `Remitente_Nombre`, `Remitente_Cargo`, `Destinatario_Nombre` y `Destinatario_Cargo`.
Regla de Negocio / Criterio de Aceptación (QA): Al registrar simultáneamente 50 documentos en el mismo milisegundo, la base de datos debe asignar folios únicos estrictamente secuenciales sin duplicidades. Si el reloj del sistema marca 1 de enero del nuevo año, el siguiente folio asignado debe ser forzosamente "0001".

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción III
Mandato Legal: Establecer procedimientos técnicos asociados al manejo y seguimiento de los documentos generados.
Requerimiento Técnico (Software): Implementación de un flujo de trabajo (Workflow Engine) que documente la trazabilidad (Traceability). Se requiere una tabla `Documento_Trazabilidad` que registre cada transferencia interna, préstamo o asignación, capturando el `Usuario_Origen`, `Usuario_Destino`, `Fecha_Turno` y `Accion_Realizada`.
Regla de Negocio / Criterio de Aceptación (QA): El frontend debe renderizar un diagrama visual (Línea de tiempo o Kanban) donde se evidencie en qué bandeja o cuenta de usuario se encuentra físicamente/digitalmente el documento en tiempo real.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción IV
Mandato Legal: Identificar la serie y asignar la clasificación archivística de conformidad con los códigos del Cuadro General de Clasificación Archivística y Catálogo de Disposición Documental.
Requerimiento Técnico (Software): En la Interfaz de Usuario, al momento de clasificar, el sistema debe autocompletar o concatenar la clave alfanumérica de clasificación (ej. "Fondo-Sección-Serie"). El backend debe validar que el código asignado exista de manera exacta en la tabla referencial del CGCA vigente.
Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará cualquier captura manual (texto libre) en el campo de "Clasificación Archivística"; este valor solo puede poblarse mediante la selección estricta desde el catálogo relacional aprobado.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción V
Mandato Legal: Integrar los expedientes por asunto, desde su apertura hasta el cierre o conclusión, observando funciones y atribuciones.
Requerimiento Técnico (Software): Arquitectura de datos jerárquica: `Expediente` (1) -> (N) `Documentos`. La tabla `Expedientes` debe tener un campo booleano o de estado `Estado_Expediente` (Abierto/Cerrado). La UI debe tener un botón de "Cierre de Expediente" que evalúe si la unidad administrativa del usuario tiene los permisos (atribuciones) configurados en su perfil para cerrar dicho asunto.
Regla de Negocio / Criterio de Aceptación (QA): Un usuario no podrá agregar nuevos documentos digitales a un expediente cuyo estado en la base de datos haya sido marcado como "Cerrado", excepto por administradores con rol de "Supervisión Archivística" con justificación forzosa en log.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción VI
Mandato Legal: Precisar los mecanismos para la descripción de la información de los expedientes, vinculando los documentos con las funciones sustantivas y tomando en cuenta la relación entre los niveles de descripción (sección, serie y expediente).
Requerimiento Técnico (Software): La base de datos debe implementar un esquema de metadatos relacional y jerárquico (Árbol de Nodos). La entidad `Documento` debe heredar automáticamente las propiedades de retención y clasificación de la entidad padre `Expediente`, y este a su vez de la `Serie` y `Sección`. En el frontend, el módulo de captura documental debe desplegar "migas de pan" (breadcrumbs) o un árbol de directorios que haga visualmente explícita esta dependencia multinivel.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe impedir (arrojar error de validación) la creación de un expediente "huérfano"; es decir, todo nuevo registro debe tener forzosamente asignados los identificadores de Sección y Serie correspondientes en la base de datos.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción VII
Mandato Legal: Garantizar mediante procedimientos específicos el traslado controlado y sistemático de expedientes del archivo de trámite al de concentración (transferencia primaria), y de este al histórico o Archivo General de la Nación (transferencia secundaria).
Requerimiento Técnico (Software): Desarrollo de un motor de flujos de trabajo (Workflow Engine) que gestione los estados del ciclo de vida documental (`TRAMITE`, `CONCENTRACION`, `HISTORICO`). El sistema debe incluir bandejas de entrada para la aprobación de transferencias y la generación automática de "Actas de Transferencia" en formato PDF, firmadas electrónicamente (PKI) por los responsables de entrega y recepción.
Regla de Negocio / Criterio de Aceptación (QA): Un expediente no podrá cambiar su estado a "CONCENTRACION" en la base de datos si el acta de transferencia primaria asociada no cuenta con las firmas electrónicas válidas de ambas partes (remitente y receptor).

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción VIII
Mandato Legal: Desarrollar procedimientos que garanticen la preservación y prevengan alteraciones físicas y de información en los documentos de archivo, manteniéndolos accesibles para consulta.
Requerimiento Técnico (Software): Implementación de almacenamiento Inmutable (WORM - Write Once, Read Many) y mecanismos de fixity (comprobación de integridad) mediante el cálculo de hashes (SHA-256 o superior) al momento de la ingesta. El backend debe ejecutar auditorías programadas (cron jobs) que recalculen los hashes de los archivos y los comparen con el registro original de la base de datos para detectar degradación de bits o manipulación.
Regla de Negocio / Criterio de Aceptación (QA): Si el chequeo de integridad programado detecta una discrepancia en el hash de un documento almacenado, el sistema debe bloquear el acceso al archivo alterado, generar una alerta crítica de seguridad y restaurar automáticamente la copia de respaldo íntegra.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción IX
Mandato Legal: Establecer mecanismos de prevaloración para analizar funciones y atribuciones, identificando los documentos de archivo para determinar sus valores documentales.
Requerimiento Técnico (Software): El modelo de datos de la tabla `Series_Documentales` y `Expedientes` debe incluir campos booleanos (Checkboxes en el UI) para asignar los valores primarios (`Valor_Administrativo`, `Valor_Legal`, `Valor_Fiscal/Contable`) y secundarios (`Valor_Evidencial`, `Valor_Testimonial`, `Valor_Informativo`). 
Regla de Negocio / Criterio de Aceptación (QA): El sistema exigirá que al menos un "Valor Documental" primario sea seleccionado al momento de dar de alta una nueva serie documental en el Catálogo de Disposición Documental (CADIDO); de lo contrario, el botón de "Guardar" permanecerá inhabilitado.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción X
Mandato Legal: Establecer los criterios de clasificación de la información conforme a los artículos 13, 14 y 18 de la Ley Federal de Transparencia y Acceso a la Información Pública Gubernamental.
Requerimiento Técnico (Software): Módulo de seguridad y etiquetado a nivel de registro (Row-Level Security). Cada documento y expediente debe contar con un atributo de "Nivel de Acceso" (Enum: `PUBLICO`, `RESERVADO`, `CONFIDENCIAL`). Si el atributo es "RESERVADO", el sistema debe exigir un campo de fecha "Periodo_de_Reserva_Fin". 
Regla de Negocio / Criterio de Aceptación (QA): Un usuario sin el rol de "Autoridad Clasificadora" o "Titular" recibirá un error HTTP 403 (Prohibido) si intenta consultar o previsualizar el contenido (PDF/Imagen) de un documento etiquetado como "Reservado" o "Confidencial", mostrando únicamente los metadatos públicos.

📌 Artículo / Fracción: Lineamiento Séptimo, Fracción XI
Mandato Legal: Establecer un programa de verificación periódica (auditoría) del Sistema Institucional de Archivos, con frecuencia, métodos de revisión y responsables definidos.
Requerimiento Técnico (Software): Implementación de un Log de Auditoría (Audit Trail) inalterable que registre el 100% de las interacciones de los usuarios (Eventos de Lectura, Creación, Modificación, Eliminación, Intentos fallidos de acceso). Se requiere un submódulo de "Reportes de Auditoría" en el frontend para exportar sábanas de datos cruzando logs de usuarios vs manipulación de expedientes.
Regla de Negocio / Criterio de Aceptación (QA): Todo registro en el log de auditoría debe incluir obligatoriamente el Timestamp del servidor, el User_ID, la IP de origen, el endpoint consumido y el ID del recurso afectado; la base de datos debe impedir eliminaciones directas (`DELETE`) sobre la tabla del log.

📌 Artículo / Fracción: Lineamiento Octavo, Fracción I y II
Mandato Legal: Los responsables de los archivos de trámite deben identificar la información relacionada con los procesos internos de sus manuales, y proponer los documentos mínimos que deben integrar los expedientes generados por su unidad.
Requerimiento Técnico (Software): Módulo de "Plantillas de Expediente" (Checklists). Al asociar un tipo de trámite a una Serie, el sistema debe permitir a los administradores definir un arreglo (`Array`) de "Documentos Mínimos Obligatorios" (ej. 1. Solicitud, 2. Identificación, 3. Resolución). El frontend mostrará una barra de progreso que indique el porcentaje de integración del expediente.
Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará la acción "Cerrar Expediente" y mostrará un mensaje de advertencia si los slots definidos como "Documentos Mínimos" en la plantilla asociada no tienen un archivo digital o metadato cargado que los sustente.

📌 Artículo / Fracción: Lineamiento Octavo, Fracción III
Mandato Legal: Elaborar y mantener actualizados los inventarios documentales del archivo de trámite.
Requerimiento Técnico (Software): Generador dinámico de reportes tabular. El sistema debe consultar la tabla de `Expedientes` filtrando por el área responsable y exportar automáticamente la metadata estructurada en el formato normativo de "Inventario General", "Inventario de Transferencia" o "Inventario de Baja" (PDF/Excel).
Regla de Negocio / Criterio de Aceptación (QA): La generación de inventarios documentales debe incluir el cálculo exacto del "Número de Fojas" sumando la metadata de peso/páginas de cada documento digital contenido, validando que el inventario concuerde 100% con la base de datos en tiempo real.

📌 Artículo / Fracción: Lineamiento Octavo, Fracción IV
Mandato Legal: Instrumentar las medidas necesarias para evitar la acumulación de documentos de consulta esporádica, asegurando el estricto cumplimiento de los plazos de conservación previstos en el Catálogo de disposición documental.
Requerimiento Técnico (Software): Dashboard analítico con alertas predictivas ("Semáforo de Vigencias"). Un proceso en segundo plano (Worker) evaluará diariamente la `Fecha_Cierre` de cada expediente sumando los años de `Vigencia_Tramite`. Cambiará el estatus visual a "Vigencia Expirada (Rojo)" y enviará notificaciones push o por correo electrónico a los responsables de archivo.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe enlistar obligatoriamente en la bandeja de "Transferencias Pendientes" todos los expedientes cuyo plazo legal de conservación en Trámite haya vencido al día de la consulta.

📌 Artículo / Fracción: Lineamiento Noveno, Fracciones I y II
Mandato Legal: Los responsables de concentración deben recibir transferencias primarias y realizar transferencias secundarias. Deben solicitar al área coordinadora, con visto bueno de la unidad generadora, la liberación de expedientes para su destino final.
Requerimiento Técnico (Software): Implementación de una "Bandeja de Transferencias" específica para el rol de `Usuario_Concentracion`. Para el destino final, se requiere un workflow de autorización multi-firma: el sistema emitirá una notificación automatizada a la `Unidad_Generadora` (visto bueno) antes de habilitar el botón "Dictamen de Baja" o "Transferencia Histórica". Si la unidad generadora dejó de existir, el workflow debe permitir redireccionar la solicitud de visto bueno al área coordinadora de archivos o a la unidad que absorbió sus funciones.
Regla de Negocio / Criterio de Aceptación (QA): El flujo de "Destino Final" no debe permitir avanzar al estado de baja o histórico si el registro en la base de datos no cuenta con el flag booleano `visto_bueno_generador = TRUE` y su respectiva estampa de firma electrónica.

📌 Artículo / Fracción: Lineamiento Décimo, Fracción I
Mandato Legal: El archivo histórico debe establecer un plan de preservación digital que establezca las medidas para la migración y respaldo en medios tecnológicos para garantizar disponibilidad, autenticidad e integridad a largo plazo.
Requerimiento Técnico (Software): Módulo de Preservación Digital a Largo Plazo (Digital Preservation Engine). El sistema debe integrar herramientas de migración de formatos (ej. conversión automática de .doc a .pdf/A o XML). Debe generar paquetes de información de archivo (AIP según el estándar OAIS) y contar con políticas de respaldo redundante y geo-distribuido.
Regla de Negocio / Criterio de Aceptación (QA): Al ingresar un documento al archivo histórico, el sistema debe convertir automáticamente los formatos ofimáticos propietarios a formatos abiertos y estandarizados para preservación (ej. PDF/A), manteniendo el archivo original de forma inalterable y vinculando ambos bajo el mismo identificador.

📌 Artículo / Fracción: Lineamiento Décimo Primero y Décimo Segundo
Mandato Legal: Los instrumentos de control deben reflejar la estructura del archivo basada en atribuciones. El cuadro general de clasificación atenderá los niveles de fondo, sección y serie (e intermedios), identificados mediante clave alfanumérica.
Requerimiento Técnico (Software): Base de datos con tablas para `Estructura_Organica` y `CGCA`. El sistema exigirá que cada `Sección` archivística esté vinculada (Foreign Key) a una atribución legal de la dependencia. Los identificadores primarios (Claves) de Fondo, Sección y Serie deben validarse en el backend con una Expresión Regular (Regex) que permita únicamente caracteres alfanuméricos estandarizados, concatenando los niveles (ej. FONDO-SEC-SERIE).
Regla de Negocio / Criterio de Aceptación (QA): El formulario de alta de series documentales no debe aceptar claves que contengan caracteres especiales no alfanuméricos (como $%&), previniendo inconsistencias en la codificación normativa del CGCA.

📌 Artículo / Fracción: Lineamiento Décimo Tercero
Mandato Legal: Las dependencias deben actualizar y poner a disposición del público en el Portal de Obligaciones de Transparencia, su cuadro general de clasificación, catálogo de disposición y guía simple de archivos.
Requerimiento Técnico (Software): El backend debe exponer Endpoints RESTful (API de Datos Abiertos) en formatos interoperables (JSON/XML) para el CGCA, CADIDO y Guía Simple. Debe existir una funcionalidad de sincronización que haga un "push" de estos datos actualizados hacia la Plataforma Nacional de Transparencia.
Regla de Negocio / Criterio de Aceptación (QA): Cada vez que un "Super Administrador" apruebe y publique una nueva versión del Cuadro o Catálogo en el sistema, el software debe actualizar automáticamente la API pública sin necesidad de intervención manual.

📌 Artículo / Fracción: Lineamiento Décimo Cuarto (Fracciones I a XI)
Mandato Legal: Los expedientes deben contener una portada o guarda exterior con datos mínimos: Unidad administrativa, Fondo, Sección, Serie, Número de expediente, Fechas de apertura/cierre, Asunto, Valores, Vigencia, Fojas útiles y Condiciones de acceso (público, reservado o confidencial).
Requerimiento Técnico (Software): Modelado riguroso del esquema (Entity-Relationship) para la tabla `Expediente`, marcando como `NOT NULL` (requeridos) los campos correspondientes a las fracciones I a XI. El frontend incluirá un botón "Generar Portada", el cual llamará a una librería de creación de PDFs (ej. ReportLab, PDFKit) para incrustar esta metadata exacta en una plantilla estandarizada lista para su impresión y colocación física en la carpeta.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe calcular automáticamente las "Fojas Útiles al Cierre" sumando las fojas individuales de los documentos y validar que la "Vigencia" y "Valores" coincidan exactamente con la Serie seleccionada en el CGCA, impidiendo al usuario editar estos últimos campos manualmente en la portada.

📌 Artículo / Fracción: Lineamiento Décimo Quinto
Mandato Legal: Los expedientes y documentos clasificados como reservados o confidenciales deberán contener la leyenda de clasificación conforme a los Lineamientos Generales en la materia.
Requerimiento Técnico (Software): El motor de generación de PDFs y visualización del frontend debe incluir un módulo de marcas de agua y estampado dinámico. Cuando el atributo `Condicion_Acceso` de un expediente sea `RESERVADO` o `CONFIDENCIAL`, el sistema inyectará automáticamente en la primera página (o portada) una plantilla de texto sobrepuesta con la leyenda de clasificación normativa, extrayendo la fecha, el periodo de reserva y el fundamento legal directamente de los metadatos.
Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe permitir la descarga o previsualización de un documento clasificado sin que la leyenda de confidencialidad o reserva haya sido incrustada en el archivo resultante; la ausencia de este metadato en la capa visual bloqueará la renderización (Error HTTP 422 Unprocessable Entity).

📌 Artículo / Fracción: Lineamiento Décimo Sexto
Mandato Legal: Para determinar los plazos de conservación señalados en el catálogo, se deberá atender, entre otros, el periodo de reserva señalado en el índice de expedientes reservados.
Requerimiento Técnico (Software): El algoritmo de cálculo de retención documental en el backend no debe depender exclusivamente de la vigencia del Catálogo de Disposición Documental (CADIDO). Debe implementar una evaluación condicional: evaluar la tabla `Indice_Expedientes_Reservados`. Si un expediente tiene un `Periodo_Reserva` activo, el motor ajustará la fecha proyectada de baja o transferencia para que nunca ocurra antes de que expire dicho periodo de reserva.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe excluir automáticamente de las listas de "Baja Documental" o "Transferencia" a cualquier expediente cuya fecha de expiración de reserva legal sea posterior a su fecha de vigencia archivística.

📌 Artículo / Fracción: Lineamiento Décimo Séptimo, Fracciones I, II y III
Mandato Legal: Las dependencias enviarán al Archivo General de la Nación (AGN), a más tardar el último día de febrero de cada año, su catálogo de disposición documental (o actualización/ratificación) para registro y validación.
Requerimiento Técnico (Software): Implementación de un Cron Job (Tarea Programada) que se ejecute el 1 de febrero de cada año. El sistema generará una alerta en el dashboard del "Coordinador de Archivos" exigiendo cargar el Oficio de Envío al AGN. El módulo debe permitir exportar el CADIDO vigente en formato XML/Excel interoperable y registrar los metadatos del acuse de recibo del AGN (`Fecha_Envio`, `Folio_Acuse`, `Tipo_Notificacion`).
Regla de Negocio / Criterio de Aceptación (QA): Si el reloj del servidor marca el 1 de marzo y el sistema no tiene registrado un evento válido de "Envío de CADIDO al AGN" para el año en curso, disparará una notificación de incumplimiento legal (Compliance Alert) a nivel gerencial.

📌 Artículo / Fracción: Lineamiento Décimo Octavo, Párrafo Primero
Mandato Legal: A partir de la desclasificación de los expedientes reservados, el plazo de conservación adicionará un periodo igual al de reserva o al que establezca el catálogo de disposición documental, si éste fuera mayor.
Requerimiento Técnico (Software): El backend debe contar con un disparador (Trigger o Webhook) asociado al evento `Desclasificar_Expediente`. Al ejecutarse, la lógica de negocio recalculará la `Fecha_Fin_Conservacion`. La fórmula matemática estricta a implementar en código es: `Nueva_Vigencia = MAX(Años_Periodo_Reserva, Años_Vigencia_CADIDO)`. Este nuevo periodo comenzará a contar a partir del timestamp exacto de desclasificación.
Regla de Negocio / Criterio de Aceptación (QA): Al cambiar el estado de un expediente de "Reservado" a "Público", el sistema debe actualizar su fecha de baja obligatoriamente tomando el valor máximo entre su tiempo de reserva previo y su vigencia de catálogo, generando un log inmutable del recálculo.

📌 Artículo / Fracción: Lineamiento Décimo Octavo, Párrafo Segundo
Mandato Legal: Aquellos documentos que hayan sido objeto de solicitudes de acceso a la información serán conservados en el archivo de concentración por dos años más a la conclusión de su vigencia documental.
Requerimiento Técnico (Software): Añadir un atributo booleano (Flag) a nivel base de datos: `Vinculado_Solicitud_Transparencia` (Default: FALSE). Si el usuario o una API externa (Plataforma Nacional de Transparencia) marcan este flag como `TRUE`, el motor de retención del sistema inyectará automáticamente un `OFFSET + 2 YEARS` a la variable `Vigencia_Concentracion` de ese documento/expediente específico.
Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará absolutamente la inclusión en un "Dictamen de Baja" de cualquier documento marcado con solicitud de transparencia, hasta que el cálculo de `Fecha_Vigencia_Concentracion_Original + 2 años` se haya cumplido matemáticamente en el servidor.

📌 Artículo / Fracción: Lineamiento Décimo Noveno
Mandato Legal: Las solicitudes de dictamen de destino final, dictámenes del AGN y actas de baja o transferencia secundaria deberán ser publicadas en los términos de la Ley Federal de Transparencia.
Requerimiento Técnico (Software): Desarrollo de un microservicio de integración (API Client) hacia el Portal de Obligaciones de Transparencia. Cuando un flujo de Destino Final culmine y el acta sea firmada digitalmente, el sistema ejecutará un POST a la API pública enviando el PDF del acta y su metadata (JSON). 
Regla de Negocio / Criterio de Aceptación (QA): El estatus interno de un expediente en el sistema no cambiará a "Baja Completada" ni "Transferido al AGN" hasta que la API de Transparencia devuelva un código HTTP 200 OK o 201 Created confirmando su publicación exitosa.

📌 Artículo / Fracción: Lineamiento Vigésimo, Fracciones I, II y III
Mandato Legal: Deberán ser conservados en el archivo de concentración por un periodo mínimo de siete años: dictámenes de baja, actas de baja y actas por documentación siniestrada.
Requerimiento Técnico (Software): Regla estricta a nivel de base de datos (Check Constraint) para la tipología documental "Instrumentos de Baja/Siniestro". El sistema forzará que la variable `Vigencia_Concentracion` sea `>= 7` años independientemente de lo que el administrador intente configurar manual o paramétricamente en el sistema.
Regla de Negocio / Criterio de Aceptación (QA): Si un usuario con privilegios de administrador intenta editar la vigencia de la serie documental de "Actas de Baja" para que sea menor a 7 años, el sistema lanzará una excepción (Error de Validación de Reglas de Negocio) y revertirá la transacción.

📌 Artículo / Fracción: Lineamiento Vigésimo Primero
Mandato Legal: Los documentos electrónicos deberán ser clasificados en términos del cuadro general (CGCA), administrados conforme al catálogo (CADIDO) y preservados con estrategias para ser accesibles a largo plazo.
Requerimiento Técnico (Software): El backend de ingesta (Upload Module) validará que todo archivo digital reciba forzosamente una clave de clasificación. Para asegurar el acceso a largo plazo, el sistema implementará rutinas automatizadas de migración de formatos: al subir un `.docx` o `.xlsx`, el sistema de preservación (backend worker) creará y almacenará una copia espejo en un formato estandarizado (ej. `.pdf/A` o `.xml`), preservando la capacidad de lectura sin depender del software original.
Regla de Negocio / Criterio de Aceptación (QA): Un archivo electrónico cargado al sistema sin la metainformación obligatoria del CGCA/CADIDO será rechazado (Rollback), y todo documento ofimático propietario debe generar automáticamente su par en formato de preservación digital (PDF/A) en el almacenamiento.

📌 Artículo / Fracción: Lineamiento Vigésimo Segundo
Mandato Legal: Los documentos electrónicos y mensajes de datos surtirán efectos de firma autógrafa cuando sean autentificados con la Firma Electrónica Avanzada.
Requerimiento Técnico (Software): Implementación de un módulo criptográfico PKI (Public Key Infrastructure). El sistema debe permitir a los usuarios adjuntar sus archivos `.cer`, `.key` y contraseña (estándar SAT/FIEL en México) para firmar actas, dictámenes y transferencias. El backend debe realizar la validación contra las listas de revocación (CRL) u OCSP de la autoridad certificadora, y estampar el sello digital (XMLDSig o firma en PDF) garantizando el no repudio.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe denegar inmediatamente la firma de cualquier documento si el certificado `.cer` de la Firma Electrónica Avanzada está revocado, caducado, o si no corresponde a la llave privada (`.key`) proporcionada, registrando el intento fallido en el log de auditoría.

📌 Artículo / Fracción: Lineamiento Vigésimo Tercero
Mandato Legal: Las dependencias establecerán un programa de seguridad de la información para implementar, operar y monitorear la autenticidad, integridad y preservación, basados en gestión de riesgos.
Requerimiento Técnico (Software): Arquitectura de Seguridad Integral (Infosec). El sistema requerirá encripción de datos en tránsito (TLS 1.2/1.3) y en reposo (AES-256 para los blobs de almacenamiento). Incorporación de un sistema de detección de intrusos (IDS) y un panel de monitoreo de riesgos. Cada archivo almacenado debe tener un Fingerprint (Hash criptográfico) recalculado cíclicamente (Data Scrubbing) para detectar corrupción silente de datos.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe reprobar cualquier intento de acceso sin cifrado de capa de transporte (HTTP vs HTTPS). Adicionalmente, el chequeo cíclico de hashes debe emitir alertas críticas al panel de seguridad si detecta la modificación de un solo bit en el repositorio de documentos.

📌 Artículo / Fracción: Lineamiento Vigésimo Cuarto
Mandato Legal: Conservar los documentos electrónicos cuyo contenido y estructura permitan identificarlos como documentos de archivo que aseguren la identidad e integridad de la información.
Requerimiento Técnico (Software): Arquitectura de datos basada en estándares archivísticos internacionales (ej. encapsulamiento METS/PREMIS). El software no solo almacenará el archivo "crudo", sino un paquete de información donde la estructura interna (relaciones con anexos, hilos de correo electrónico) y el contexto técnico se mantengan inseparables del contenido semántico mediante esquemas XML o JSON fuertemente tipados.
Regla de Negocio / Criterio de Aceptación (QA): Al exportar un expediente electrónico del sistema, éste debe descargarse como un paquete estructurado (ej. ZIP) que contenga tanto los binarios inalterados como un archivo de manifiesto (XML/JSON) que pruebe criptográficamente la integridad y estructura jerárquica de cada elemento.

📌 Artículo / Fracción: Lineamiento Vigésimo Quinto
Mandato Legal: Los órganos internos de control, o instancias de fiscalización, vigilarán el estricto cumplimiento de los presentes Lineamientos.
Requerimiento Técnico (Software): Configuración de un Rol de Acceso (RBAC) denominado `OIC_Auditor`. Este perfil de base de datos contará con permisos globales de solo lectura (`SELECT` grants) sobre todos los repositorios, expedientes (incluso reservados, de acuerdo a la ley de transparencia) y logs de auditoría (Audit Trails) del sistema, abarcando todas las unidades administrativas.
Regla de Negocio / Criterio de Aceptación (QA): Un usuario autenticado con el rol `OIC_Auditor` debe ser capaz de consultar el historial completo de acciones de cualquier administrador, pero el sistema le debe arrojar un error HTTP 403 (Prohibido) si intenta modificar, borrar o insertar cualquier registro en la base de datos.

📌 Artículo / Fracción: Transitorio Séptimo
Mandato Legal: Los dictámenes y actas de baja previos a la publicación de los lineamientos deberán ser conservados en el archivo de concentración por un periodo mínimo de siete años desde su elaboración.
Requerimiento Técnico (Software): Desarrollo de un script ETL (Extract, Transform, Load) para la migración de sistemas legacy. La rutina de importación de datos debe identificar los metadatos históricos: Si el `Tipo_Documento` es Acta o Dictamen, y su `Fecha_Creacion` es anterior a junio de 2015, el sistema calculará e insertará automáticamente la fecha de expiración como `Fecha_Creacion + 7 años`.
Regla de Negocio / Criterio de Aceptación (QA): Tras finalizar la importación inicial de datos históricos, la base de datos no debe poseer ningún registro de acta o dictamen heredado cuya retención programada sea inferior a 7 años a partir de su fecha original de emisión.
