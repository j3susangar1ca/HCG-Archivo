# Lineamientos generales para regular la validación y registro de los instrumentos de control archivístico en México.

📌 **Artículo / Fracción:** [Artículo Tercero, Fracción IV]
**Mandato Legal:** Los Documentos de Comprobación Administrativa Inmediata (DCAI) no son fundamentales, su vigencia no excederá un año, no deberán transferirse al Archivo de Concentración y deben eliminarse.
**Requerimiento Técnico (Software):** El sistema debe incluir un tipo/etiqueta documental específico para "DCAI". Al clasificar un documento o expediente como DCAI, el sistema debe establecer un temporizador de vigencia máxima de 1 año (365 días) desde su creación. El backend debe bloquear a nivel de interfaz y base de datos cualquier intento de generar una boleta de transferencia primaria (hacia el Archivo de Concentración) para estos registros.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir que un registro clasificado como DCAI sea transferido al Archivo de Concentración. Una vez cumplido el año de vigencia, el sistema debe cambiar su estado a "Elegible para baja documental" e impedir la extensión de su vigencia.

📌 **Artículo / Fracción:** [Artículo Tercero, Fracción V]
**Mandato Legal:** Los Documentos de Apoyo Informativo no hacen expediente, no se integran a un expediente de archivo y no se consideran en la Ficha Técnica de Valoración Documental (FTVD).
**Requerimiento Técnico (Software):** Se requiere un catálogo de clasificación que incluya la categoría "Apoyo Informativo". La arquitectura debe impedir que los registros subidos bajo esta categoría se vinculen mediante llaves foráneas a la tabla de `Expedientes`. Estos documentos no deben aparecer en las consultas, reportes o módulos de generación de las FTVD.
**Regla de Negocio / Criterio de Aceptación (QA):** Al seleccionar un documento como "Apoyo Informativo", el botón o función de "Asociar a Expediente" debe deshabilitarse o arrojar un error de validación. 

📌 **Artículo / Fracción:** [Artículo Tercero, Fracción VI]
**Mandato Legal:** La Matriz de Análisis de Procesos es una herramienta para identificar, organizar y agrupar atribuciones y funciones para crear Secciones, Subsecciones, Series y Subseries documentales.
**Requerimiento Técnico (Software):** El sistema debe contar con un módulo de "Matriz de Análisis de Procesos" (CRUD). Cada registro en esta matriz (función/atribución) debe funcionar como el origen de datos (llave primaria/referencia) obligatorio para que un usuario administrador pueda dar de alta una nueva Sección, Subsección, Serie o Subserie en el Cuadro General de Clasificación Archivística (CGCA).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir la creación de una Serie o Subserie documental en el CGCA si no está vinculada previamente a un registro de función/atribución validado en la Matriz de Análisis de Procesos.

📌 **Artículo / Fracción:** [Artículo Cuarto]
**Mandato Legal:** Los Instrumentos de Control Archivístico deberán clasificar su conservación como permanente al tener valores secundarios.
**Requerimiento Técnico (Software):** En el módulo de valoración documental del sistema, al asignar "Valores Secundarios" (Evidencial, Testimonial, Informativo) a una Serie o Subserie, el backend debe autocompletar e inhabilitar la edición del campo "Plazo de Conservación Histórica" marcándolo automáticamente como "Permanente".
**Regla de Negocio / Criterio de Aceptación (QA):** Si una Serie tiene un check en cualquiera de los Valores Secundarios, es imposible configurar un destino final de eliminación o un plazo de conservación finito en el Archivo Histórico.

📌 **Artículo / Fracción:** [Artículo Sexto y Octavo]
**Mandato Legal:** Los instrumentos y la matriz deben ser producto del trabajo conjunto entre el Responsable del Área Coordinadora de Archivos (RACA), Unidades Administrativas Productoras, Responsables de Trámite (RAT), Concentración (RAC), Histórico (RAH) y el Grupo Interdisciplinario (GI).
**Requerimiento Técnico (Software):** El sistema debe implementar un motor de flujo de trabajo (Workflow) basado en roles (RBAC). La creación de la Matriz y del CGCA/CADIDO debe pasar por estados de revisión (Draft -> Revisión UAP -> Revisión RAT/RAC/RAH -> Validación RACA -> Aprobación GI). Se requiere trazabilidad (logs) de quién y cuándo aproxima o rechaza cada fase.
**Regla de Negocio / Criterio de Aceptación (QA):** Un Instrumento de Control Archivístico no puede cambiar su estado a "Aprobado" o "Vigente" sin que exista un registro de confirmación digital/firma por parte de todos los roles involucrados.

📌 **Artículo / Fracción:** [Artículo Séptimo]
**Mandato Legal:** El CGCA deberá reflejar la estructura archivística: Fondo, Sección, Serie (y niveles intermedios) sustentado en la Matriz de Procesos, y NO podrá contener actividades o tipos documentales en el nombre de la serie o subserie.
**Requerimiento Técnico (Software):** El diseño de la base de datos para el CGCA debe ser estrictamente jerárquico (Fondo -> Sección -> Serie -> Subserie). Además, debe existir un diccionario de validación de palabras prohibidas o una capa de revisión manual (QA workflow) que marque alertas si el campo "Nombre de la Serie" coincide con un catálogo de "Tipos Documentales" (ej. "oficios", "memorándums", "actividades") para bloquear su guardado.
**Regla de Negocio / Criterio de Aceptación (QA):** El registro en el CGCA debe respetar la jerarquía estructural obligatoria y arrojar un error de validación si un usuario intenta nombrar una serie con una nomenclatura catalogada como tipo documental.

📌 **Artículo / Fracción:** [Artículo Noveno]
**Mandato Legal:** Se deberá elaborar una FTVD por cada Serie y, en su caso, Subserie Documental, las cuales conformarán el Catálogo de Disposición Documental (CADIDO).
**Requerimiento Técnico (Software):** Debe existir una relación 1:1 estricta en la base de datos entre el registro de una Serie/Subserie activa en el CGCA y la creación de un objeto FTVD. El sistema debe compilar (mediante un Job o vista materializada) todas las FTVD aprobadas para generar dinámicamente el reporte completo del CADIDO.
**Regla de Negocio / Criterio de Aceptación (QA):** El CADIDO exportado por el sistema debe coincidir matemáticamente en número de Series y Subseries con las FTVD individuales registradas y aprobadas.

📌 **Artículo / Fracción:** [Artículo Décimo primero]
**Mandato Legal:** Cada FTVD debe tener un fundamento legal o normativo específico que sustente la creación de la Serie, de acuerdo con la matriz de procesos.
**Requerimiento Técnico (Software):** En el formulario de interfaz de usuario para la creación/edición de la FTVD, el campo "Fundamento Legal" debe ser marcado como obligatorio (`required=True`). Idealmente, este campo debe heredar automáticamente la justificación jurídica pre-cargada en la Matriz de Procesos asociada a esa Serie.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema bloqueará el guardado o envío a revisión de cualquier FTVD si el campo de "Fundamento Legal" se encuentra vacío o nulo.

📌 **Artículo / Fracción:** [Artículo Décimo segundo]
**Mandato Legal:** El destino final de las Series Documentales será referencial para fines del llenado de la FTVD; el destino final oficial requerirá una valoración documental secundaria.
**Requerimiento Técnico (Software):** El campo "Destino Final" en el módulo de la FTVD debe mostrarse en la UI con una etiqueta de estado "Referencial" (Draft/Propuesta). El backend no debe permitir que se ejecuten bajas o transferencias secundarias automatizadas basándose únicamente en este valor hasta que no exista un dictamen de "Valoración Secundaria" registrado en el sistema que actualice el estado a "Oficial".
**Regla de Negocio / Criterio de Aceptación (QA):** Si la serie tiene un Destino Final en estado "Referencial", los flujos automatizados de disposición documental en el archivo de concentración deben permanecer bloqueados.

📌 **Artículo / Fracción:** [Artículo Décimo sexto]
**Mandato Legal:** El Titular de la Unidad Administrativa deberá elaborar y firmar la FTVD; si es omiso, el RACA informará al GI para notificar al Órgano Interno de Control y Transparencia.
**Requerimiento Técnico (Software):** El sistema debe integrar firma electrónica avanzada o firma digital interna para el rol `Titular_Unidad_Administrativa` en el objeto FTVD. Debe existir un job (Cron) que monitoree el tiempo transcurrido desde la solicitud de firma. Si se supera el SLA configurado (omisión), el sistema disparará notificaciones automáticas (email/alertas in-app) al rol `RACA`, habilitando un botón para "Generar reporte de omisión a OIC y Transparencia".
**Regla de Negocio / Criterio de Aceptación (QA):** La FTVD no se considera "Formalizada" en base de datos hasta que cuente con el token de firma del Titular. Ante la inacción prolongada, el sistema debe registrar en bitácora (log) la notificación enviada al OIC.

📌 **Artículo / Fracción:** [Artículo Décimo octavo]
**Mandato Legal:** El Plazo de Conservación para el Archivo de Trámite será aplicable una vez que se determine la fecha de cierre del expediente de acuerdo con su gestión.
**Requerimiento Técnico (Software):** La lógica de negocio (Backend) que calcula las fechas de caducidad documental no debe iniciar el contador del plazo de conservación mientras el expediente esté en estado "Abierto". El evento disparador (Trigger) para comenzar a contar el tiempo de retención en Trámite debe ser el cambio de estado del expediente a "Cerrado" (`fecha_cierre_expediente`).
**Regla de Negocio / Criterio de Aceptación (QA):** Un expediente abierto de 2020 con un plazo de conservación de 3 años en trámite NO debe marcarse para transferencia en 2023; el contador de 3 años inicia únicamente a partir de que el usuario registra la "Fecha de Cierre".

📌 **Artículo / Fracción:** [Artículo Décimo noveno]
**Mandato Legal:** Los Plazos de Conservación y vigencias no deben exceder los 25 años. Excepción: Datos personales sensibles de conservación permanente por valor histórico se conservarán en concentración por 70 años con acceso restringido.
**Requerimiento Técnico (Software):** 
1. Validación estándar: La suma de `plazo_tramite` + `plazo_concentracion` debe ser `<= 25` años.
2. Override (Excepción): Si en la metadata de la serie se marca el flag `contiene_datos_sensibles = True` y `valor_historico = True`, el sistema ignorará la regla de 25 años, fijará obligatoriamente `plazo_concentracion = 70` años calculados a partir de la fecha de creación del documento, aplicará una etiqueta de seguridad `Restringido` (control de acceso limitando la visualización pública/general) y fijará el destino final como `Conservación Permanente`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe arrojar error si un usuario intenta poner 26 años de vigencia normal. Sin embargo, si marca la serie con "datos sensibles e histórico", el sistema debe forzar el almacenamiento en Concentración a 70 años y restringir los permisos de lectura de sus expedientes vinculados.

📌 **Artículo / Fracción:** [Artículo Vigésimo segundo]
**Mandato Legal:** Si no hay cuórum del GI para presentar los instrumentos, el RACA lo hará del conocimiento del Órgano Interno de Control con copia al resto del GI.
**Requerimiento Técnico (Software):** El módulo de "Sesiones del GI" debe permitir registrar la asistencia. Si la variable `asistencia_registrada` es menor a la requerida para `cuorum_minimo`, el sistema habilitará un botón de "Registrar Falta de Cuórum". Al pulsarlo, el backend autogenerará un oficio/comunicado y lo enviará vía correo electrónico (SMTP integrado) o API institucional al OIC, copiando a los usuarios con rol `GI`.
**Regla de Negocio / Criterio de Aceptación (QA):** Al declarar una sesión "Sin Cuórum", el flujo de aprobación de los Instrumentos se pausa y se verifica en los logs del sistema el envío exitoso de las notificaciones al OIC y a los integrantes del GI.

📌 **Artículo / Fracción:** [Artículo Vigésimo cuarto]
**Mandato Legal:** La validación de los instrumentos se aplicará a la producción documental en gestión y próxima a generarse. Su aplicación NO será retroactiva para la clasificación archivística.
**Requerimiento Técnico (Software):** El sistema debe manejar "Versionado" para el CGCA y el CADIDO (Ej. V1.0, V2.0). Los expedientes y documentos creados previamente deben conservar su relación (llave foránea) hacia la versión del cuadro de clasificación bajo la cual fueron creados. La nueva versión validada será la predeterminada solo para nuevas creaciones, sin alterar en cascada la estructura de los archivos históricos o cerrados.
**Regla de Negocio / Criterio de Aceptación (QA):** Al publicar una nueva versión del CGCA validada, los expedientes clasificados bajo la versión anterior mantienen sus claves originales intactas y el sistema no los re-clasifica automáticamente.

📌 **Artículo / Fracción:** [Artículo Vigésimo quinto]
**Mandato Legal:** La documentación producida antes y después de validar el CGCA y CADIDO debe pasar por el proceso de Valoración Documental Secundaria, sin excepción.
**Requerimiento Técnico (Software):** El ciclo de vida de todo expediente en el sistema (antiguo o nuevo) debe requerir un cambio de estado obligatorio llamado `Aprobado por Valoración Secundaria` antes de permitir su destino final (Eliminación o Transferencia Secundaria al Archivo Histórico). Esto implica una pasarela de validación ineludible en el frontend y backend.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe bloquear cualquier intento de dar de baja un expediente o transferirlo al Archivo Histórico si su registro no cuenta con el dictamen de valoración secundaria adjunto y validado.

---
📌 **Artículo / Fracción:** [Artículo Vigésimo sexto]
**Mandato Legal:** El Sujeto Obligado realizará los trámites de Registro y Validación de los Instrumentos de Control Archivístico ante la Instancia Competente, debiendo contar con el Acta de Sesión del GI.
**Requerimiento Técnico (Software):** El sistema debe contar con un módulo transaccional de "Solicitud de Validación". Para iniciar este flujo (cambio de estado de "Borrador" a "Enviado a Instancia Competente"), el backend debe requerir obligatoriamente la carga de un archivo digital (PDF firmado o XML) o la vinculación de un registro interno catalogado como "Acta de Sesión del Grupo Interdisciplinario (GI)".
**Regla de Negocio / Criterio de Aceptación (QA):** El botón de "Enviar Solicitud de Validación" debe permanecer deshabilitado y arrojar una excepción si no existe un documento validado y tipificado como "Acta de Sesión del GI" adjunto al paquete de envío.

📌 **Artículo / Fracción:** [Artículo Vigésimo séptimo]
**Mandato Legal:** La solicitud de Registro y Validación debe hacerse en el periodo de recepción que establezca la Instancia Competente.
**Requerimiento Técnico (Software):** El módulo de administración del sistema debe incluir un panel de configuración de "Ventanilla Digital" (Time-window setting) manejado por el rol de súper-administrador o Instancia Competente. Esto definirá variables de `fecha_inicio_recepcion` y `fecha_fin_recepcion`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema rechazará a nivel API cualquier petición de tipo POST/PUT para registrar nuevos instrumentos si el `timestamp` actual del servidor se encuentra fuera del rango definido para el periodo de recepción.

📌 **Artículo / Fracción:** [Artículo Vigésimo octavo]
**Mandato Legal:** La solicitud debe ser elaborada y signada por la Persona Responsable del Área Coordinadora de Archivos (RACA) indicando nombre del Sujeto Obligado, domicilio/correo y relación de anexos.
**Requerimiento Técnico (Software):** El sistema autogenerará un formulario (e-Form) que pre-cargará los datos institucionales (Nombre, Domicilio, Correo) desde la base de datos de configuración del tenant. La solicitud requerirá el uso de Firma Electrónica (Token/Certificado) exclusiva para el usuario con el rol `RACA`. El sistema generará automáticamente un listado (JSON/Array) con la relación de los anexos incluidos.
**Regla de Negocio / Criterio de Aceptación (QA):** La solicitud no podrá ser procesada si el payload de la firma electrónica no coincide con el identificador del usuario que ostente el rol activo de RACA. 

📌 **Artículo / Fracción:** [Artículo Vigésimo noveno]
**Mandato Legal:** La solicitud electrónica de manera directa a la Instancia Competente deberá generar un acuse de recibo, respetando los horarios de la Unidad de Correspondencia.
**Requerimiento Técnico (Software):** Al concretarse el envío por la ventanilla digital, el sistema generará automáticamente un "Acuse de Recibo" en formato PDF inmutable (usando librerías de reportes). Este acuse incluirá un folio único, hash criptográfico de la transacción y el `timestamp` exacto. Debe existir una configuración de "Horarios Hábiles"; si se envía fuera de horario, el timestamp oficial del acuse será el del minuto 1 del siguiente día/horario hábil.
**Regla de Negocio / Criterio de Aceptación (QA):** Todo envío exitoso debe retornar un folio de acuse. Si el envío ocurre a las 23:00 hrs y el horario de correspondencia cierra a las 18:00 hrs, el acuse debe marcarse con fecha del siguiente día hábil a la hora de apertura.

📌 **Artículo / Fracción:** [Artículo Trigésimo]
**Mandato Legal:** La solicitud de Registro original requiere 5 anexos obligatorios: I. CGCA y CADIDO, II. FTVD por serie/subserie, III. Declaratoria de Validación, IV. Acta de Sesión del GI, V. Oficios de conocimiento al GI.
**Requerimiento Técnico (Software):** En el flujo de "Nueva Solicitud", la interfaz de usuario (UI) presentará un checklist de carga estricto con 5 slots (buckets). El backend validará que los slots I y II estén vinculados a los datos generados dentro del mismo sistema, mientras que los slots III, IV y V requerirán un documento digital firmado.
**Regla de Negocio / Criterio de Aceptación (QA):** Es imposible enviar la solicitud si el arreglo de `anexos_cargados` no tiene longitud de 5 y cumple con los tipos MIME y firmas requeridas.

📌 **Artículo / Fracción:** [Artículo Trigésimo primero]
**Mandato Legal:** Para actualización de Instrumentos ya validados, los anexos cambian a: I. FTVD actualizadas, II. Minuta de trabajo con UAP, III. CGCA y CADIDO actualizados, IV. Declaratoria, V. Acta GI, VI. Oficios conocimiento GI.
**Requerimiento Técnico (Software):** El sistema debe diferenciar flujos de trabajo (Workflows). Al seleccionar el tipo de trámite "Actualización", el frontend mutará para exigir estos 6 nuevos slots documentales, habilitando un campo adicional específico para la carga de la "Minuta de trabajo con Unidades Administrativas Productoras".
**Regla de Negocio / Criterio de Aceptación (QA):** Si el tenant (Sujeto Obligado) ya cuenta con el flag `instrumentos_validados = True` en la BD, el sistema debe enrutar automáticamente al usuario al flujo de "Actualización" y exigir los 6 anexos descritos, denegando el flujo de "Nueva Solicitud".

📌 **Artículo / Fracción:** [Artículo Trigésimo segundo]
**Mandato Legal:** Solamente cuando se trate de actualización de los Instrumentos de Control Archivístico, podrá modificarse la hoja de cierre.
**Requerimiento Técnico (Software):** A nivel de permisos y renderizado (Frontend/Backend), el componente que gestiona la "Hoja de Cierre" (totales, fechas, firmas finales) debe tener el atributo `readonly = True` para registros iniciales. Este atributo cambiará dinámicamente a `False` exclusivamente si el `transaction_type` está definido como `UPDATE` (Actualización).
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe lanzar un error 403 (Forbidden) si se recibe un intento de modificación (PATCH/PUT) a los campos de la hoja de cierre durante un proceso de registro de primera vez.

📌 **Artículo / Fracción:** [Artículo Trigésimo tercero]
**Mandato Legal:** La solicitud podrá ser devuelta si: no está firmada por el RACA, faltan anexos, o no cumple criterios técnicos.
**Requerimiento Técnico (Software):** El módulo de la Instancia Competente (Revisor) debe contar con un botón de "Devolución" que exija seleccionar una de estas causales desde un menú desplegable. El backend deberá pre-validar las causales I (Firma RACA) y II (Anexos) de manera automatizada antes de que el revisor humano intervenga.
**Regla de Negocio / Criterio de Aceptación (QA):** Si la solicitud carece de la firma digital de RACA o le falta un anexo, el sistema no debería siquiera colocarla en la bandeja del Revisor; debe autodevolverla con estado `Devuelto por Sistema`.

📌 **Artículo / Fracción:** [Artículo Trigésimo cuarto]
**Mandato Legal:** Causales de improcedencia: formato FTVD modificado, omisión de leyendas inicial/final, totales de series en hoja de cierre no coinciden, FTVD repiten fundamento, o no hay coincidencia FTVD vs CGCA/CADIDO.
**Requerimiento Técnico (Software):** Se requiere construir un motor de validación (QA automatizado) previo al envío:
1. Bloqueo de edición a la estructura del formato FTVD.
2. Campos obligatorios para `leyenda_inicial` y `leyenda_final`.
3. Función de conteo matemático: `count(series_ftvd) == series_hoja_cierre`.
4. Restricción UNIQUE en base de datos para la combinación `(id_serie, fundamento_legal)` o advertencias de duplicidad.
5. Validación cruzada de llaves: Todo `id_serie` en el CADIDO debe tener un `id_serie` idéntico y con mismos atributos en las tablas FTVD y CGCA.
**Regla de Negocio / Criterio de Aceptación (QA):** El compilador de los instrumentos rechazará la generación de la versión final si la sumatoria de series en la hoja de cierre difiere en 1 sola unidad respecto a las FTVD individuales, o si detecta discrepancias en los nombres de las series entre la FTVD y el CGCA.

📌 **Artículo / Fracción:** [Artículo Trigésimo quinto]
**Mandato Legal:** Resoluciones posibles: Dictamen Procedente (Oficio y Dictamen de validación) u Oficio Improcedente (informando inconsistencias).
**Requerimiento Técnico (Software):** El dashboard de resolución para la Instancia Competente tendrá dos acciones terminales: "Aprobar (Procedente)" o "Rechazar (Improcedente)". Ambas requerirán la carga de un archivo PDF firmado. Si selecciona "Improcedente", se habilitará un campo de texto enriquecido obligatorio para detallar las `inconsistencias_encontradas`.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema cambiará el estado del instrumento a `Vigente` solo si la resolución es "Procedente" y se han adjuntado los hashes de los oficios correspondientes.

📌 **Artículo / Fracción:** [Artículo Trigésimo sexto]
**Mandato Legal:** El Sujeto Obligado tendrá un plazo de 30 días hábiles a partir del día siguiente de la recepción del Oficio de Improcedencia para atender observaciones.
**Requerimiento Técnico (Software):** El sistema debe incorporar un Cron Job (tarea programada) y un calendario de "Días Hábiles" (excluyendo fines de semana y feriados oficiales). Al dictarse "Improcedente", se disparará un temporizador (`countdown_dias_habiles = 30`). La UI del Sujeto Obligado mostrará un contador regresivo visible.
**Regla de Negocio / Criterio de Aceptación (QA):** El contador debe decrementar solo en días hábiles. Al cargar y enviar las correcciones, el cronómetro debe pausarse y registrar el tiempo restante.

📌 **Artículo / Fracción:** [Artículo Trigésimo octavo]
**Mandato Legal:** Si no se atienden observaciones en el plazo de 30 días, el trámite se cierra automáticamente sin necesidad de notificar, debiendo iniciar de nuevo.
**Requerimiento Técnico (Software):** El Cron Job mencionado anteriormente evaluará diariamente los trámites en estado "Improcedente". Si la variable `countdown_dias_habiles` llega a `0`, el motor de base de datos ejecutará un procedimiento almacenado que cambiará el estado del trámite a `Cancelado por Caducidad`. Se bloqueará la edición de ese ticket en particular.
**Regla de Negocio / Criterio de Aceptación (QA):** Un trámite cuyo contador ha llegado a 0 no podrá reactivarse. El usuario (RACA) deberá iniciar el proceso creando una nueva solicitud con un nuevo folio de seguimiento.

📌 **Artículo / Fracción:** [Artículo Trigésimo noveno]
**Mandato Legal:** Cuando el Sujeto Obligado no modifique su CGCA y CADIDO validados (ante un requerimiento o ciclo), informará a la Instancia sin necesidad de respuesta.
**Requerimiento Técnico (Software):** En el panel del RACA debe existir una función denominada "Declaratoria de No Modificación" (o similar). Al ejecutarla, se creará un registro de solo lectura (Notificación) dirigido a la Instancia Competente, que cambiará el estado de la revisión periódica a `Ratificado sin Cambios`.
**Regla de Negocio / Criterio de Aceptación (QA):** Al enviar la declaratoria de no modificación, el sistema no detonará flujo de revisión para la Instancia Competente, sino que únicamente lo registrará en la bitácora de cumplimiento (Log de Auditoría).

📌 **Artículo / Fracción:** [Artículo Cuadragésimo]
**Mandato Legal:** El CADIDO deberá contar con un listado de DCAI (Documentos de Comprobación Administrativa Inmediata) integrado después de la hoja de cierre.
**Requerimiento Técnico (Software):** El generador del documento final (PDF Engine) del CADIDO debe ensamblar los componentes en un orden estricto: [Páginas de Series] -> [Hoja de Cierre (totales y firmas)] -> [Página Anexo: Listado DCAI].
**Regla de Negocio / Criterio de Aceptación (QA):** Al exportar o previsualizar el CADIDO, las tablas que contienen el listado de DCAI jamás deben aparecer antes de la hoja de firmas y cierre; deben insertarse como apéndice final.

📌 **Artículo / Fracción:** [Artículo Cuadragésimo segundo]
**Mandato Legal:** Si no hay CADIDO validado, el listado DCAI puede actualizarse enviando solicitud firmada por RACA anexando Acta de Sesión del GI.
**Requerimiento Técnico (Software):** El sistema debe permitir una "ruta de excepción" (Bypass workflow). El módulo de DCAI debe tener vida independiente: permitir su actualización y envío a validación usando la firma del RACA y adjuntando el Acta del GI, sin bloquearse por la condición de que el CADIDO maestro esté en estado "Pendiente" o "Borrador".
**Regla de Negocio / Criterio de Aceptación (QA):** El software debe permitir el trámite de actualización del listado DCAI independientemente de si la variable `cadido_validado` es `True` o `False`.

📌 **Artículo / Fracción:** [Artículo Cuadragésimo tercero]
**Mandato Legal:** Avisar al GI sobre la eliminación de DCAI no exime de responsabilidades sobre su custodia o posibles efectos.
**Requerimiento Técnico (Software):** En el módulo de Disposición Documental, cuando el usuario proceda a ejecutar la baja/eliminación física de un DCAI, el sistema mostrará un pop-up o Modal de confirmación con un *Disclaimer* legal (texto inalterable) sobre responsabilidades civiles/administrativas, requiriendo un Checkbox obligatorio de "Comprendo y asumo la responsabilidad". El sistema generará una alerta automática (correo/in-app) al GI informando la acción.
**Regla de Negocio / Criterio de Aceptación (QA):** Ningún registro de DCAI puede eliminarse de la base de datos sin antes: 1) Activar el log de la alerta al GI, y 2) Guardar en base de datos quién aceptó los términos de responsabilidad.

📌 **Artículo / Fracción:** [Transitorio Segundo]
**Mandato Legal:** Sujetos con CADIDO validado pero que carezcan de FTVD de sus series comunes deberán elaborarlas.
**Requerimiento Técnico (Software):** El sistema debe correr un script de auditoría en la inicialización (o tener un Dashboard de *Health Check* archivístico). Hará un `LEFT JOIN` entre el catálogo maestro de "Series Comunes" (dictado por AGN/Instancia competente) y las FTVD existentes en el tenant. Si detecta series comunes sin FTVD asociada, generará una "Alerta Crítica de Cumplimiento" en el panel del RACA.
**Regla de Negocio / Criterio de Aceptación (QA):** Si un ente tiene `cadido_validado = True` pero faltan FTVD de series comunes obligatorias, el sistema bloqueará la emisión de nuevas transferencias primarias para esas series hasta que la FTVD sea creada y formalizada.

📌 **Artículo / Fracción:** [Transitorio Tercero]
**Mandato Legal:** Obligación de transparencia: publicar instrumentos actualizados y validados en portales de internet y Plataforma Nacional de Transparencia (PNT).
**Requerimiento Técnico (Software):** El sistema debe contar con un módulo de "Datos Abiertos / Transparencia" que ofrezca dos funciones:
1. API REST pública (End-points) de solo lectura que exponga los JSON del CGCA y CADIDO validados.
2. Exportador automático a formatos abiertos (CSV, Excel, PDF versión pública) mapeados estrictamente con el esquema exigido por la Plataforma Nacional de Transparencia.
**Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe ser capaz de exportar el CADIDO y CGCA en un formato que censure automáticamente campos clasificados, generando un archivo compatible con las plantillas de carga masiva de la PNT.

📌 **Artículo / Fracción:** [Transitorio Séptimo]
**Mandato Legal:** Los formatos enunciados en los Lineamientos podrán descargarse en la Plataforma del Sistema Nacional de Archivos.
**Requerimiento Técnico (Software):** El frontend del sistema debe contar con un panel de "Recursos" o "Formatos Oficiales" que contenga hipervínculos directos a las URL oficiales de la Plataforma del SNA, o en su defecto, alojar localmente las plantillas editables (Word/Excel) para CGCA, CADIDO y FTVD.
**Regla de Negocio / Criterio de Aceptación (QA):** El usuario debe poder descargar las plantillas vacías en cualquier momento para trabajo *offline* sin requerir permisos especiales ni roles avanzados.
