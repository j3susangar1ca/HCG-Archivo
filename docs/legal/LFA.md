# Ley Federal de Archivos

📌 **Artículo 4, Fracción IX**
**Mandato Legal:** Definición de "Baja documental" como la eliminación de documentación que haya prescrito en sus valores y que no contenga valores históricos.
**Requerimiento Técnico (Software):** El sistema debe contar con un motor de reglas (Rule Engine) acoplado a la tabla maestra del Catálogo de Disposición Documental. Debe inhabilitar el borrado manual directo (botón "eliminar") y automatizar un flujo de trabajo (workflow) para ejecutar un "Soft Delete" o "Secure Erase" criptográfico de los expedientes físicos y electrónicos, únicamente cuando el contador de tiempo programado alcance cero.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir la eliminación de ningún registro o documento si su fecha de vigencia no ha expirado matemáticamente. Aun expirado, la baja no se ejecutará en la base de datos sin registrar una firma electrónica y un flujo de autorización aprobado por el titular.

📌 **Artículo 4, Fracción X**
**Mandato Legal:** Creación del Catálogo de disposición documental (CADIDO) que establece valores documentales, plazos de conservación, vigencia, clasificación (reserva/confidencialidad) y destino final.
**Requerimiento Técnico (Software):** Diseño de una tabla de base de datos relacional jerárquica (ej. `catalogo_disposicion`) que actúe como "Master Data". Requerirá columnas paramétricas obligatorias: `id_serie`, `valor_documental` (enum), `plazo_tramite_anios` (int), `plazo_concentracion_anios` (int), `clasificacion_default` (público, reservado, confidencial) y `destino_final` (baja, histórico).
**Regla de Negocio / Criterio de Aceptación (QA):** Al instanciar un nuevo Expediente en el sistema, este debe heredar automática e irrevocablemente los plazos de conservación, reglas de privacidad y el destino final dictados por la serie documental elegida en el CADIDO.

📌 **Artículo 4, Fracción XXIX**
**Mandato Legal:** Uso de Metadatos para describir el contexto, contenido y estructura de los documentos, facilitando su búsqueda y administración a través del tiempo.
**Requerimiento Técnico (Software):** El backend debe soportar un esquema de atributos dinámicos (preferiblemente basado en estándares archivísticos como Dublin Core o ISAD-G). Se deberá utilizar un diseño de base de datos EAV (Entity-Attribute-Value) o columnas tipo `JSONB` que se acoplen obligatoriamente al archivo binario (blob/S3) cargado.
**Regla de Negocio / Criterio de Aceptación (QA):** El endpoint de carga (upload API) fallará devolviendo un error (HTTP 400) si el usuario intenta subir o registrar un documento electrónico sin completar el set de metadatos mínimos exigidos por el esquema.

📌 **Artículo 5, Fracción II**
**Mandato Legal:** Principio de Procedencia: Conservar el orden original de cada fondo documental en el desarrollo de la actividad institucional.
**Requerimiento Técnico (Software):** El modelo de datos debe forzar que cada expediente o documento esté atado mediante "Foreign Keys" (FK) a la Unidad Administrativa originadora en el organigrama del sistema.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema impedirá (restringirá a nivel de backend) cualquier acción, traslado o actualización que rompa o mutile la trazabilidad de la Unidad Administrativa original que produjo el documento. La ruta del "Fondo" es inmutable.

📌 **Artículo 5, Fracción III**
**Mandato Legal:** Principio de Integridad: Garantizar que los documentos sean completos y veraces sin alteraciones físicas o informáticas.
**Requerimiento Técnico (Software):** Implementación de funciones hash de criptografía. Al momento de generar, cargar o digitalizar un documento electrónico, el backend debe calcular un Hash (ej. SHA-256 o SHA-512) del archivo original y guardarlo en la tabla de metadatos. Se recomienda infraestructura de almacenamiento inmutable (WORM: Write Once Read Many).
**Regla de Negocio / Criterio de Aceptación (QA):** Al descargar, transferir o visualizar un documento, el sistema debe recalcular y verificar el hash en tiempo real; si el hash actual no coincide con el hash original, el sistema lanzará una alerta roja de seguridad (Data Tampering) y bloqueará el archivo.

📌 **Artículo 5, Fracción IV**
**Mandato Legal:** Principio de Disponibilidad: Adoptar medidas pertinentes para la localización expedita de los documentos.
**Requerimiento Técnico (Software):** Integración en el backend de un motor de búsqueda de texto completo y de alto rendimiento (Full-Text Search Engine, ej. Elasticsearch o Apache Solr). El motor debe indexar los metadatos y aplicar Reconocimiento Óptico de Caracteres (OCR) a los PDFs cargados para indexar su contenido interno.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe procesar búsquedas por palabra clave, folio o metadato en toda la base de datos documental en menos de 2 segundos de tiempo de respuesta (P95 < 2s), respetando rigurosamente los permisos de acceso del usuario solicitante.

📌 **Artículo 6, Fracción III**
**Mandato Legal:** Regular la publicación en medios electrónicos de la información relativa a indicadores de gestión y ejercicio de recursos con alto valor social.
**Requerimiento Técnico (Software):** Desarrollo de una API REST/GraphQL de solo lectura y un Frontend público (Portal Ciudadano / Open Data Dashboard) para exponer automáticamente la documentación parametrizada como pública.
**Regla de Negocio / Criterio de Aceptación (QA):** El microservicio encargado de publicar la información electrónica en la web pública no debe poseer credenciales de base de datos con permisos para consultar o leer las tablas y/o blobs de documentos marcados como "Reservados" o "Confidenciales".

📌 **Artículo 7**
**Mandato Legal:** Prohibición estricta de que los servidores públicos sustraigan documentos de archivo al concluir su empleo, cargo o comisión.
**Requerimiento Técnico (Software):** Módulo robusto de Gestión de Identidades y Accesos (IAM). El sistema debe integrar un webhook con Recursos Humanos (o un proveedor de identidades como Active Directory/LDAP) que intercepte automáticamente el evento de baja de un empleado. Además, requiere un módulo de prevención de pérdida de datos (DLP - Data Loss Prevention) para detectar descargas masivas inusuales.
**Regla de Negocio / Criterio de Aceptación (QA):** Tan pronto la cuenta del servidor público se clasifique como "en proceso de baja", el sistema revocará inmediatamente los permisos de descarga, inhabilitará el botón de "exportar", y disparará una alerta al administrador si la cuenta intentó exceder un límite paramétrico de descargas en sus últimas 72 horas operativas.

📌 **Artículo 12, Fracción III**
**Mandato Legal:** Elaborar en coordinación con las áreas el Cuadro General de Clasificación Archivística (CGCA), el catálogo y el inventario general.
**Requerimiento Técnico (Software):** Módulo de interfaz gráfica exclusiva para usuarios con el Rol "Coordinador de Archivos". Debe proveer vistas de árbol interactivas (Tree-view) para ensamblar el CGCA (Fondo > Sección > Serie) y paneles CRUD (Create, Read, Update, Delete) para actualizar dichos instrumentos de control sin tocar código.
**Regla de Negocio / Criterio de Aceptación (QA):** Solo los usuarios autenticados con los privilegios de "Área Coordinadora" pueden publicar nuevas versiones de un CGCA o CADIDO. Una vez que una versión es publicada y entra en vigor, no se puede alterar ni borrar para proteger la integridad relacional de los expedientes históricos existentes.

📌 **Artículo 14, Fracción I**
**Mandato Legal:** Integrar los expedientes de archivo (en Archivo de Trámite).
**Requerimiento Técnico (Software):** Creación del modelo relacional `Expediente` que fungirá como la estructura agrupadora superior (la carpeta virtual principal) de múltiples registros de `Documento_Archivo`. La interfaz de usuario debe permitir un ensamblado lógico progresivo.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema impedirá absolutamente que un documento digital flote de forma independiente o "huérfana". Todo nuevo documento debe, por validación de base de datos, insertarse y vincularse forzosamente a un ID de Expediente previamente clasificado.

📌 **Artículo 14, Fracción II**
**Mandato Legal:** Conservar documentación que se encuentre activa y aquélla clasificada como reservada, asegurando su naturaleza mientras conserve el carácter.
**Requerimiento Técnico (Software):** Implementación de "Row-Level Security" (RLS) en el motor de base de datos y un sistema ABAC (Control de Acceso Basado en Atributos). Las tablas de metadatos deben incluir el flag booleano o enum `estado_clasificacion` (Público, Reservado, Confidencial).
**Regla de Negocio / Criterio de Aceptación (QA):** Cualquier API request que intente recuperar un expediente marcado como "Reservado" deberá ser bloqueada (HTTP 403 Forbidden) para cualquier usuario que no posea un token o permiso específico directo y justificado para ese expediente en cuestión, dejando rastro de negación en el log.

📌 **Artículo 15, Fracción I**
**Mandato Legal:** Conservar precautoriamente la documentación semiactiva (en Archivo de Concentración) hasta cumplir su vigencia documental.
**Requerimiento Técnico (Software):** Desarrollo de un servicio en background (CRON Job o Worker asíncrono) que procese y barra diariamente la base de datos comparando el timestamp de `fecha_ingreso_concentracion` + el `plazo_concentracion` establecido heredado del catálogo.
**Regla de Negocio / Criterio de Aceptación (QA):** A las 00:00 horas del día exacto en el que venza matemáticamente la vigencia de un expediente, el sistema debe etiquetar su estado automatizadamente como "Vencido - Listo para Destino Final", bloqueando adiciones a dicho expediente y enviando una notificación pull a la bandeja del Administrador.

📌 **Artículo 18, Fracción I**
**Mandato Legal:** El sistema institucional incluirá el proceso de registro de entrada y salida de correspondencia.
**Requerimiento Técnico (Software):** Un módulo específico de Oficialía de Partes o "Ventanilla Digital". Debe capturar el documento, generar un Folio Inalterable Autoincremental, registrar fecha/hora exactas mediante NTP (Network Time Protocol) del servidor, y almacenar un comprobante de remisión digitalizado (acuse).
**Regla de Negocio / Criterio de Aceptación (QA):** Por ninguna vía (ni gráfica ni por API) el sistema permitirá la edición manual, alteración retroactiva o falsificación de la fecha y hora de registro de entrada de un documento. 

📌 **Artículo 18, Fracción II**
**Mandato Legal:** Identificación de documentos de archivo.
**Requerimiento Técnico (Software):** Un algoritmo interno para generar códigos de identificación topográfica estructurados. El motor concatenará claves de Fondo + Sección + Serie + Año + Número Consecutivo, plasmando este identificador visualmente mediante un código de barras o QR inyectado en las portadas de los expedientes físicos mediante una vista de impresión.
**Regla de Negocio / Criterio de Aceptación (QA):** La base de datos arrojará una restricción (Unique Constraint Violation) y abortará la transacción si el sistema, debido a concurrencia o error humano, intenta asignar un código alfanumérico identificador que ya existe registrado en el ecosistema documental.

📌 **Artículo 18, Fracción III**
**Mandato Legal:** Uso y seguimiento de los documentos (Trazabilidad).
**Requerimiento Técnico (Software):** Implementación de una bitácora o log de auditoría (Audit Trail) de escritura intensiva acoplada a cada documento y expediente (ej. base de datos temporal especializada). Deberá capturar obligatoriamente: Id_Usuario, Acción (READ, CREATE, UPDATE, DELETE, DOWNLOAD, TRANSFER), Id_Documento, Dirección IP del solicitante, y Timestamp.
**Regla de Negocio / Criterio de Aceptación (QA):** Toda acción ejecutada sobre el software debe escribir primero en la bitácora de auditoría. Si por alguna interrupción de base de datos la bitácora de auditoría falla, la acción principal del usuario debe denegarse (Rollback de la transacción) garantizando "Trazabilidad Cero Pérdidas".

📌 **Artículo 18, Fracción XI**
**Mandato Legal:** Auditoría de archivos (como componente del sistema).
**Requerimiento Técnico (Software):** Diseño de un módulo analítico tipo "Dashboard de Auditoría y Cumplimiento" para los órganos de contraloría. Debe consolidar reportes de accesos anómalos, intentos de borrado interceptados, expedientes con vigencia violada, e índices de autenticidad criptográfica.
**Regla de Negocio / Criterio de Aceptación (QA):** Las cuentas de sistema asignadas a los roles de Auditoría tendrán, de manera nativa y por arquitectura de seguridad de base de datos, perfiles de "Solo Lectura" (Read-Only) para garantizar la imposibilidad técnica de que un auditor contamine o altere los registros a evaluar.

📌 **Artículo 19, Fracciones I a IV**
**Mandato Legal:** Los sujetos obligados deben elaborar instrumentos de control y consulta archivística, los cuales incluyen el cuadro general de clasificación archivística, el catálogo de disposición documental, los inventarios documentales (general, transferencia y baja) y la guía simple de archivos.
**Requerimiento Técnico (Software):** Desarrollo de módulos CRUD (Create, Read, Update, Delete) en el panel de administración central para la gestión de "Instrumentos de Control". Se deben diseñar tablas relacionales maestras (`cuadro_general`, `catalogo_disposicion`, `inventario`, `guia_simple`) que dictarán la arquitectura de la información de todo el software.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema bloqueará la captura o ingesta de cualquier documento o expediente si el usuario "Administrador de Archivo" no ha parametrizado y publicado previamente el Cuadro General de Clasificación y el Catálogo de Disposición Documental en la base de datos.

📌 **Artículo 20, Párrafo Primero y Segundo**
**Mandato Legal:** Instrumentar sistemas automatizados para la gestión documental electrónica que permitan registrar procesos de archivo, así como contar con funcionalidad de preservación a largo plazo.
**Requerimiento Técnico (Software):** Arquitectura Core de Sistema de Gestión de Documentos Electrónicos de Archivo (SGDEA). El backend debe contar con un microservicio especializado en "Digital Preservation" integrado con infraestructura de almacenamiento inmutable (WORM - Write Once Read Many o ej. AWS S3 Object Lock en modo Compliance) para garantizar que los expedientes históricos no sufran degradación de bits ni alteraciones.
**Regla de Negocio / Criterio de Aceptación (QA):** Los documentos digitales cuyo ciclo vital los asigne a "Preservación a largo plazo (Archivo Histórico)" no podrán ser modificados, sobrescritos ni eliminados bajo ninguna circunstancia, ni siquiera por un usuario con rol de Administrador de Base de Datos (DBA).

📌 **Artículo 21, Fracciones I y II**
**Mandato Legal:** Aplicar invariablemente a los documentos electrónicos los mismos instrumentos archivísticos que a los tradicionales y mantener los metadatos creados para el sistema.
**Requerimiento Técnico (Software):** Diseño de un modelo de datos donde la entidad `Documento_Electronico` posea una relación obligatoria de "1 a 1" con un objeto JSON de `Metadatos_Descriptivos`. Al exportar un archivo electrónico del sistema, el backend debe ser capaz de empaquetarlo incrustando los metadatos en el formato (ej. XMP en PDFs) o generando un paquete de información (SIP/AIP bajo estándar OAIS).
**Regla de Negocio / Criterio de Aceptación (QA):** Al visualizar o descargar un documento electrónico desde la interfaz de usuario, el sistema debe desplegar u ofrecer un archivo adjunto que contenga todo el histórico inalterado de metadatos y plazos de conservación heredados de la versión física original.

📌 **Artículo 21, Fracciones III y IV**
**Mandato Legal:** Garantizar la autenticidad, seguridad, integridad y registrar actualizaciones, migraciones, respaldos o cualquier proceso tecnológico que afecte a los documentos electrónicos.
**Requerimiento Técnico (Software):** Implementación de una infraestructura de Sellos de Tiempo (Time Stamping Authority) y Firmas Electrónicas Avanzadas (PKI). Además, se requiere una bitácora técnica profunda (System Audit Log) que capture eventos automatizados del servidor como rutinas de backup, migraciones de base de datos o rotación de almacenamiento.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema fallará e interrumpirá cualquier script automatizado de migración de servidores o almacenamiento si no logra generar un log criptográfico que certifique que el hash (SHA-256) del documento electrónico es idéntico antes y después de la migración.

📌 **Artículo 22**
**Mandato Legal:** Las dependencias deben notificar anualmente (a más tardar el 15 de abril) el listado de documentos desclasificados que hayan sido objeto de reserva el año previo.
**Requerimiento Técnico (Software):** Módulo de Reporteo Automatizado con un servicio de trabajos programados (CRON Job/Task Scheduler). El servicio consultará todos los registros donde el evento `estado_clasificacion` cambió de "Reservado" a "Público" en el rango del año fiscal anterior (`WHERE fecha_desclasificacion BETWEEN 'YYYY-01-01' AND 'YYYY-12-31'`).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe generar un reporte tabular inalterable de la desclasificación documental y disparar una alerta de "Recordatorio de Notificación Legal" a la bandeja del Área Coordinadora de Archivos cada 1 de abril.

📌 **Artículo 23**
**Mandato Legal:** Los servidores públicos que se separen de su cargo deben entregar a quienes los sustituyan los archivos organizados e instrumentos de consulta y control archivístico bajo su custodia.
**Requerimiento Técnico (Software):** Módulo de Entrega-Recepción Institucional acoplado a la Gestión de Identidades (IAM). Se requiere una función de base de datos para la transferencia masiva (Bulk Reassignment) que traslade la custodia sistémica (ownership) de todos los expedientes de un ID de usuario saliente a un ID de usuario entrante.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema prohibirá la baja lógica y definitiva de la cuenta de un servidor público titular (bloqueando la acción en el backend) hasta que se ejecute y confirme mediante firma electrónica el protocolo de transferencia de custodia hacia su sucesor.

📌 **Artículo 24**
**Mandato Legal:** En caso de extinción, fusión o cambio de adscripción de una unidad administrativa, sus documentos e instrumentos archivísticos deben ser trasladados a la nueva dependencia que corresponda.
**Requerimiento Técnico (Software):** Funcionalidad de "Refactorización de Organigrama" a nivel de base de datos (Admin Dashboard). Debe permitir hacer "Merge" (fusión) o re-mapeo de "Foreign Keys" (Claves Foráneas) de fondos documentales completos desde una Unidad Productora `A` hacia una Unidad Productora `B`.
**Regla de Negocio / Criterio de Aceptación (QA):** Al ejecutar la herramienta de extinción o fusión de áreas, todos los documentos vinculados se reasignarán a la nueva unidad, pero el sistema debe garantizar que el metadato "Unidad Administrativa Productora Original" permanezca inmutable en el log para cumplir el Principio de Procedencia.

📌 **Artículo 27, Párrafos Primero y Segundo**
**Mandato Legal:** Los documentos históricos clasificados como confidenciales (incluyendo datos personales sensibles) conservarán ese carácter por un plazo de 30 a 70 años, tras lo cual ya no podrán clasificarse como reservados al ser transferidos al archivo histórico.
**Requerimiento Técnico (Software):** Motor de control de accesos basado en el tiempo (Time-Based Access Control). El esquema de la base de datos debe incluir un contador cronológico que utilice la `fecha_creacion` del documento y una variable condicional (`30 años` default, `70 años` si el flag de `datos_sensibles` es TRUE) para calcular dinámicamente un campo virtual de `fecha_apertura_publica`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema bloqueará mediante un error HTTP 403 (Acceso Denegado) cualquier petición pública o de usuarios sin privilegios a un documento histórico confidencial si no se ha cumplido matemáticamente el plazo de 30/70 años. Un minuto después de cumplido el plazo cronometrado, el sistema cambiará el flag automáticamente a "Acceso Público Histórico".

📌 **Artículo 54, Fracción I**
**Mandato Legal:** Es infracción y causa de responsabilidad hacer ilegible, destruir, ocultar, inutilizar, alterar, o mutilar total o parcialmente cualquier documento resguardado.
**Requerimiento Técnico (Software):** Restricciones restrictivas nativas en el framework del backend. Bloqueo total de sentencias `DROP` y métodos `DELETE` destructivos en las tablas transaccionales de documentos oficiales. Las ediciones de metadatos o anexos deberán generar forzosamente un versionado (Version Control System).
**Regla de Negocio / Criterio de Aceptación (QA):** Cualquier intento sistémico, ya sea por interfaz gráfica o inyección directa en API, de invocar un borrado físico (`Hard Delete`) de un registro documental, abortará la transacción y levantará un incidente crítico de seguridad en la consola del CISO (Oficial de Seguridad de la Información).

📌 **Artículo 54, Fracción II**
**Mandato Legal:** Es infracción extraer documentos o archivos públicos de su recinto para fines distintos a sus funciones.
**Requerimiento Técnico (Software):** Módulo de Prevención de Fuga de Datos (Data Loss Prevention - DLP) y marcas de agua dinámicas. El backend de renderizado de archivos incrustará metadatos de rastreo forense al momento de exportar.
**Regla de Negocio / Criterio de Aceptación (QA):** Cada vez que un servidor público visualice o descargue un documento electrónico o PDF del sistema, el software debe forzar la inyección de una "Marca de Agua Forense" visible o en metadata oculta, que incluya su Nombre, ID de Usuario, Dirección IP, y Timestamp, para desincentivar extracciones indebidas.

***
