# Ley de Archivos del Estado de Jalisco y sus Municipios

📌 Artículo 1
Mandato Legal: La ley tiene el propósito de adoptar y desarrollar los principios y bases generales para la organización, conservación, disponibilidad, integridad y localización de los archivos en posesión de los sujetos obligados.
Requerimiento Técnico (Software): El núcleo del sistema debe diseñarse sobre una arquitectura de almacenamiento persistente, segura y escalable (ej. bases de datos relacionales combinadas con almacenamiento de objetos en la nube, como S3 o Azure Blob) para garantizar la conservación a largo plazo. Se requiere la implementación de un motor de indexación avanzado (ej. Elasticsearch o Solr) para asegurar la "localización expedita".
Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe permitir la eliminación física directa en base de datos (`HARD DELETE`) de ningún documento cargado, y toda búsqueda por metadatos debe retornar resultados en un máximo de 3 segundos para garantizar el principio de disponibilidad.

📌 Artículo 2, Fracción III
Mandato Legal: Regular el funcionamiento del sistema para permitir la publicación en medios electrónicos de la información relativa a indicadores de gestión y de interés público.
Requerimiento Técnico (Software): El backend debe contar con un módulo de generación de reportes (BI interno) y exponer una API REST o GraphQL pública y segura que permita a los portales de transparencia consumir los indicadores de gestión directamente desde la base de datos archivística.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe permitir definir qué tableros o conjuntos de datos tienen el atributo `is_public=true` para ser consumidos vía API sin requerir autenticación interna, pero protegiendo los endpoints contra ataques de denegación de servicio (Rate Limiting).

📌 Artículo 2, Fracción VI
Mandato Legal: Sentar las bases para el desarrollo y la implementación progresiva de un sistema integral de gestión de documentos electrónicos.
Requerimiento Técnico (Software): El sistema completo (Frontend y Backend) no es un simple repositorio, sino un Sistema de Gestión de Documentos Electrónicos de Archivo (SGDEA). Esto obliga a tener flujos de trabajo (Workflows) integrados para la creación, radicación, trámite, y disposición de documentos nativos digitales.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe permitir la ingesta y gestión de documentos cuyo origen sea 100% digital, sin requerir una versión física escaneada, conservando su estructura electrónica original.

📌 Artículo 3, Fracción I
Mandato Legal: Define el "Archivo de concentración" como el integrado por documentos transferidos cuyo uso y consulta es esporádica hasta su disposición documental.
Requerimiento Técnico (Software): Diseño de una máquina de estados para los expedientes. Debe existir un estado/fase llamado `CONCENTRACION`. A nivel de arquitectura, los expedientes en esta fase pueden migrarse a un nivel de almacenamiento más económico ("Cold Storage") ya que la consulta es esporádica.
Regla de Negocio / Criterio de Aceptación (QA): El sistema solo debe permitir la transición del estado de un expediente a `CONCENTRACION` si este proviene de un "Archivo de trámite" y ha cumplido su ciclo activo.

📌 Artículo 3, Fracción III
Mandato Legal: Define el "Archivo histórico" como el integrado por documentos de conservación permanente y relevancia para la memoria estatal.
Requerimiento Técnico (Software): Estado final de conservación (`HISTORICO`). Los documentos que alcancen este estado deben ser bloqueados contra cualquier tipo de modificación o baja automatizada. Se requieren candados criptográficos (ej. bloqueo de inmutabilidad en el bucket de almacenamiento o WORM - Write Once Read Many).
Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe renderizar ni habilitar botones de edición, borrado o disposición para cualquier expediente cuyo estado sea `HISTORICO`.

📌 Artículo 3, Fracción VII
Mandato Legal: Define la "Baja documental" como la eliminación de aquella documentación cuya vigencia haya prescrito y no posea valores históricos.
Requerimiento Técnico (Software): Creación de un flujo de "Baja Documental" (Soft Delete controlado). El sistema debe requerir firmas electrónicas de autorización y un acta digital generada automáticamente antes de proceder con el purgado físico o lógico de los archivos. 
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe bloquear cualquier intento de baja si el motor de reglas detecta que la vigencia del documento no ha expirado según su Serie Documental, o si está marcado con valor histórico.

📌 Artículo 3, Fracción VIII
Mandato Legal: El "Catálogo de disposición documental" es el registro que identifica los valores documentales, vigencia, plazos de conservación y disposición.
Requerimiento Técnico (Software): Entidad core en la base de datos `CatalogoDisposicionDocumental (CADIDO)`. Esta tabla maestra debe dictar la lógica de negocio temporal. Debe tener campos dinámicos como `años_tramite`, `años_concentracion`, `valor_documental` (Administrativo, Legal, Fiscal, Contable) y `destino_final` (Baja, Histórico).
Regla de Negocio / Criterio de Aceptación (QA): Ningún expediente puede ser creado en el sistema si no está estrictamente vinculado (Foreign Key) a una entrada activa y válida del CADIDO.

📌 Artículo 3, Fracción XII
Mandato Legal: "Cuadro general de clasificación archivística": instrumento que refleja la estructura del archivo con base en las series documentales.
Requerimiento Técnico (Software): Base de datos estructurada jerárquicamente. Debe existir un módulo de administración del `CGCA` que soporte la estructura de árbol anidado: Fondo -> Sección -> Serie -> Subserie. Preferiblemente modelado con patrones como "Nested Sets" o "Adjacency List" para consultas eficientes.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe impedir asignar un documento o expediente a un nivel jerárquico que no sea terminal (ej. no se puede guardar un documento directamente en una "Sección", debe descender hasta la "Serie" o "Subserie").

📌 Artículo 3, Fracción XIII
Mandato Legal: "Datos abiertos": datos digitales en formatos abiertos que son accesibles en línea, usados, reutilizados y redistribuidos.
Requerimiento Técnico (Software): Módulo de exportación y API de Datos Abiertos. El sistema no puede depender exclusivamente de PDFs; debe permitir la descarga de tablas, registros e inventarios archivísticos en formatos parseables y no propietarios (JSON, CSV, XML).
Regla de Negocio / Criterio de Aceptación (QA): La función de exportación del inventario general debe arrojar un archivo estructurado CSV/JSON validado mediante esquemas estándar, sin macros ni formatos bloqueados.

📌 Artículo 3, Fracción XVIII
Mandato Legal: "Expediente": unidad documental compuesta por documentos de archivo, ordenados y relacionados por un mismo asunto.
Requerimiento Técnico (Software): Entidad relacional principal (`Expediente`). Un expediente actúa como un contenedor (carpeta virtual) que tiene una relación uno-a-muchos (`1:N`) con la entidad `Documento`. Debe soportar control de ordenación interna (índice o foliado digital consecutivo).
Regla de Negocio / Criterio de Aceptación (QA): El sistema no debe permitir que un documento se encuentre "huérfano"; todo documento debe pertenecer lógicamente a un Expediente.

📌 Artículo 3, Fracción XX
Mandato Legal: "Firma electrónica avanzada": datos que vinculan a un mensaje y corresponden inequívocamente al firmante para asegurar integridad y autenticidad.
Requerimiento Técnico (Software): Integración con la Infraestructura de Llave Pública (PKI). El backend debe tener una pasarela para procesar archivos `.cer` y `.key` (estándar e.firma del SAT o equivalente estatal), procesando el hash del documento electrónico y generando la cadena original y el sello digital.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe rechazar la firma si el certificado digital se encuentra revocado o caducado, y debe estampar un log de sello de tiempo criptográfico (Timestamping) al momento de firmar.

📌 Artículo 3, Fracción XXVIII
Mandato Legal: "Metadatos": conjunto de datos que describen el contexto, contenido y estructura de los documentos para facilitar su búsqueda.
Requerimiento Técnico (Software): El diseño de la base de datos requiere un esquema flexible (ej. uso de columnas `JSONB` en PostgreSQL) para soportar esquemas de metadatos variables (Dublin Core o estándares del Archivo General de la Nación) vinculados a cada documento y expediente.
Regla de Negocio / Criterio de Aceptación (QA): No se podrá cargar ningún archivo binario al sistema si los campos de metadatos mínimos obligatorios (fecha, creador, asunto, serie documental) están vacíos.

📌 Artículo 3, Fracción XLI
Mandato Legal: "Trazabilidad": cualidad que permite, a través de un sistema automatizado, identificar el acceso y la modificación de documentos electrónicos.
Requerimiento Técnico (Software): Implementación de un motor exhaustivo de "Audit Trails" o "Logs de Auditoría". Se requiere interceptar cada petición en el backend (ej. mediante middlewares) para registrar `user_id`, `timestamp`, `acción` (READ, UPDATE, DELETE, DOWNLOAD), `IP_address` y el `ID` del documento. 
Regla de Negocio / Criterio de Aceptación (QA): El log de trazabilidad debe ser inmutable (Append-only); un administrador de base de datos no debería poder alterar el historial de quién vio o modificó un expediente.

📌 Artículo 4, Fracción V
Mandato Legal: Principio de Integridad: garantizar que los documentos de archivo sean completos y veraces para reflejar con exactitud la información.
Requerimiento Técnico (Software): Cálculo automático de huellas criptográficas. Al momento en que un archivo es subido al sistema, el backend debe generar un Hash (SHA-256) del archivo binario y guardarlo en la base de datos.
Regla de Negocio / Criterio de Aceptación (QA): Si al momento de descargar o consultar el documento, el Hash SHA-256 en tiempo real difiere del almacenado originalmente, el sistema debe emitir una alerta crítica de corrupción o manipulación de datos.

📌 Artículo 4, Fracción VI
Mandato Legal: Principio de Procedencia: conservar el origen de cada fondo documental para distinguirlo de otros y respetar el orden interno.
Requerimiento Técnico (Software): Segregación lógica de datos (Multi-tenancy a nivel de Fondo). El diseño de permisos debe aislar estrictamente los fondos documentales de diferentes instituciones o dependencias.
Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe permitir mezclar expedientes de diferentes "Fondos"; la interfaz y las búsquedas deben encapsularse dentro del origen institucional del usuario logueado.

📌 Artículo 13, Párrafo Tercero
Mandato Legal: Privilegiar generar el soporte electrónico de los expedientes a efectos de facilitar su consulta y garantizar su gratuidad.
Requerimiento Técnico (Software): Módulo de indexación, visualización embebida (visor PDF en el frontend) y empaquetamiento (ej. descarga de expedientes completos en formato `.ZIP` con un archivo índice XML/HTML).
Regla de Negocio / Criterio de Aceptación (QA): La solicitud de consulta electrónica de un expediente debe generarse directamente en el sistema y entregarse al usuario sin disparar flujos de cobro en el sistema transaccional.

📌 Artículo 18
Mandato Legal: Son documentos reservados aquellos que contengan información clasificada y no serán sometidos a disposición documental hasta que finalice el plazo de reserva.
Requerimiento Técnico (Software): Atributo booleano `is_reservado` en la entidad Expediente/Documento. Debe estar ligado a un campo `fecha_fin_reserva`. El Cron Job de disposición documental debe excluir explícitamente estos registros.
Regla de Negocio / Criterio de Aceptación (QA): El motor de disposición documental debe ignorar cualquier expediente cuya bandera `is_reservado` sea `true`, independientemente de que su vigencia en el Cuadro de Clasificación haya vencido.

📌 Artículo 20
Mandato Legal: Formarán parte del sistema institucional, deberán agruparse en expedientes de manera lógica y cronológica.
Requerimiento Técnico (Software): Algoritmo de ordenamiento en la vista del Expediente. El frontend y backend deben forzar que la foliación y visualización de los documentos dentro de un expediente se presenten estrictamente ordenados por el `timestamp` de ingreso/creación.
Regla de Negocio / Criterio de Aceptación (QA): El usuario no debe poder alterar el orden de los documentos dentro de un expediente manualmente; el sistema debe autogestionar el índice cronológico.

📌 Artículo 21, Párrafo Primero y Segundo
Mandato Legal: Integración del Sistema Institucional por un Área Coordinadora, Oficialía de Partes, Archivo de Trámite, Archivo de Concentración y Archivo Histórico.
Requerimiento Técnico (Software): Control de Acceso Basado en Roles (RBAC). El módulo de gestión de usuarios debe contener por defecto los roles: `SUPER_ADMIN_COORDINADOR`, `OFICIALIA_PARTES`, `RESPONSABLE_TRAMITE`, `RESPONSABLE_CONCENTRACION`, `RESPONSABLE_HISTORICO`.
Regla de Negocio / Criterio de Aceptación (QA): Un usuario con el rol `OFICIALIA_PARTES` no puede ejecutar una transferencia secundaria (exclusivo de `RESPONSABLE_CONCENTRACION`), garantizando la segregación de funciones en el software.

📌 Artículo 23
Mandato Legal: Procedimientos para migración progresiva a expedientes electrónicos, preservación a largo plazo y asociación de metadatos mínimos.
Requerimiento Técnico (Software): Módulo de conversión de formatos y metadatos. El sistema debería tener procesos asíncronos en background (ej. Celery/RabbitMQ) para convertir archivos de ofimática (Word, Excel) subidos, a formatos de preservación internacional como PDF/A.
Regla de Negocio / Criterio de Aceptación (QA): Al cerrar un expediente para transferencia, el sistema debe asegurar que todos los documentos anexos tengan su representación visual en PDF/A y un bloque XML con los metadatos asociados.

📌 Artículo 31, Fracciones II y III
Mandato Legal: La oficialía de partes realizará digitalización y llevará el registro en un sistema o base de datos con folio consecutivo, asunto, fecha y hora, medio, y área/receptor.
Requerimiento Técnico (Software): Módulo "Ventanilla de Ingreso / Oficialía". El formulario de alta inicial debe tener campos obligatorios mapeados directamente a la base de datos: `folio` (Autogenerado, único por año), `asunto` (Texto), `fecha_hora_recepcion` (Timestamp automático), `medio_ingreso` (Select/Enum: Físico, Correo, Portal), y `area_receptora_id` (Relación a catálogo de áreas). Se requiere una función para adjuntar el escaneo (archivo binario).
Regla de Negocio / Criterio de Aceptación (QA): El campo `folio` no debe ser editable por el usuario; el backend debe garantizar su secuencialidad estricta y unicidad (previniendo "Race conditions" mediante bloqueos transaccionales en la DB).

📌 Artículo 32, Fracción I
Mandato Legal: El archivo de trámite deberá integrar y organizar los expedientes que cada área o unidad produzca, use y reciba.
Requerimiento Técnico (Software): Módulo de "Archivo de Trámite". El sistema debe vincular la creación de expedientes lógicos estrictamente al identificador del área/departamento (`area_id`) a la que pertenece el usuario creador. 
Regla de Negocio / Criterio de Aceptación (QA): Un usuario autenticado no podrá visualizar, integrar documentos ni modificar expedientes que pertenezcan a un área o departamento distinto al suyo, a menos que exista un permiso de reasignación explícito.

📌 Artículo 32, Fracción II
Mandato Legal: Asegurar la localización, consulta y control de los expedientes mediante elementos de identificación y elaboración de inventarios documentales.
Requerimiento Técnico (Software): El sistema debe poseer un motor generador automático de "Inventarios Documentales de Trámite". A partir de los metadatos de los expedientes activos, debe compilar listados dinámicos y exportables (PDF, Excel, CSV) con los datos mínimos de identificación (folio, título, fechas extremas, serie).
Regla de Negocio / Criterio de Aceptación (QA): El inventario general descargado debe sincronizarse en tiempo real con la base de datos; la cuenta total de registros en el inventario debe coincidir exactamente con el número de expedientes con estado `TRAMITE` del área respectiva.

📌 Artículo 32, Fracción III
Mandato Legal: Resguardar los expedientes y la información clasificada de conformidad con la normativa de transparencia y protección de datos.
Requerimiento Técnico (Software): Implementación de Control de Acceso de Nivel de Registro (Row-Level Security) y cifrado en reposo para anexos binarios. Todo expediente o documento debe tener las banderas `is_reservado` e `is_confidencial`. 
Regla de Negocio / Criterio de Aceptación (QA): Si un expediente tiene la bandera `is_reservado=true` o `is_confidencial=true`, el sistema debe denegar peticiones de lectura del archivo binario (`HTTP 403 Forbidden`) a cualquier usuario que no tenga el rol explícito de `VER_CLASIFICADOS_AREA_X`.

📌 Artículo 32, Fracción VI
Mandato Legal: Realizar las transferencias primarias al archivo de concentración.
Requerimiento Técnico (Software): Creación de un Flujo de Trabajo (Workflow) para "Transferencia Primaria". El sistema debe tener un botón/acción de cambio de estado de `TRAMITE` a `CONCENTRACION`, el cual disparará la autogeneración del Inventario de Transferencia Primaria.
Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará el cambio de estado a `CONCENTRACION` si el usuario no ha completado el proceso de firma digital/aprobación del Inventario de Transferencia Primaria respectivo.

📌 Artículo 32, Fracción VII
Mandato Legal: Organizar los expedientes conforme al cuadro general de clasificación.
Requerimiento Técnico (Software): El formulario de creación o edición de Expediente debe tener un selector jerárquico anidado que consuma el catálogo del Cuadro General de Clasificación Archivística (Fondo -> Sección -> Serie -> Subserie).
Regla de Negocio / Criterio de Aceptación (QA): Es obligatoria la llave foránea (`Foreign Key`); el sistema arrojará un error de validación si se intenta guardar un expediente sin estar vinculado a una Serie Documental o Subserie terminal vigente en el CGCA.

📌 Artículo 33, Fracción II
Mandato Legal: El archivo de concentración debe recibir transferencias primarias y brindar servicios de préstamo y consulta a las unidades o áreas productoras.
Requerimiento Técnico (Software): Módulo de Archivo de Concentración con funcionalidad de "Préstamo Digital". El sistema debe gestionar accesos temporales basados en tiempo (ej. acceso por 72 horas) mediante tokens temporales o asignación temporal de permisos.
Regla de Negocio / Criterio de Aceptación (QA): Un usuario del área productora perderá automáticamente el botón de descarga o visualización del expediente en concentración, exactamente en el instante en que el `timestamp` del préstamo digital expire.

📌 Artículo 33, Fracción III
Mandato Legal: Conservar los expedientes hasta cumplir su vigencia documental de acuerdo con lo establecido en el catálogo de disposición documental.
Requerimiento Técnico (Software): Motor de cálculo de caducidad. El backend debe ejecutar un Job diario (Cron Job) que lea la `fecha_cierre_expediente` y sume los `años_concentracion` estipulados en la tabla `CADIDO` para dictaminar su vigencia.
Regla de Negocio / Criterio de Aceptación (QA): El expediente debe permanecer inalterable y NO aparecerá en las bandejas de "Listos para Disposición" hasta que `CURRENT_DATE >= (fecha_cierre_expediente + años_tramite + años_concentracion)`.

📌 Artículo 33, Fracción VI
Mandato Legal: Ejecutar la baja documental de expedientes que hayan cumplido vigencia documental, plazos de conservación, y no posean valores históricos.
Requerimiento Técnico (Software): Flujo de validación para "Baja Documental". Requiere un cambio de estado controlado hacia `BAJA_APROBADA` y posterior eliminación lógica o destrucción de binarios, vinculada a un Acta de Baja Documental generada por el sistema.
Regla de Negocio / Criterio de Aceptación (QA): El sistema anulará el botón o petición de API para ejecutar la "Baja Documental" si la Serie Documental del expediente tiene marcado `destino_final = HISTORICO` en el CADIDO.

📌 Artículo 33, Fracción VII y XI
Mandato Legal: Identificar y realizar la transferencia secundaria de expedientes con valores históricos que hayan cumplido vigencia hacia el archivo histórico.
Requerimiento Técnico (Software): Bandeja de "Candidatos a Transferencia Secundaria" en el módulo de Concentración. Acción masiva o individual para cambiar el estado de los expedientes a `HISTORICO` y reasignar el `owner_id` o `department_id` a la instancia del Archivo Histórico.
Regla de Negocio / Criterio de Aceptación (QA): Una vez autorizada la transferencia secundaria (estado = `HISTORICO`), el sistema deshabilitará la edición de metadatos o adjunción de nuevos documentos al expediente, quedando como un objeto inmutable de solo lectura.

📌 Artículo 33, Fracción X
Mandato Legal: Publicar dictámenes y actas de baja y transferencia secundaria, y conservarlos en el archivo de concentración por diez años.
Requerimiento Técnico (Software): Repositorio persistente de Actas y Dictámenes asociado al archivo de concentración. Debe incorporar los atributos de fecha de publicación y un retenedor programado.
Regla de Negocio / Criterio de Aceptación (QA): Aunque los expedientes físicos y lógicos amparados en el acta sean eliminados, el registro en base de datos del Acta y el Dictamen NO podrá ser purgado (`HARD DELETE`) del sistema hasta que transcurran 10 años desde su fecha de elaboración.

📌 Artículo 39, Párrafo Primero
Mandato Legal: Los documentos en archivos históricos son de acceso público. Una vez en transferencia secundaria, no podrán clasificarse como reservados o confidenciales.
Requerimiento Técnico (Software): Evento o Trigger en Base de Datos/Backend (Observer). Al confirmarse una Transferencia Secundaria al archivo histórico, el sistema debe hacer un *override* automático a los campos de clasificación de los expedientes y sus documentos.
Regla de Negocio / Criterio de Aceptación (QA): El sistema debe forzar que las banderas `is_reservado` y `is_confidencial` pasen a `FALSE` y hacer público el expediente de manera automática al concluir el proceso de transferencia secundaria.

📌 Artículo 39, Párrafo Segundo
Mandato Legal: No podrá clasificarse como reservada información relacionada con violaciones graves a derechos humanos, delitos de lesa humanidad o corrupción.
Requerimiento Técnico (Software): Formulario de metadatos de expediente con un switch o checkbox tipo `violaciones_ddhh_corrupcion`. La lógica del frontend y backend debe vincular este atributo con el módulo de clasificación de la información.
Regla de Negocio / Criterio de Aceptación (QA): Si un usuario marca el check `violaciones_ddhh_corrupcion = true`, el sistema inhabilitará el formulario de "Índice de Expediente Clasificado" y bloqueará el intento de guardar el expediente con `is_reservado = true`.

📌 Artículo 39, Párrafo Cuarto
Mandato Legal: Documentos con datos personales sensibles con valor histórico conservarán tal carácter en concentración por 70 años antes de ser acceso libre.
Requerimiento Técnico (Software): Algoritmo especializado de retención por confidencialidad para históricos. Si el destino es "Histórico" y existe la bandera de datos sensibles, el motor debe sobreescribir la vigencia general de concentración.
Regla de Negocio / Criterio de Aceptación (QA): El sistema no pondrá un expediente sensible con destino histórico en la bandeja de "Listo para Transferencia Secundaria" hasta que se cumpla estrictamente `CURRENT_DATE >= (fecha_creacion_documento + 70 años)`.

📌 Artículo 40, Párrafo Primero
Mandato Legal: Asegurar que los plazos de conservación no excedan de veinticinco años, salvo aquellos que por su naturaleza requieran más tiempo.
Requerimiento Técnico (Software): Validación en la inserción o actualización de la tabla `CADIDO`. La lógica del negocio debe sumar las columnas `vigencia_tramite` + `vigencia_concentracion` y comprobar contra el tope legal.
Regla de Negocio / Criterio de Aceptación (QA): Al registrar una serie en el CADIDO, el sistema arrojará error de validación si la suma de vigencias > 25 años, obligando al usuario a marcar un check explícito de `excepcion_plazo_legal` para permitir el guardado.

📌 Artículo 40, Párrafo Tercero
Mandato Legal: Los expedientes objeto de solicitudes de acceso a la información se conservarán dos años más a la conclusión de su vigencia documental.
Requerimiento Técnico (Software): Interfaz / Relación con el módulo de Transparencia. El expediente debe contar con un contador o registro `solicitudes_acceso_count`. El cron de vigencias debe verificar esta variable antes de dictaminar la prescripción.
Regla de Negocio / Criterio de Aceptación (QA): Si un expediente recibe una asociación lógica a una solicitud de acceso a la información en la base de datos, el sistema aumentará automáticamente la fecha de su disposición final mediante la regla `+ 2 años`.

📌 Artículo 45
Mandato Legal: La gestión documental electrónica debe contemplar la incorporación, asignación de acceso, seguridad, almacenamiento, uso y trazabilidad de los metadatos.
Requerimiento Técnico (Software): El módulo de subida (Ingestión) de archivos debe ser un entorno atómico. Requiere RBAC (Control de Acceso), guardado en un bucket de almacenamiento seguro (ej. AWS S3 con KMS), y escritura transaccional de metadatos trazables vinculados al archivo.
Regla de Negocio / Criterio de Aceptación (QA): El API rechazará cualquier inserción de archivo digital (`Payload`) si no viene acompañada del respectivo esquema JSON de metadatos estructurales, administrativos y de seguridad requeridos.

📌 Artículo 47, Párrafo Primero
Mandato Legal: Los expedientes electrónicos de series con valor histórico se conservarán en sus formatos originales, así como una copia de su representación gráfica o visual.
Requerimiento Técnico (Software): Componente de procesamiento dual de adjuntos. Cuando se ingeste un archivo original de ofimática (ej. `.docx`, `.xlsx`) para series históricas, el backend debe instanciar una librería de renderizado (ej. LibreOffice/Pandoc vía microservicio) que genere una copia en `.pdf` (representación visual).
Regla de Negocio / Criterio de Aceptación (QA): Al consultar o exportar un documento electrónico con valor histórico, el sistema debe entregar tanto el binario con el formato nativo original como la representación gráfica final en formato de preservación.

📌 Artículo 49, Párrafo Primero
Mandato Legal: Mantener, registrar y controlar los documentos en sus archivos en el orden original en que fueron producidos.
Requerimiento Técnico (Software): Modelado de base de datos para la entidad `Documento` asociada al `Expediente` con una clave de seriación autoincremental (`orden_consecutivo` digital) e inmutable, indexada por `timestamp` de incorporación.
Regla de Negocio / Criterio de Aceptación (QA): El frontend no poseerá opciones de ordenamiento alfabético o personalizado dentro del listado de documentos de un expediente; deberá renderizarse siempre respetando su orden de incorporación digital (Principio de procedencia y orden original).

📌 Artículo 51
Mandato Legal: Certificación de identidad y validez jurídica usando firma electrónica avanzada para expedientes electrónicos.
Requerimiento Técnico (Software): Pasarela o integración de firma electrónica (SDK de e.firma del SAT). Requiere captura de archivos `.cer`, `.key`, contraseña, validación OCSP (estado de revocación) y generación de archivo XML con sellos digitales incrustados.
Regla de Negocio / Criterio de Aceptación (QA): Ningún documento digital autogenerado por el sistema tendrá validez jurídica o pasará a estado "Firmado" si no retorna un sello criptográfico válido expedido y verificado contra los certificados oficiales de Infraestructura de Llave Pública.

📌 Artículo 53
Mandato Legal: Incorporar medidas de seguridad informática que garanticen la integridad y disponibilidad de expedientes electrónicos.
Requerimiento Técnico (Software): Implementación de Firewall de Aplicaciones Web (WAF), Cifrado TLS 1.2+ en capa de transporte y encriptación de datos sensibles a nivel de disco (TDE) o columna (AES-256). Alta disponibilidad de servidores (Load balancing).
Regla de Negocio / Criterio de Aceptación (QA): Las pruebas automatizadas de seguridad (SAST/DAST) no deben arrojar vulnerabilidades del top 10 de OWASP y todo tráfico de datos debe ser rechazado si no ingresa bajo protocolo `HTTPS`.

📌 Artículo 54
Mandato Legal: Establecer condiciones de uso concretas, controles de seguridad, privacidad, conocimiento de ubicación de servidores e interoperabilidad en servicios de nube.
Requerimiento Técnico (Software): Arquitectura de Nube Privada Virtual (VPC). API REST/SOAP robusta para interoperabilidad (API Gateway). Diseño georreferenciado de los clústeres de base de datos.
Regla de Negocio / Criterio de Aceptación (QA): El software debe ser desplegado en centros de datos cuya región garantice la soberanía de los datos, y los endpoints de interoperabilidad deben requerir tokens de acceso OAuth 2.0 / JWT auditados.

📌 Artículo 57, Fracción I
Mandato Legal: Elaboración de fichas técnicas de valoración de series que conforman el catálogo de disposición documental.
Requerimiento Técnico (Software): Formulario dinámico maestro para "Fichas Técnicas de Valoración Documental". Debe incluir campos de recolección de contexto legal, valores (Administrativo, Legal, Fiscal), vigencias y destino, con flujo de revisión y aprobación.
Regla de Negocio / Criterio de Aceptación (QA): El Catálogo de Disposición Documental (CADIDO) no podrá ser puesto en operación o asignado a expedientes en el sistema hasta que todas sus Fichas Técnicas relacionadas tengan estado `APROBADO_GRUPO_INTERDISCIPLINARIO`.

📌 Artículo 57, Párrafo Final
Mandato Legal: Remitir y publicar la información de bajas, el catálogo de disposición documental y actas de valoración el primer día hábil del siguiente año.
Requerimiento Técnico (Software): Automatización (Job programado). Empaquetamiento automático de los catálogos y actas validadas, generándolos en formato PDF y Datos Abiertos (JSON/CSV) y liberándolos al módulo de Portal Público.
Regla de Negocio / Criterio de Aceptación (QA): El sistema cambiará el flag de `visibilidad = publica` exactamente el primer día hábil del año estipulado para todas las actas de valoración cerradas en el ciclo anterior, dejándolas disponibles a través de una URL externa.

📌 Artículo 61, Párrafo Primero
Mandato Legal: Asegurar que los plazos de conservación hayan prescrito y que la documentación no esté clasificada como reservada o confidencial al promover una baja documental o transferencia secundaria.
Requerimiento Técnico (Software): El motor de reglas de negocio del backend debe interceptar cualquier petición (API request) para ejecutar una "Baja" o "Transferencia Secundaria". Debe consultar la tabla de `Expedientes` cruzada con `CADIDO` y evaluar tres condiciones: 1) `fecha_caducidad <= CURRENT_DATE`, 2) `is_reservado == false`, y 3) `is_confidencial == false`.
Regla de Negocio / Criterio de Aceptación (QA): La interfaz de usuario (UI) debe mantener deshabilitado (grisado) el botón de acción de disposición documental, y el backend retornará un error `422 Unprocessable Entity`, si el expediente aún tiene vigencia o posee alguna bandera activa de clasificación de seguridad.

📌 Artículo 61, Párrafo Tercero
Mandato Legal: En caso de liquidaciones, fusiones, escisiones y extinciones de entidades, los archivos correspondientes deberán preservarse por un lapso de quince años a partir de la liquidación.
Requerimiento Técnico (Software): Función de sobreescritura de retención (Retention Override). En el módulo de administración de "Dependencias/Áreas", debe existir una acción para cambiar el estado de un área a `LIQUIDADA`. Esto disparará un "Job" asíncrono que recorrerá todos los expedientes activos de dicha área, cancelando su vigencia original del CADIDO y estableciendo un "Hold" legal de `fecha_liquidacion + 15 años`.
Regla de Negocio / Criterio de Aceptación (QA): Ningún expediente perteneciente a un área marcada como `LIQUIDADA` podrá ser eliminado física o lógicamente por el sistema antes de que se cumplan exactamente 15 años desde la fecha registrada de liquidación.

📌 Artículo 63, Párrafo Segundo
Mandato Legal: La ficha técnica de valoración documental deberá contener al menos la descripción de los datos de identificación, el contexto, contenido, valoración, condiciones de acceso, ubicación y responsable de la custodia.
Requerimiento Técnico (Software): Diseño del esquema de la tabla `FichasTecnicasValoracion`. La base de datos debe exigir (constraints `NOT NULL`) las columnas: `datos_identificacion` (Texto), `contexto` (Texto/JSON), `contenido` (Texto), `valoracion_tipo` (Enum: Admin, Legal, Fiscal, Histórico), `condiciones_acceso` (Enum: Público, Restringido), `ubicacion_fisica_digital` (Texto) y `responsable_custodia_id` (Llave foránea a la tabla de usuarios/roles).
Regla de Negocio / Criterio de Aceptación (QA): El formulario de creación de una Serie Documental no permitirá el guardado (Submit) si la Ficha Técnica de Valoración anexa tiene alguno de estos campos obligatorios vacíos.

📌 Artículo 65, Párrafo Primero
Mandato Legal: Publicar en el portal electrónico con vínculo al de transparencia los expedientes de baja y transferencia, conservándolos en concentración por un periodo mínimo de diez años.
Requerimiento Técnico (Software): Módulo de sincronización con Portal de Transparencia. Cuando se aprueba un acta de baja o transferencia, el sistema generará un payload en formato JSON/XML y lo enviará vía API al portal público. A nivel base de datos, el registro lógico de los expedientes dados de baja y sus actas recibirán un flag `is_disposed=true`, pero conservarán su metadata.
Regla de Negocio / Criterio de Aceptación (QA): Aunque un expediente haya sufrido "Baja Documental" (borrado de binarios PDF/DOCX), sus metadatos descriptivos y su asociación al Acta de Baja serán inmutables y consultables internamente durante 10 años exactos antes del purgado total (`HARD DELETE`).

📌 Artículo 66
Mandato Legal: Al transferir documentos al archivo histórico, se deberá informar a dicho archivo en un plazo de cuarenta y cinco días naturales posteriores a la transferencia secundaria.
Requerimiento Técnico (Software): Sistema de notificaciones y SLAs (Service Level Agreements) integrados en el flujo de trabajo. Al cambiar un lote de expedientes al estado `TRANSFERENCIA_SECUNDARIA_COMPLETADA`, el sistema instanciará un contador regresivo. Disparará notificaciones automatizadas (in-app y por email) al rol `DIRECTOR_ARCHIVO_HISTORICO`.
Regla de Negocio / Criterio de Aceptación (QA): El sistema generará una alerta de "Incumplimiento Normativo" (marcada en rojo en el dashboard gerencial) si el acuse de recibo digital en el sistema no es firmado por el Archivo Histórico antes de que transcurran 45 días naturales desde el envío lógico.

📌 Artículo 67, Fracciones I y II
Mandato Legal: Establecer un programa de seguridad de la información, implementar políticas de control de acceso, administración de operaciones y continuidad de la operación.
Requerimiento Técnico (Software): Arquitectura de Seguridad y Alta Disponibilidad (HA). El backend debe implementar "Identity and Access Management" (IAM) estricto: autenticación multifactor (MFA), rotación forzada de contraseñas, caducidad de sesión por inactividad (Timeout), copias de seguridad (Backups) automatizadas incrementales diarias y completas semanales, y un plan de recuperación ante desastres (DRP) en un clúster secundario.
Regla de Negocio / Criterio de Aceptación (QA): Tras 15 minutos de inactividad, el sistema debe destruir el token JWT de sesión del usuario, forzando un re-ingreso, y no debe existir ninguna ruta de API o documento que sea accesible sin un token portador (Bearer Token) válido.

📌 Artículo 111
Mandato Legal: Los expedientes en archivos de concentración solicitados para transparencia se enviarán transitoriamente al archivo de trámite que los generó para realizar la consulta.
Requerimiento Técnico (Software): Flujo inverso de "Préstamo Digital por Transparencia". En lugar de regresar físicamente el papel, el sistema habilitará un permiso temporal (`GRANT SELECT`) al `RESPONSABLE_TRAMITE` sobre el `id_expediente` que ya se encuentra en el esquema o estado de `CONCENTRACION`, enlazando este permiso al folio de la solicitud de transparencia.
Regla de Negocio / Criterio de Aceptación (QA): Al ejecutar este préstamo, el usuario de Trámite solo tendrá permisos de lectura y descarga (Read-Only), bloqueando estrictamente cualquier intento de añadir, eliminar o modificar documentos de un expediente que ya fue cerrado y transferido a Concentración.

📌 Artículo 113, Párrafo Primero
Mandato Legal: El servidor público que concluya su cargo deberá garantizar la entrega de los archivos a quien lo sustituya, organizados y descritos mediante instrumentos de control.
Requerimiento Técnico (Software): Módulo de "Entrega-Recepción Institucional". El sistema debe tener una función de reasignación masiva de propiedad de registros (`Bulk Ownership Transfer`). Permitirá al Administrador del Sistema mapear el `user_id` de salida con el `user_id` de entrada y trasladar todos los expedientes en fase de trámite a la bandeja del nuevo usuario, generando un Acta Digital de Entrega en PDF con el inventario completo.
Regla de Negocio / Criterio de Aceptación (QA): El sistema no permitirá dar de baja o inhabilitar la cuenta de un usuario (`is_active = false`) si este aún figura como propietario actual (Owner) de uno o más expedientes en estado de Trámite sin haber ejecutado la transferencia a su sucesor.

📌 Artículo 114, Fracción III
Mandato Legal: Integrar desde el inicio los documentos en expedientes.
Requerimiento Técnico (Software): Arquitectura de relaciones estrictas (Constraint `NOT NULL`). La tabla base `Documentos` debe tener una llave foránea `expediente_id` obligatoria. No puede existir el concepto de "documentos sueltos" o "bandejas de entrada sin clasificar" que almacenen binarios de forma permanente.
Regla de Negocio / Criterio de Aceptación (QA): Cualquier intento (vía Interfaz o API) de cargar un documento digital (PDF, Word, etc.) sin seleccionar previamente o crear un Expediente contenedor válido en el que será alojado, será rechazado inmediatamente por la validación del sistema.

📌 Artículo 114, Fracción VI
Mandato Legal: Dotar a los documentos de elementos de identificación necesarios para asegurar que mantengan su procedencia y orden original.
Requerimiento Técnico (Software): Generación de Hash y Estampado de Tiempo (Time-Stamping). Cada documento ingresado al sistema será inyectado con un bloque de metadatos oculto (EXIF/XMP o en Base de Datos) que registre: `id_productor`, `id_departamento_origen`, `timestamp_creacion_exacto` con precisión de milisegundos, y un folio secuencial autonumérico intransferible.
Regla de Negocio / Criterio de Aceptación (QA): El campo de "Folio de Orden" de un documento dentro de su expediente será autogenerado por el sistema y de solo lectura (`Read-Only`); ningún usuario, ni siquiera el administrador, podrá alterar el número de orden o la fecha de procedencia para falsear el orden de los documentos.

📌 Artículo 116
Mandato Legal: Contar, mantener actualizados y disponibles los instrumentos de control: Cuadro general de clasificación, Catálogo de disposición, e Inventarios documentales.
Requerimiento Técnico (Software): Panel de Administración de Instrumentos Archivísticos. El sistema debe estructurarse en torno a estos tres módulos "Core". El CGCA (Cuadro) será la estructura de árbol/carpetas raíz. El CADIDO (Catálogo) alimentará las reglas de retención temporal. Los Inventarios serán las vistas materializadas (Querys) de la metadata viva de los expedientes en tiempo real.
Regla de Negocio / Criterio de Aceptación (QA): Si el Cuadro General de Clasificación Archivística (CGCA) no ha sido parametrizado y publicado en la base de datos, el sistema deshabilitará globalmente el botón de "Nuevo Expediente" para todos los usuarios.

📌 Artículo 117
Mandato Legal: Contar y poner a disposición del público la Guía de Archivo Documental y el Índice de Expedientes Clasificados como Reservados.
Requerimiento Técnico (Software): Generador de Reportes Dinámicos. El backend debe compilar la "Guía de Archivo Documental" extrayendo la estructura del CGCA + descripciones de series. Para el Índice, el motor de base de datos ejecutará un `SELECT` de todos los expedientes donde `is_reservado == true`, omitiendo los binarios y datos sensibles, exponiendo solo: Folio, Fecha de clasificación, Periodo de reserva y Fundamento legal.
Regla de Negocio / Criterio de Aceptación (QA): El reporte generado como "Índice de Expedientes Clasificados" debe enmascarar u omitir automáticamente el nombre/título del expediente si este campo ha sido marcado con el atributo de contener datos sensibles desde su creación, exportando únicamente los metadatos permitidos.

📌 Artículo 121
Mandato Legal: Si un área se fusiona, extingue o cambia de adscripción, trasladar los documentos al archivo correspondiente. En ningún caso la entidad receptora podrá modificar los instrumentos de control históricos.
Requerimiento Técnico (Software): Herramienta de Refactorización Organizacional (Merges/Migrations). Debe permitir mapear un `departamento_origen` hacia un `departamento_destino`. Al hacerlo, los expedientes históricos y cerrados mantendrán la firma del CGCA orgánico anterior (Principio de procedencia inmutable), pero el acceso de lectura y trámite se hereda al nuevo departamento.
Regla de Negocio / Criterio de Aceptación (QA): El sistema prohibirá la alteración, borrado o modificación del fondo y sección originales asignados a un expediente histórico, incluso si el departamento que lo creó ha sido eliminado o absorbido por otra área del organigrama.

📌 Artículo 124, Fracciones I y II
Mandato Legal: Es falta no grave impedir la consulta justificada, u omitir publicar el catálogo, dictámenes y actas de baja en portales electrónicos (salvo que sea deliberado, lo cual es penal).
Requerimiento Técnico (Software): Auditoría de Denegaciones de Acceso y Publicación. El log de auditoría (Trazabilidad) debe registrar todo evento de error `HTTP 403 Forbidden` (Intentos de lectura denegados) para revisar si los bloqueos de consulta son sistémicos o provocados por alteraciones de permisos manuales. Asimismo, el Job de publicación de Datos Abiertos generará un `Log de Éxito de Sincronización`.
Regla de Negocio / Criterio de Aceptación (QA): Si el Job anual programado para publicar el CADIDO y Actas al portal electrónico falla (por caída de red, error de API), el sistema disparará inmediatamente alertas críticas a nivel base de datos hacia el Administrador y el Órgano Interno de Control detallando la omisión técnica.

📌 Artículo 133, Fracciones I, II y III
Mandato Legal: Las auditorías archivísticas evalúan el nivel estructural (roles, procesos), documental (instrumentos actualizados) y normativo (cumplimiento de control).
Requerimiento Técnico (Software): Dashboard de "Auditoría Continua y Cumplimiento" exclusivo para el Órgano Interno de Control (`ROL_AUDITOR_OIC`). Este panel no permite modificar documentos, pero provee estadísticas en tiempo real: Expedientes sin clasificar, expedientes vencidos sin baja ejecutada, porcentaje de metadatos completos, y logs completos de cambios en el CADIDO y el CGCA.
Regla de Negocio / Criterio de Aceptación (QA): El rol `AUDITOR_OIC` debe tener permisos globales de lectura de "Solo Metadatos" e "Informes" sobre todas las áreas del sistema saltándose el Multi-tenancy, pero el sistema le denegará la visualización de los archivos binarios (PDFs) adjuntos a expedientes confidenciales o reservados sin una autorización explícita y motivada ingresada en el sistema.
