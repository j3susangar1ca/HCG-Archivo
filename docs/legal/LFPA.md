# Ley Federal de Procedimiento Administrativo 

***

📌 Artículo / Fracción: [Artículo 1, Párrafos Segundo, Tercero y Cuarto]
    Mandato Legal: La ley aplica a la Administración Pública Federal centralizada y descentralizada. Excluye materias de carácter fiscal (salvo contribuciones y accesorios), responsabilidades de servidores públicos, justicia agraria y laboral.
    Requerimiento Técnico (Software): El sistema debe contar con un módulo de configuración inicial (Tenant/Entidad) que clasifique la naturaleza del trámite o expediente. Debe incluir una regla de enrutamiento que bloquee o redirija automáticamente la creación de expedientes que sean etiquetados bajo las categorías "Fiscal", "Justicia Agraria", "Justicia Laboral" o "Responsabilidades Administrativas", a menos que el tipo de trámite fiscal esté flaggeado específicamente como "Contribuciones y Accesorios".
    Regla de Negocio / Criterio de Aceptación (QA): El sistema NO debe permitir la radicación de un expediente si el metadato "Materia" corresponde a las áreas excluidas, desplegando una alerta de "Incompetencia por Materia".

📌 Artículo / Fracción: [Artículo 3, Fracción I]
    Mandato Legal: El acto administrativo debe ser expedido por un órgano competente, a través de servidor público, y si es órgano colegiado, reunir las formalidades de ley.
    Requerimiento Técnico (Software): Implementar un motor de Control de Acceso Basado en Roles (RBAC) con vinculación a firmas electrónicas avanzadas (FIEL). Para actos emitidos por "Órganos Colegiados", el backend debe requerir un flujo de trabajo de "Aprobación Múltiple", donde la resolución solo cambie a estado "Emitida" cuando se alcance el quórum de firmas digitales de los miembros del comité.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema debe rechazar la emisión final del documento si el usuario logueado no posee el rol de "Autoridad Competente" o si falta una de las firmas requeridas en el flujo colegiado.

📌 Artículo / Fracción: [Artículo 3, Fracción II]
    Mandato Legal: El acto debe tener un objeto determinado o determinable, preciso en tiempo y lugar.
    Requerimiento Técnico (Software): La interfaz de usuario (UI) para la elaboración de resoluciones debe contener campos obligatorios estructurados para "Objeto del Acto", "Fecha de Ejecución" y "Lugar de Ejecución". Estos no pueden ser texto libre no validado; deben contar con restricciones de completitud (no nulos).
    Regla de Negocio / Criterio de Aceptación (QA): No se podrá guardar ni avanzar de estado un proyecto de resolución si los campos de "Objeto", "Tiempo" y "Lugar" se encuentran vacíos.

📌 Artículo / Fracción: [Artículo 3, Fracción III]
    Mandato Legal: Cumplir con la finalidad de interés público regulado, sin perseguir otros fines.
    Requerimiento Técnico (Software): Incorporar un bloque de texto obligatorio o metadato denominado "Justificación de Interés Público" en la plantilla de creación del acto administrativo.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema exigirá que el elaborador registre la justificación jurídica del interés público antes de turnar el documento a firma.

📌 Artículo / Fracción: [Artículo 3, Fracción IV]
    Mandato Legal: Hacer constar por escrito y con firma autógrafa, salvo en casos que la ley autorice otra forma (firma electrónica).
    Requerimiento Técnico (Software): Módulo de generación de documentos en formato PDF inalterable. El sistema debe integrar una API de Firma Electrónica Avanzada (basada en certificados PKI / NOM-151) que sustituya la firma autógrafa e incruste el sello criptográfico en el documento final.
    Regla de Negocio / Criterio de Aceptación (QA): Cualquier documento administrativo sin el hash de firma electrónica válida o sin el registro de escaneo de firma autógrafa debe permanecer en estado "Borrador" y carecer de folio consecutivo.

📌 Artículo / Fracción: [Artículo 3, Fracción V]
    Mandato Legal: El acto debe estar fundado y motivado.
    Requerimiento Técnico (Software): El motor de plantillas de resoluciones debe incluir dos secciones validadas a nivel base de datos: "Fundamentación" (donde se enlazan catálogos de leyes y artículos) y "Motivación" (campo de texto enriquecido para los razonamientos lógicos).
    Regla de Negocio / Criterio de Aceptación (QA): El sistema no permitirá la emisión del acto si no existe al menos una ley/artículo referenciado en el catálogo de fundamentación y texto en la motivación.

📌 Artículo / Fracción: [Artículo 3, Fracciones VIII y IX]
    Mandato Legal: Ser expedido sin que medie error sobre el objeto, dolo o violencia.
    Requerimiento Técnico (Software): Implementación de un Audit Trail (Bitácora de Auditoría) inmutable. Cada interacción en la creación del acto debe registrar el ID del usuario, marca de tiempo (timestamp) certificada, dirección IP y cambios realizados (Maker-Checker). Se debe requerir doble factor de autenticación (2FA) para la firma de actos críticos para evitar "violencia" o suplantación.
    Regla de Negocio / Criterio de Aceptación (QA): Todas las trazas de creación y edición del documento deben quedar registradas en una base de datos segura y no eliminable por ningún administrador (Append-Only).

📌 Artículo / Fracción: [Artículo 3, Fracción X]
    Mandato Legal: Mencionar el órgano del cual emana.
    Requerimiento Técnico (Software): Inyección automática de variables en las plantillas de documentos. El sistema leerá el organigrama y el departamento al que pertenece el firmante activo para estampar automáticamente el nombre oficial de la dependencia en la cabecera y pie de firma.
    Regla de Negocio / Criterio de Aceptación (QA): El usuario no debe poder editar manualmente el nombre del órgano emisor; este debe derivar estrictamente de la jerarquía configurada en el sistema.

📌 Artículo / Fracción: [Artículo 3, Fracción XII]
    Mandato Legal: Ser expedido sin error en la identificación del expediente, documentos o nombres completos.
    Requerimiento Técnico (Software): Arquitectura de Base de Datos Relacional estricta. Todo acto administrativo generado debe heredar automáticamente el ID del expediente (Folio Único) y los datos generales del promovente (Nombre, RFC/CURP) desde los registros maestros, bloqueando la captura manual libre en estos campos.
    Regla de Negocio / Criterio de Aceptación (QA): El documento final debe renderizar exactamente los nombres y folios correspondientes al registro primario (Primary Key) sin discrepancias tipográficas.

📌 Artículo / Fracción: [Artículo 3, Fracción XIII]
    Mandato Legal: Ser expedido señalando lugar y fecha de emisión.
    Requerimiento Técnico (Software): Función de autocompletado en el momento exacto de la firma electrónica. El sistema capturará la geolocalización de la oficina configurada para el usuario y la fecha/hora del servidor (sincronizada con un servidor NTP oficial), bloqueando la alteración retroactiva de fechas (Backdating).
    Regla de Negocio / Criterio de Aceptación (QA): La fecha de emisión impresa en el PDF debe coincidir en milisegundos con el timestamp criptográfico de la firma digital.

📌 Artículo / Fracción: [Artículo 3, Fracción XIV]
    Mandato Legal: Si debe notificarse, mencionar la oficina en que se encuentra el expediente para consulta.
    Requerimiento Técnico (Software): Lógica condicional en el módulo de plantillas. Si el metadato "Requiere Notificación" = TRUE, el sistema insertará automáticamente un párrafo estandarizado extrayendo la dirección física de la oficina depositaria y, de ser el caso, la URL del archivo digital ciudadano.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema detectará actos notificables y fallará las pruebas de integración si la dirección de consulta no se anexa al documento final.

📌 Artículo / Fracción: [Artículo 3, Fracción XV]
    Mandato Legal: Si el acto es recurrible, hacer mención de los recursos procedentes.
    Requerimiento Técnico (Software): Módulo de tipología de actos. Los administradores deben configurar qué actos son "Recurribles". Si la bandera está activa, el backend inyectará obligatoriamente una cláusula legal que indique el plazo y recurso procedente (Ej. Recurso de Revisión, 15 días).
    Regla de Negocio / Criterio de Aceptación (QA): Un acto catalogado como "Recurrible" no puede generarse sin que contenga explícitamente el texto informativo sobre los recursos legales aplicables.

📌 Artículo / Fracción: [Artículo 3, Fracción XVI]
    Mandato Legal: Ser expedido decidiendo expresamente todos los puntos propuestos por las partes.
    Requerimiento Técnico (Software): Trazabilidad de "Peticiones". Al ingresar un trámite, el sistema debe permitir fragmentar la solicitud en "Puntos Petitorios" (ej. 1, 2, 3). En la fase de resolución, el UI debe desplegar un checklist o matriz obligatoria exigiendo un sentido de resolución (Aprobado, Denegado, Parcial) y texto para *cada uno* de los puntos registrados.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema impedirá el cierre de la resolución si existe al menos un "Punto Petitorio" sin resolver o sin justificación en la base de datos.

📌 Artículo / Fracción: [Artículo 4]
    Mandato Legal: Los actos administrativos de carácter general deben publicarse en el Diario Oficial de la Federación (DOF) para producir efectos.
    Requerimiento Técnico (Software): Para actos parametrizados como "De carácter general" (Reglamentos, Circulares), añadir un estado en el flujo de trabajo llamado "Pendiente de Publicación en DOF". Se debe incluir un campo de metadatos para registrar la "Fecha de Publicación DOF" y un enlace/archivo de respaldo.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema no cambiará el estatus del acto a "Vigente/Eficaz" hasta que el usuario registre la fecha comprobable de su publicación en el Diario Oficial.

📌 Artículo / Fracción: [Artículo 6]
    Mandato Legal: La omisión de fracciones I a X del Art. 3 produce nulidad, declarada por el superior jerárquico. El acto es inválido y tiene efectos retroactivos.
    Requerimiento Técnico (Software): Flujo de "Declaratoria de Nulidad". Requiere escalamiento automático al manager del autor. Al ejecutarse, el estado del expediente cambia a "Nulo", revirtiendo los efectos en el sistema (ej. reactivando folios o plazos).
    Regla de Negocio / Criterio de Aceptación (QA): Solo un usuario con nivel jerárquico superior registrado en el Directorio Activo (LDAP/AD) puede ejecutar el botón "Declarar Nulidad" de un acto de sus subordinados.

📌 Artículo / Fracción: [Artículo 7]
    Mandato Legal: La omisión de fracciones XII a XVI del Art. 3 produce anulabilidad. Es válido y subsanable por el órgano administrativo.
    Requerimiento Técnico (Software): Acción de sistema denominada "Subsanar Acto (Saneamiento)". Permite crear una nueva versión del documento administrativo ("Versionamiento V1.1") que corrige los defectos de forma, manteniendo el folio original pero registrando la trazabilidad del cambio.
    Regla de Negocio / Criterio de Aceptación (QA): Al ejecutar el saneamiento, el acto conserva su estatus de "Ejecutable/Válido", pero deja registro inmutable de la versión defectuosa original en el archivo histórico.

📌 Artículo / Fracción: [Artículo 9]
    Mandato Legal: El acto será eficaz a partir de que surta efectos la notificación (salvo beneficios o inspecciones, que son exigibles desde su fecha o ejecución).
    Requerimiento Técnico (Software): Motor de cálculo de vigencia. Debe existir un campo "Fecha de Eficacia". Para actos punitivos/restrictivos, la fórmula será `Fecha de Eficacia = Fecha de Notificación + Regla de Surte Efectos`. Para beneficios/inspecciones, la fórmula será `Fecha de Eficacia = Fecha de Emisión`.
    Regla de Negocio / Criterio de Aceptación (QA): El cronograma de cumplimiento u obligaciones derivadas de un acto no iniciará su conteo hasta que el módulo de notificaciones envíe el callback de "Notificación Efectuada".

📌 Artículo / Fracción: [Artículo 10]
    Mandato Legal: Si requiere aprobación de otros órganos, no tiene eficacia hasta que esta se produzca.
    Requerimiento Técnico (Software): Implementación de flujos de trabajo inter-departamentales (API Callouts o Colas de Trabajo). El acto entra en estado "En pausa - Esperando Aprobación Externa".
    Regla de Negocio / Criterio de Aceptación (QA): El expediente permanecerá bloqueado para notificaciones y ejecución física hasta que el órgano externo responda positivamente a través de la integración del sistema.

📌 Artículo / Fracción: [Artículo 11, Fracciones I a VI]
    Mandato Legal: Extinción del acto por cumplimiento, expiración, término suspensivo, condición resolutoria, renuncia o revocación.
    Requerimiento Técnico (Software): Máquina de Estados (State Machine) para el ciclo vital del expediente administrativo. Creación de un "Cron/Job" o demonio de servidor que verifique a las 00:00 horas diarias los actos con plazo de expiración para cambiar su estado a "Extinguido por Expiración". Botones de acción manual para "Revocar" o "Registrar Renuncia" con captura de comprobantes.
    Regla de Negocio / Criterio de Aceptación (QA): Si la fecha del sistema sobrepasa el campo `Fecha_Expiracion` del acto, el sistema desactivará automáticamente los privilegios o permisos otorgados y marcará el expediente como inactivo/extinguido.

📌 Artículo / Fracción: [Artículo 15, Párrafos Segundo y Tercero]
    Mandato Legal: Promociones por escrito con nombre, domicilio, representantes, petición, firma, documentos que acrediten personalidad.
    Requerimiento Técnico (Software): Frontend del "Portal Ciudadano" o "Ventanilla Electrónica". Formulario web estandarizado exigiendo los campos: Promovente, Representante, Domicilio para oír notificaciones, Descripción de Petición. Módulo de carga (Upload) restringido a extensiones seguras (PDF) para poderes notariales e identificaciones.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema no procesará el ticket de ingreso si el usuario no firma mediante su certificado digital (o sube escaneo de huella/firma autógrafa en ventanilla física) ni completará la recepción sin los anexos de personalidad obligatorios.

📌 Artículo / Fracción: [Artículo 15-A, Fracciones III y IV]
    Mandato Legal: Interesados no obligados a entregar documentos previamente entregados a la dependencia; basta con señalar datos de identificación.
    Requerimiento Técnico (Software): Repositorio Único de Documentos Ciudadanos (Bóveda Digital). El formulario de trámites debe permitir ingresar un "Folio Anterior" o "ID de Documento". El backend consultará la base de datos y adjuntará virtualmente los documentos (ej. Actas constitutivas, permisos previos) sin obligar al usuario a subirlos de nuevo.
    Regla de Negocio / Criterio de Aceptación (QA): Si el ciudadano ingresa un número de expediente previo válido, el sistema deberá marcar la validación de anexos como "Cumplida por Referencia" y permitir el avance del trámite.

📌 Artículo / Fracción: [Artículo 17, Primer Párrafo]
    Mandato Legal: Salvo disposición contraria, el tiempo para resolver no excederá de tres meses. Transcurrido el plazo, se entiende resolución en sentido negativo (Negativa Ficta), expidiendo constancia a petición.
    Requerimiento Técnico (Software): Motor de SLAs y Temporizadores (Timers). Al radicar un expediente, el sistema establece un `Deadline = FechaRadicacion + 90 dias naturales` (o 3 meses calendáricos según reglas). Si el estatus no cambia a "Resuelto" al vencer, se dispara un trigger que actualiza el estado a "Negativa Ficta". 
    Regla de Negocio / Criterio de Aceptación (QA): Al cumplirse el plazo de tres meses sin resolución, el Portal Ciudadano habilitará automáticamente un botón para "Descargar Constancia de Negativa Ficta" autogenerada por el sistema.

📌 Artículo / Fracción: [Artículo 17-A, Párrafos Primero y Segundo]
    Mandato Legal: Prevenir al interesado por escrito y por única vez para que subsane omisiones en plazo no menor a 5 días hábiles. La prevención debe hacerse en el primer tercio del plazo de respuesta o dentro de 10 días hábiles.
    Requerimiento Técnico (Software): Workflow de "Prevención". El sistema debe calcular automáticamente la "Fecha límite para emitir prevención" (Ej. `Total_SLA / 3`). Genera un documento de prevención e inicia un temporizador de respuesta para el ciudadano (mínimo 5 días hábiles).
    Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará el botón de "Emitir Prevención" si se ha excedido el primer tercio del plazo legal. Si el ciudadano no responde a la prevención en el tiempo otorgado (mínimo 5 días hábiles tras notificación), el sistema cambiará el estatus del trámite a "Desechado".

📌 Artículo / Fracción: [Artículo 17 B]
    Mandato Legal: Los plazos para que la autoridad conteste empezarán a correr al día hábil inmediato siguiente a la presentación del escrito correspondiente.
    Requerimiento Técnico (Software): El motor de cálculo de plazos (SLA Engine) no debe iniciar el contador en `T = 0` (fecha de radicación del trámite). El algoritmo debe buscar el siguiente día laborable en la tabla `Calendario_Oficial` y establecer ese día a las 00:00:01 horas como el momento de inicio para el cálculo de vencimientos legales.
    Regla de Negocio / Criterio de Aceptación (QA): Si un trámite ingresa un viernes a las 10:00 AM, el sistema mostrará como "Día 1" de plazo de respuesta el lunes siguiente (si es hábil), ignorando sábado y domingo para el cómputo de inicio.

📌 Artículo / Fracción: [Artículo 18]
    Mandato Legal: El procedimiento administrativo continuará de oficio, sin perjuicio del impulso de los interesados. Si corresponde a los interesados y no lo hacen, operará la caducidad.
    Requerimiento Técnico (Software): Implementación de un Job de Background (ej. Cron Job o Worker) que escanee diariamente los expedientes en estado "Esperando Acción del Ciudadano". El sistema debe tener un temporizador interno que, al vencer el plazo de inactividad estipulado para la caducidad (Art. 60), active automáticamente un trigger para cambiar el estado del expediente a "Caducado".
    Regla de Negocio / Criterio de Aceptación (QA): El sistema debe enviar una alerta preventiva al ciudadano antes de que opere la caducidad y, una vez transcurrido el tiempo legal sin actividad (actualización de tabla de interacciones), el expediente se bloqueará sin intervención manual de un funcionario.

📌 Artículo / Fracción: [Artículo 19, Párrafo Segundo]
    Mandato Legal: La representación legal de personas físicas o morales debe acreditarse mediante instrumento público, carta poder o declaración en comparecencia.
    Requerimiento Técnico (Software): El módulo de Identidad y Acceso (IAM) para el Portal Ciudadano debe contar con una entidad relacional `Representante_Legal` vinculada al `Promovente`. Se requiere habilitar un control de carga de archivos cifrados (blob storage) con metadatos específicos para "Tipo de Acreditación" (Escritura Pública, Carta Poder, Comparecencia) y campos para capturar los datos del fedatario público o testigos.
    Regla de Negocio / Criterio de Aceptación (QA): Un usuario que declare actuar como representante legal no podrá enviar una solicitud (Submit) si no ha adjuntado el documento probatorio y llenado los metadatos de validación del instrumento notarial/legal.

📌 Artículo / Fracción: [Artículo 19, Párrafo Tercero]
    Mandato Legal: El interesado o representante legal puede autorizar por escrito a terceros para oír y recibir notificaciones y realizar trámites.
    Requerimiento Técnico (Software): En el dashboard del ciudadano, crear una submódulo de "Gestión de Autorizados". La base de datos debe manejar permisos granulares (ACL - Access Control List) permitiendo al usuario titular delegar permisos a otras cuentas del sistema (mediante RFC o CURP) otorgándoles el rol `Autorizado_Notificaciones` o `Gestor_Tramites` para un expediente específico.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema debe permitir a un usuario tercero consultar un expediente y firmar recibos de notificaciones ÚNICAMENTE si el titular lo ha dado de alta previamente en el arreglo de `Usuarios_Autorizados` para ese Folio Único.

📌 Artículo / Fracción: [Artículo 20]
    Mandato Legal: Cuando haya varios interesados en un escrito, las actuaciones se efectuarán con el representante común designado, o en su defecto, con el que figure en primer término.
    Requerimiento Técnico (Software): El modelo de datos del expediente debe soportar la cardinalidad de Promoventes de `1 a N` (Arreglo de Peticionarios). La UI debe forzar la selección de un "Representante Común" mediante un radio button. Si no se selecciona manualmente, el backend asignará automáticamente el flag `es_representante_comun = TRUE` al objeto posicionado en el índice  del arreglo.
    Regla de Negocio / Criterio de Aceptación (QA): El módulo de notificaciones electrónicas enrutará y emitirá las alertas y documentos oficiales exclusivamente al contacto y bandeja del "Representante Común" configurado en la base de datos.

📌 Artículo / Fracción: [Artículo 21]
    Mandato Legal: Servidores públicos estarán impedidos de intervenir si tienen interés directo, parentesco, amistad/enemistad o relación de servicio con los interesados.
    Requerimiento Técnico (Software): Creación de una matriz de riesgo y validación de Conflictos de Interés. El sistema comparará los RFCs y Nombres del promovente, representantes y empresas contra los metadatos de los familiares y entidades vinculadas declaradas en el perfil del funcionario público (interconexión con sistema de Declaraciones Patrimoniales/Conflicto de Intereses). 
    Regla de Negocio / Criterio de Aceptación (QA): Si el sistema detecta un match ("fuzzy matching" o RFC exacto) entre el ciudadano/empresa solicitante y los datos declarados por el funcionario asignado al trámite, levantará un "Red Flag" de auditoría y bloqueará la asignación automática (Round Robin) a dicho servidor.

📌 Artículo / Fracción: [Artículo 22]
    Mandato Legal: El servidor público impedido debe excusarse y comunicarlo a su superior, quien resolverá a quién turnar el asunto.
    Requerimiento Técnico (Software): Habilitar un botón de acción en el entorno de trabajo del funcionario (Backend) denominado "Presentar Excusa". Este botón requerirá justificación en texto e invocará un workflow de reasignación que cambiará el estado del expediente a `Suspendido - Esperando Resolución de Excusa` y enviará una tarea al buzón del Jefe de Departamento (superior jerárquico según LDAP).
    Regla de Negocio / Criterio de Aceptación (QA): Al accionar el botón de "Excusa", el funcionario perderá inmediatamente los privilegios de edición sobre el expediente; solo el superior jerárquico podrá reasignarlo a otro analista o rechazar la excusa devolviendo los permisos.

📌 Artículo / Fracción: [Artículo 26]
    Mandato Legal: La recusación por parte del ciudadano se planteará por escrito ante el superior jerárquico. Se solicitará informe al recusado y el superior resolverá en tres días.
    Requerimiento Técnico (Software): En el Portal Ciudadano, dentro de las opciones de un expediente activo, debe existir el servicio incidental de "Promover Recusación". Al enviarse, creará un sub-expediente (`Expediente_Incidental`) vinculado al principal. Disparará dos cronómetros paralelos: uno de 1 día hábil para que el servidor público acusado responda en sistema, y otro de 3 días para la resolución del superior.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema debe asegurar que el sub-expediente incidental sea enrutado al nivel jerárquico superior (N+1) del funcionario recusado, bloqueando que este último pueda ver la resolución antes de que el superior la emita y firme.

📌 Artículo / Fracción: [Artículo 28, Párrafos Segundo y Tercero]
    Mandato Legal: Las actuaciones se practican en días hábiles. Se excluyen sábados, domingos, días festivos y vacaciones oficiales publicadas en el DOF. Suspensión por fuerza mayor.
    Requerimiento Técnico (Software): Desarrollo de un Módulo de Calendario Oficial centralizado. El superadministrador debe tener una interfaz para cargar anualmente (vía CSV o captura) los días inhábiles y periodos vacacionales. Además, requerirá un botón de "Suspensión Masiva por Fuerza Mayor" que detenga (congele) el reloj de SLA de todos los expedientes activos en la base de datos hasta que se decrete la reanudación.
    Regla de Negocio / Criterio de Aceptación (QA): Si se declara un día inhábil sobrevenido (por fuerza mayor) y se activa en el Módulo de Calendario, todas las fechas de vencimiento proyectadas (deadlines) deben recalcularse dinámicamente sumando +1 día hábil a los expedientes no concluidos.

📌 Artículo / Fracción: [Artículo 29, Párrafo Segundo]
    Mandato Legal: Si el último día del plazo es inhábil o las oficinas están cerradas, se prorrogará el plazo hasta el siguiente día hábil.
    Requerimiento Técnico (Software): Regla estricta en el `SLA Engine`. Al calcular una "Fecha Límite", el algoritmo verificará si la fecha resultante (Ej. 16 de Septiembre o domingo) está marcada como `is_holiday = TRUE` o `is_weekend = TRUE` en el Calendario Oficial. De ser así, ejecutará un loop recursivo `Fecha Límite + 1` hasta encontrar el primer valor `is_working_day = TRUE`.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema jamás debe emitir un requerimiento de pago, multa por caducidad o vencimiento en día sábado, domingo o festivo, recorriéndose obligatoriamente al lunes o día hábil posterior.

📌 Artículo / Fracción: [Artículo 31]
    Mandato Legal: La autoridad puede ampliar plazos de oficio o a petición de parte, sin que la ampliación exceda de la mitad del plazo originalmente previsto.
    Requerimiento Técnico (Software): Acción de "Otorgar Prórroga" en el administrador de expedientes. La validación del input (`dias_prorroga`) debe calcularse mediante la fórmula: `Max_Prorroga_Permitida = floor(Plazo_Original / 2)`. 
    Regla de Negocio / Criterio de Aceptación (QA): El sistema desplegará un error de validación e impedirá guardar el registro si un funcionario intenta autorizar una prórroga de 10 días cuando el plazo original para ese trámite era de 15 días (el máximo matemático en sistema será 7 días).

📌 Artículo / Fracción: [Artículo 32]
    Mandato Legal: A falta de plazos establecidos expresamente en leyes para notificaciones, citaciones, requerimientos o informes, estos no excederán de 10 días.
    Requerimiento Técnico (Software): Valor por defecto en la base de datos (Default Value constraint). Cuando se cree un nuevo tipo de notificación o requerimiento en el Catálogo de Trámites y el administrador deje el campo `Plazo_Respuesta_Dias` vacío o en nulo, el sistema inyectará automáticamente un entero `10`.
    Regla de Negocio / Criterio de Aceptación (QA): Todo requerimiento generado sin un plazo específico explícito heredará automáticamente el plazo supletorio de 10 días para detonar su vencimiento y bloquear respuestas ciudadanas extemporáneas.

📌 Artículo / Fracción: [Artículo 33]
    Mandato Legal: Interesados tienen derecho a conocer el estado de tramitación en cualquier momento, salvo información clasificada, secretos industriales o prohibición legal.
    Requerimiento Técnico (Software): API de Consulta Pública segura. Implementación de una "Vista Ciudadana" (Tracking de Estatus) que exponga los hitos de la Máquina de Estados del expediente (Ej. Recibido -> En Revisión -> Resuelto). Se debe aplicar un filtrado a nivel de base de datos (`Row-Level Security`) ocultando documentos anexos marcados con el flag de metadato `Confidencial` o `Secreto Industrial`.
    Regla de Negocio / Criterio de Aceptación (QA): El usuario ciudadano podrá visualizar en tiempo real la línea de tiempo de su trámite, pero al intentar descargar un documento interno parametrizado como "Confidencial", la UI bloqueará el hipervínculo y mostrará una excepción de restricción de acceso.

📌 Artículo / Fracción: [Artículo 35, Fracción II]
    Mandato Legal: Notificaciones pueden hacerse por medios electrónicos cuando haya aceptación expresa del promovente y comprobación fehaciente de recepción, conforme a NOM de Comercio (Certificación).
    Requerimiento Técnico (Software): Módulo de Notificaciones Electrónicas y Acuses de Recibo Criptográficos. En la pantalla de alta del trámite, un Checkbox explícito de `Opt-in` para "Acepto notificaciones electrónicas". Al enviar una notificación al "Buzón Ciudadano", el sistema debe emitir una Constancia de Conservación de Mensajes de Datos basada en la NOM-151-SCFI-2016, que estampe un sello de tiempo y firme electrónicamente el acuse de apertura/lectura en el frontend.
    Regla de Negocio / Criterio de Aceptación (QA): Si el ciudadano no marcó el Checkbox de consentimiento electrónico en la solicitud inicial, el backend debe deshabilitar la opción "Notificar Electrónicamente" para los funcionarios, obligándolos a imprimir el oficio para diligencia física o correo certificado.

📌 Artículo / Fracción: [Artículo 38, Párrafo Primero]
    Mandato Legal: Las notificaciones personales surten efectos el día de su realización. Los plazos empiezan a correr a partir del día siguiente.
    Requerimiento Técnico (Software): Doble campo de registro de tiempos en la tabla `Notificaciones`. `Fecha_Realizacion` (timestamp de cuando el ciudadano abre el buzón o el notificador reporta la visita) y `Fecha_Surte_Efectos` (que el sistema estampará con el mismo día de la realización). El motor de SLAs usará `Fecha_Surte_Efectos + 1 día hábil` para empezar el conteo regresivo.
    Regla de Negocio / Criterio de Aceptación (QA): La trazabilidad del sistema diferenciará entre la fecha física de la diligencia y el arranque legal del plazo; garantizando que el "Día 1" jamás se compute en el mismo día del acuse de notificación.

📌 Artículo / Fracción: [Artículo 39]
    Mandato Legal: La notificación debe incluir texto íntegro, fundamento legal, indicar si es definitiva o no, y los recursos que procedan junto con el órgano y plazo para interponerlos.
    Requerimiento Técnico (Software): Generador de Cédulas de Notificación basado en plantillas (Document Assembly). El microservicio de notificaciones concatenará automáticamente variables de la resolución (`Resolucion_Base64`), cruzará el catálogo de recursos (`Recurso_Tipo`, `Plazo_Recurso`) y armará un solo paquete PDF.
    Regla de Negocio / Criterio de Aceptación (QA): El validador de QA no permitirá la emisión de la Cédula de Notificación si la plantilla no resuelve adecuadamente las variables correspondientes a los medios de impugnación legales procedentes contra ese tipo de acto.

📌 Artículo / Fracción: [Artículo 42, Párrafo Segundo]
    Mandato Legal: Escritos presentados ante órgano incompetente se remitirán al competente en 5 días. La fecha de presentación será la del acuse original.
    Requerimiento Técnico (Software): Funcionalidad de enrutamiento "Turnar por Incompetencia". Permite a la oficina receptora reasignar el folio a la dependencia/tenant correspondiente dentro de la misma plataforma estatal/federal. El sistema preservará inmutable el metadato `Fecha_Ingreso_Original` y generará un log de "Turnado".
    Regla de Negocio / Criterio de Aceptación (QA): Al recibir un trámite derivado de otra oficina incompetente, el sistema calculará todos los plazos y preclusiones en base al sello digital de la primera ventanilla, no a la fecha en la que llegó físicamente a la bandeja correcta.

📌 Artículo / Fracción: [Artículo 43, Párrafos Primero y Segundo]
    Mandato Legal: Prohibido rechazar escritos en unidades de recepción. Si faltan requisitos, se requerirá al interesado concediéndole 5 días para cumplir (prevención).
    Requerimiento Técnico (Software): La ventanilla física y el portal ciudadano no pueden tener un botón o regla de "Rechazo Inmediato" al ingreso (Disable Hard Rejections on Intake). Todo trámite ingresa a un estado de `Bandeja de Entrada`. De ahí, el revisor debe usar un flujo estructurado llamado "Prevención por Omisiones" que detiene el reloj institucional e inicia un contador de 5 días hábiles para el ciudadano.
    Regla de Negocio / Criterio de Aceptación (QA): Ningún folio generado puede destruirse o borrarse ("Hard Delete"). Todo trámite deficiente generará un folio, y su salida solo será a través del estado "Desechado" posterior al incumplimiento del plazo de prevención dictado en el sistema.

📌 Artículo / Fracción: [Artículo 45]
    Mandato Legal: El titular puede disponer la acumulación de procedimientos. No procede recurso contra la acumulación.
    Requerimiento Técnico (Software): Función de "Acumulación / Vinculación de Expedientes". El sistema permitirá designar un "Expediente Principal / Atraente" y seleccionar otros "Expedientes Acumulados" mediante su Folio. La arquitectura unificará las bandejas documentales y sincronizará la Máquina de Estados para que una sola resolución afecte a los expedientes vinculados.
    Regla de Negocio / Criterio de Aceptación (QA): Al ejecutarse la acumulación, el sistema bloqueará la captura de resoluciones individuales en los expedientes absorbidos, redirigiendo todas las actuaciones al entorno del expediente principal.

📌 Artículo / Fracción: [Artículo 46]
    Mandato Legal: Respetar orden riguroso de tramitación (asuntos de la misma naturaleza). Alteración del orden requiere causa motivada.
    Requerimiento Técnico (Software): Las bandejas de trabajo de los analistas o dictaminadores (Queues) deben estar ordenadas estrictamente por `Fecha_Ingreso` de manera ascendente (First In, First Out - FIFO). Para procesar un trámite que llegó después que otros, el sistema requerirá obligatoriamente ejecutar la acción "Alterar Orden" mediante un modal que exija llenar un campo de texto `Justificacion_Alteracion_Orden`.
    Regla de Negocio / Criterio de Aceptación (QA): El analista no podrá dictaminar (cambiar estado) un expediente más reciente si existen expedientes de la misma categoría más antiguos en estado "Pendiente", salvo que haya firmado electrónicamente la causa motivada para la excepción, la cual quedará en el Log de Auditoría.

📌 Artículo / Fracción: [Artículo 47]
    Mandato Legal: Las cuestiones incidentales (incluyendo recusaciones) no suspenden la tramitación del procedimiento principal, pero la recusación debe resolverse antes de dictar la resolución definitiva.
    Requerimiento Técnico (Software): Arquitectura de procesos paralelos (Sub-Workflows). Al registrarse un "Incidente de Recusación", el sistema instanciará un sub-expediente que correrá simultáneamente sin pausar los temporizadores (SLA) del expediente principal. Se requiere implementar un "Punto de Sincronización" (Synchronization Node) en la Máquina de Estados.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema bloqueará el botón de "Emitir Resolución Definitiva" en el expediente principal si existe un sub-expediente de recusación vinculado cuyo estatus sea distinto a "Resuelto".

📌 Artículo / Fracción: [Artículo 48]
    Mandato Legal: Los incidentes se tramitarán por escrito dentro de los cinco días siguientes a la notificación del acto que lo motive. El órgano resolverá en un plazo que no excederá de diez días.
    Requerimiento Técnico (Software): En el módulo de Ventanilla Electrónica, el tipo de trámite "Promover Incidente" solo estará disponible si la fecha de petición es menor o igual a `Fecha_Notificación_Acto + 5 días hábiles`. El backend establecerá un `Deadline` duro de 10 días para el resolutor asignado.
    Regla de Negocio / Criterio de Aceptación (QA): Si un ciudadano intenta enviar un incidente al sexto día hábil, el frontend y la API rechazarán el payload por "Preclusión de Plazo".

📌 Artículo / Fracción: [Artículo 50, Párrafos Primero y Segundo]
    Mandato Legal: Se admitirán toda clase de pruebas, excepto la confesional de las autoridades. La autoridad puede allegarse de los medios de prueba necesarios,.
    Requerimiento Técnico (Software): Módulo de "Gestión Probatoria". Interfaz con un catálogo de Tipos de Prueba (Documental, Pericial, Testimonial, etc.). El sistema debe omitir por completo del catálogo expuesto al ciudadano la opción "Confesional de Autoridad". Para el perfil de funcionario, debe existir un botón "Anexar Prueba de Oficio" que permita subir evidencia recabada por la propia dependencia.
    Regla de Negocio / Criterio de Aceptación (QA): El esquema de base de datos no debe aceptar bajo ningún caso el alta de un registro probatorio etiquetado bajo la taxonomía de confesional a cargo de la administración.

📌 Artículo / Fracción: [Artículo 50, Párrafo Tercero]
    Mandato Legal: El rechazo de pruebas propuestas por interesados solo procede si no son conforme a derecho, no tienen relación, o son innecesarias. Tal resolución debe estar fundada y motivada.
    Requerimiento Técnico (Software): Flujo de "Acuerdo de Admisibilidad". Al recibir las pruebas, el analista debe marcar cada registro con `Admitida` o `Desechada`. Si selecciona `Desechada`, el formulario hará dinámicamente obligatorios dos campos de texto enriquecido vinculados a la base de datos legal: `Fundamento_Desechamiento` y `Motivo_Desechamiento`.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema no permitirá la generación del PDF del "Acuerdo de Pruebas" si existe al menos una prueba marcada como desechada que carezca de fundamentación y motivación.

📌 Artículo / Fracción: [Artículo 51, Párrafo Primero y Segundo]
    Mandato Legal: El desahogo de pruebas admitidas se realizará en un plazo de 3 a 15 días tras su admisión. Si ameritan ulterior desahogo, el plazo es de 8 a 15 días.
    Requerimiento Técnico (Software): Motor de temporización condicional. Al cambiar el estado de las pruebas a `Admitidas`, el sistema abrirá un input para que el funcionario defina el calendario de desahogo. La validación del input exigirá que `Fecha_Desahogo >= Fecha_Admision + 3 días` y `<= Fecha_Admision + 15 días`. Si el funcionario activa el flag `Requiere_Ulterior_Desahogo`, los parámetros de validación mutarán a rango de 8 a 15 días.
    Regla de Negocio / Criterio de Aceptación (QA): El calendario del sistema rechazará guardar diligencias probatorias fuera de los límites matemáticos establecidos por la ley para la apertura del periodo probatorio.

📌 Artículo / Fracción: [Artículo 52]
    Mandato Legal: Notificar a los interesados con una anticipación de tres días el inicio de las actuaciones para el desahogo de pruebas,.
    Requerimiento Técnico (Software): Microservicio automatizado de notificaciones previas. Una vez calendarizada la diligencia de prueba, el sistema calculará automáticamente `Fecha_Aviso = Fecha_Diligencia - 3 días hábiles` y programará el envío de la Cédula de Notificación al Buzón Electrónico del ciudadano.
    Regla de Negocio / Criterio de Aceptación (QA): La agenda del analista no permitirá programar una prueba física (ej. inspección o peritaje) para "mañana" o "pasado mañana", garantizando algorítmicamente el derecho del ciudadano al preaviso de 3 días.

📌 Artículo / Fracción: [Artículo 55]
    Mandato Legal: Si se solicita informe u opinión obligatoria/vinculante a otro órgano y no se recibe en 15 días, se entiende que no hay objeción a las pretensiones del interesado.
    Requerimiento Técnico (Software): Integración vía API (Interoperabilidad) o sistema de tickets entre dependencias. Creación del objeto `Peticion_Informe`. Se inician 15 días de SLA. Se requiere un Daemon/Worker que monitoree los plazos. Si el timer expira y la bandera `Es_Vinculante == TRUE`, el Worker cambiará automáticamente el estado de la respuesta a "Afirmativa/Sin Objeción Ficta".
    Regla de Negocio / Criterio de Aceptación (QA): Al vencer el día 15 sin payload de respuesta de la entidad interpelada, el sistema desbloqueará automáticamente el trámite principal a favor del ciudadano sin requerir que un funcionario apruebe el pase manualmente.

📌 Artículo / Fracción: [Artículo 56, Párrafos Primero y Segundo]
    Mandato Legal: Concluida la tramitación, se pondrán actuaciones a disposición para formular alegatos en un plazo de 5 a 10 días.
    Requerimiento Técnico (Software): Transición de Estado a `Cierre de Instrucción - Periodo de Alegatos`. Al activarse este hito, el Portal Ciudadano habilitará temporalmente un módulo de "Presentación de Alegatos" (Upload de PDF y editor de texto). El SLA engine otorgará un contador visible en el frontend ciudadano (ej. "Te quedan X días").
    Regla de Negocio / Criterio de Aceptación (QA): Cumplido el día 10 del plazo de alegatos, el botón de envío en el Portal Ciudadano debe deshabilitarse y ocultarse irrevocablemente (Preclusión) y el expediente debe pasar a estatus "Visto para Resolución".

📌 Artículo / Fracción: [Artículo 57]
    Mandato Legal: Determina el catálogo estricto de causas que ponen fin al procedimiento: Resolución, Desistimiento, Renuncia, Caducidad, Imposibilidad Material, Convenio,.
    Requerimiento Técnico (Software): Catálogo inmutable en base de datos (Enum `Reason_Code_Cierre`). Al accionar el botón de "Finalizar Expediente", el sistema exigirá obligatoriamente elegir una de estas 6 causales de cierre para mapear el tipo de plantilla de acuerdo final a generar.
    Regla de Negocio / Criterio de Aceptación (QA): No existirá forma posible de que un expediente pase al estatus histórico o cerrado sin tener asignada una (y solo una) de las causales tipificadas.

📌 Artículo / Fracción: [Artículo 60, Párrafos Primero y Segundo]
    Mandato Legal: Si por causas del interesado hay paralización, tras 3 meses se le advertirá de la caducidad. Si expira el plazo otorgado tras la advertencia, se archivará.
    Requerimiento Técnico (Software): Lógica compleja de monitoreo de inactividad (Event-Driven Architecture). 
    Paso 1: Job diario revisa expedientes iniciados por el ciudadano en estado "Esperando Promovente" con inactividad = 90 días naturales. 
    Paso 2: Emite auto-notificación de "Aviso Preventivo de Caducidad". 
    Paso 3: Abre un nuevo timer de gracia (según ley/reglamento). 
    Paso 4: Si no hay un `POST` (acción del ciudadano) que actualice la tabla `Log_Actuaciones` en ese periodo, ejecuta stored procedure para cambiar estado a "Caducado" y revocar permisos,.
    Regla de Negocio / Criterio de Aceptación (QA): Ningún expediente podrá decretarse como caducado si el sistema no encuentra en la base de datos el acuse de notificación del "Aviso Preventivo" enviado previamente al ciudadano.

📌 Artículo / Fracción: [Artículo 61]
    Mandato Legal: En situación de emergencia o urgencia fundada, la autoridad puede emitir el acto sin sujetarse a las formalidades del procedimiento,.
    Requerimiento Técnico (Software): Implementación de un "Botón de Pánico" o "Bypass de Emergencia" (Emergency Override). Exclusivo para el Super-Admin o Director (Role Based Access Control estricto). Al invocarlo, deshabilita temporalmente las validaciones de bloqueos por SLA, prevenciones y etapas procesales obligatorias. Exigirá firma criptográfica fuerte y registrará justificación textual en un Audit Log especial de "Excepciones",.
    Regla de Negocio / Criterio de Aceptación (QA): Cualquier acto emitido utilizando el Override de Emergencia deberá estar flaggeado permanentemente en el sistema y ser reportado en el dashboard de Contraloría Interna / Auditoría para su revisión,.

📌 Artículo / Fracción: [Artículo 66 y 67]
    Mandato Legal: En visitas de verificación, se levantará acta en presencia de dos testigos, asentando lugar, hora, firmas y dejando copia aunque se nieguen a firmar,,.
    Requerimiento Técnico (Software): Desarrollo de un módulo móvil (PWA / App) "Offline-First" para verificadores en campo. Debe capturar coordenadas GPS automáticamente, registrar timestamp local, campos para datos de testigos (Nombre e Identificación) y habilitar un pad digital de firmas (stylus/touch screen). Debe contener un Checkbox: `El visitado se negó a firmar`. La App debe sincronizar los datos JSON con el Backend al recuperar conexión para generar el PDF inalterable del Acta Circunstanciada,.
    Regla de Negocio / Criterio de Aceptación (QA): La sincronización de un acta de verificación fallará y no generará folio si carece de la captura de los datos de los 2 testigos o si las coordenadas GPS están apagadas al momento de generar el acta electrónica,.

📌 Artículo / Fracción: [Artículo 69-B, Párrafos Primero y Segundo]
    Mandato Legal: Creación de un Registro de Personas Acreditadas. Se asigna número de identificación basado en el RFC. Al citar este número, no requerirán asentar datos ni acompañar documentos previos,,.
    Requerimiento Técnico (Software): Implementación de un Módulo de Identidad Ciudadana Única (Single Sign-On - SSO). El esquema relacional separará el Perfil del Ciudadano (`Persona_Acreditada`) de las tablas transaccionales (`Expediente_Tramite`). La llave primaria o secundaria (Unique Constraint) será el RFC. Cuando el usuario inicie un nuevo trámite logueado, la UI hará un "auto-fill" y desactivará los campos de subida de "Acta Constitutiva" o "Identificación" ya validados en su bóveda digital.
    Regla de Negocio / Criterio de Aceptación (QA): Si un usuario está validado en el Registro de Personas Acreditadas, el frontend de inicio de trámite no debe exigirle bajo ninguna validación (required=false) que vuelva a adjuntar los documentos de identidad fundacionales,.

📌 Artículo / Fracción: [Artículo 69-C, Párrafos Primero al Quinto]
    Mandato Legal: Recepción de solicitudes por medios electrónicos mediante medios de identificación electrónica (en sustitución de firma autógrafa), produciendo los mismos efectos. Certificación de la fecha y hora de recepción y autenticidad,,,.
    Requerimiento Técnico (Software): Integración profunda de Infraestructura de Llave Pública (PKI). El Portal Ciudadano debe integrar un applet/plugin para leer certificados digitales (ej. e.firma del SAT con archivos .cer, .key y contraseña). Al enviar un documento, el backend generará un Hash (SHA-256) del payload y lo estampará utilizando un servidor de sellado de tiempo de acuerdo con la NOM-151 (TSA - Time Stamping Authority).
    Regla de Negocio / Criterio de Aceptación (QA): Un trámite que ingrese vía web sin el bloque de firma electrónica válido y sin el token del servidor de tiempo (Sello Digital) carecerá de validez y será rechazado por el endpoint a nivel de gateway,.

📌 Artículo / Fracción: [Artículo 69-C Bis, Párrafos Primero, Segundo y Tercero]
    Mandato Legal: Creación de expedientes electrónicos empresariales. La información y documentos electrónicos gozarán de equivalencia funcional en relación con medios físicos,,,.
    Requerimiento Técnico (Software): Arquitectura de Gestión Documental Electrónica Avanzada (ECM). Repositorio nativo digital donde los PDF y archivos XML se almacenen cifrados en repositorios tipo S3/Blob. Se requiere una API RESTFul para "Compartir Expediente" que permita consumir los documentos desde la Secretaría de Economía. Todo documento contará con metadato `Validado_Original = TRUE`.
    Regla de Negocio / Criterio de Aceptación (QA): Las pruebas unitarias certificarán que cualquier documento descargado desde el sistema mantenga intacto su hash criptográfico para garantizar la equivalencia funcional ante auditorías de otras secretarías.

📌 Artículo / Fracción: [Artículo 79]
    Mandato Legal: La facultad de la autoridad para imponer sanciones prescribe en cinco años. Los términos son continuos desde que se cometió o cesó la falta.
    Requerimiento Técnico (Software): Motor de Reglas Anti-Prescripción. Cuando se registre un Acta de Visita con Infracciones, el sistema marcará un deadline estricto a 5 años exactos (calculado en días naturales). Se programará un dashboard de semaforización (Verde, Amarillo, Rojo) para la bandeja de Resoluciones Sancionatorias.
    Regla de Negocio / Criterio de Aceptación (QA): El sistema disparará alertas críticas al Órgano Interno de Control si detecta un expediente sancionatorio en estatus "En Integración" al que le resten menos de 30 días para alcanzar la barrera de los 5 años, y sugerirá su declaración de oficio de caducidad si sobrepasa la marca de tiempo,.

📌 Artículo / Fracción: [Artículo 83 y 85]
    Mandato Legal: Procedencia del recurso de revisión contra actos que pongan fin al procedimiento. Plazo de quince días a partir de que surta efectos la notificación,.
    Requerimiento Técnico (Software): En el panel de control del ciudadano ("Mis Trámites"), solo se mostrará la acción "Interponer Recurso de Revisión" en aquellos expedientes cuyo estatus final sea `Resolución Definitiva` (o equivalentes de fin de procedimiento). El botón de "Interponer Recurso" estará validado condicionalmente: `if currentDate <= (fechaSurteEfectosNotificacion + 15 días hábiles)` entonces habilitado, de lo contrario `disable`.
    Regla de Negocio / Criterio de Aceptación (QA): Es imposible por diseño UI/UX intentar apelar electrónicamente resoluciones que no estén notificadas legalmente o cuyo plazo preclusorio de 15 días haya caducado según el calendario de días hábiles del sistema.

📌 Artículo / Fracción: [Artículo 87, Párrafos Primero y Segundo]
    Mandato Legal: La interposición del recurso suspenderá la ejecución del acto si lo solicita el recurrente. La autoridad acordará la suspensión o denegación en cinco días, en cuyo defecto se entenderá otorgada la suspensión (Ficta),.
    Requerimiento Técnico (Software): Cuando un ciudadano envíe el formulario web de Recurso de Revisión, y active el switch (Toggle) `Solicitar Suspensión`, la Máquina de Estados cambiará el trámite a `Recurso - Evaluando Suspensión`. Un worker calculará un SLA de 5 días hábiles.
    Regla de Negocio / Criterio de Aceptación (QA): Si la autoridad no procesa el acuerdo rechazando la suspensión antes del cierre de los 5 días hábiles, el sistema mutará automáticamente el estado del expediente a `Suspensión de Ejecución Otorgada`, bloqueando permanentemente a las áreas operativas/multas para ejecutar coactivamente la resolución original.

📌 Artículo / Fracción: [Artículo 92, Párrafo Cuarto]
    Mandato Legal: Si la resolución del recurso ordena realizar un acto o reponer el procedimiento, deberá cumplirse en un plazo de cuatro meses,.
    Requerimiento Técnico (Software): Al seleccionar en el backend la resolución del recurso como "Modificar" u "Ordenar Reposición" (Art. 91 Fracc IV), el sistema generará automáticamente un "Sub-Trámite de Reposición" heredando los folios. Asignará un SLA inamovible de 120 días (4 meses) para el funcionario responsable original,.
    Regla de Negocio / Criterio de Aceptación (QA): El dashboard operativo mostrará como de máxima criticidad los expedientes en estatus de "Reposición por Revisión", escalando alarmas al superior jerárquico al rebasar el 75% del tiempo de los 4 meses para evitar desacatos a la superioridad.

***
