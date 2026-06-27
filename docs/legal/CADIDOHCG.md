# Catálogo de Disposición Documental (CADIDO) 2026 del Hospital Civil de Guadalajara,

📌 **Apartado / Fracción: [I. Introducción y Objetivo General]**
*   **Mandato Legal:** Regular el valor documental, los plazos de conservación y las vigencias para facilitar la circulación de los documentos de los archivos de trámite, su transferencia controlada al archivo de concentración, así como su destino final (conservación permanente o eliminación autorizada).
*   **Requerimiento Técnico (Software):** 
    *   **Backend / Flujos de Trabajo:** El sistema debe implementar un motor de flujo de estados (State Machine) para el ciclo vital del expediente. Los estados obligatorios mínimos son: `ARCHIVO_TRAMITE`, `TRANSFERENCIA_PRIMARIA_EN_PROCESO`, `ARCHIVO_CONCENTRACION`, `TRANSFERENCIA_SECUNDARIA_EN_PROCESO`, `BAJA_DOCUMENTAL` y `ARCHIVO_HISTORICO`.
    *   **Logs / Seguridad:** Cada transición de estado debe registrarse inmutablemente en una tabla de auditoría (Audit Trail) capturando: ID de usuario, Timestamp, Estado Anterior, Estado Nuevo y Firma Electrónica (Hash del certificado) del responsable de la transferencia.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir cambiar el estado de un expediente directamente de `ARCHIVO_TRAMITE` a `BAJA_DOCUMENTAL` a menos que sea un documento de Comprobación Administrativa Inmediata expresamente tipificado. Toda transferencia debe requerir confirmación (doble validación) del área remitente y el área receptora.

📌 **Apartado / Fracción: [III. Ámbito de Aplicación]**
*   **Mandato Legal:** Será de aplicación para todo el personal que participa en la producción, organización y conservación de los documentos... correspondiente a todas las Unidades Administrativas del OPD Hospital Civil de Guadalajara.
*   **Requerimiento Técnico (Software):** 
    *   **Base de Datos / IAM (Identity and Access Management):** El sistema debe contemplar una arquitectura multi-inquilino (Multi-tenant) lógica o un modelo de Control de Acceso Basado en Roles (RBAC) estricto. La tabla `Usuarios` debe tener una llave foránea `id_unidad_administrativa`.
    *   **Frontend:** La interfaz de usuario debe ocultar/mostrar los expedientes basándose en el ID de la unidad administrativa del usuario logueado. 
*   **Regla de Negocio / Criterio de Aceptación (QA):** Un usuario con rol de "Productor" asignado a la Unidad Administrativa "A" NO debe tener permisos de lectura, escritura o modificación sobre los expedientes generados por la Unidad Administrativa "B", a menos que exista un permiso explícito de "Consulta Inter-unidades" registrado por un administrador.

📌 **Apartado / Fracción: [IV. Metodología de Elaboración - Primera Etapa (Identificación)]**
*   **Mandato Legal:** Elaboración del Cuadro General de Clasificación Archivística (CGCA) basado en: Secciones, Subsecciones, Series y Subseries documentales.
*   **Requerimiento Técnico (Software):** 
    *   **Base de Datos:** Se requiere diseñar el core relacional (Catálogo de Tipologías). Tablas requeridas: `Fondos` (1) -> (N) `Secciones` (1) -> (N) `Subsecciones` (1) -> (N) `Series` (1) -> (N) `Subseries`. 
    *   **Restricciones:** Uso de claves alfanuméricas estructuradas (Ej. `11C.03.03.01`) con validación RegEx en el backend para forzar la nomenclatura institucional.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir la creación de un nuevo Expediente si este no está vinculado algorítmicamente y de forma obligatoria (Foreign Key constraints) a una Serie o Subserie documental previamente activa en el catálogo maestro (CGCA).

📌 **Apartado / Fracción: [IV. Metodología de Elaboración - Cuarta Etapa (Control) - Párrafo Final]**
*   **Mandato Legal:** “El plazo de conservación para archivo de Trámite será aplicable una vez el área Productora determine, cerrar el expediente de conformidad con su gestión, trámite o procedimiento”.
*   **Requerimiento Técnico (Software):** 
    *   **Backend / Cron Jobs:** El temporizador (countdown) para el cumplimiento de los años de retención NO debe iniciar en el momento de la creación del documento.
    *   **Frontend / UI:** Debe existir un botón/evento crítico denominado `Cerrar Expediente`. 
    *   **Base de Datos:** La tabla `Expedientes` debe incluir los campos `fecha_creacion` (Timestamp) y `fecha_cierre` (Timestamp nulo por defecto). 
*   **Regla de Negocio / Criterio de Aceptación (QA):** El cron job diario de vencimientos del sistema SOLO comenzará a sumar tiempo a la vigencia de Archivo de Trámite si el campo `fecha_cierre` tiene un valor `NOT NULL`.

📌 **Apartado / Fracción: [V. Instructivo de Uso - Numerales 1, 2, 3 y 4 (Fondo a Subserie)]**
*   **Mandato Legal:** Registro estandarizado de metadatos estructurales: Fondo (Hospital Civil de Guadalajara), Código, Sección, Serie, Subserie y Descripción.
*   **Requerimiento Técnico (Software):** 
    *   **UI/UX:** Al dar de alta un expediente, el formulario debe implementar cascadas condicionales (Dropdowns enlazados). Al seleccionar una Sección, el dropdown de Serie debe filtrar dinámicamente solo aquellas que pertenezcan a dicha Sección mediante llamadas AJAX/Fetch.
    *   **Metadatos Estrictos:** El `Código` de la serie debe auto-generarse y no ser un campo de texto libre para el usuario final, evitando errores de dedo (ej. concatenando ID Sección + ID Serie).
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe rechazar (HTTP 400 Bad Request) cualquier intento de inserción de un expediente que no contenga el árbol de clasificación completo de acuerdo al catálogo cargado en base de datos.

📌 **Apartado / Fracción: [V. Instructivo de Uso - Numeral 5 (Vigencia Documental)]**
*   **Mandato Legal:** Determinar el Valor Primario (Administrativo, Jurídico/Legal, Fiscal/Contable) y el Valor Secundario (Informativo, Testimonial, Evidencial) de las series.
*   **Requerimiento Técnico (Software):** 
    *   **Base de Datos:** La entidad `SerieDocumental` debe poseer atributos booleanos independientes: `es_administrativo`, `es_juridico`, `es_fiscal`, `es_informativo`, `es_testimonial`, `es_evidencial`. 
    *   **Backend:** Validación de integridad lógica: Un expediente cerrado debe heredar automáticamente estos atributos desde su Serie padre para congelar sus metadatos (en caso de que la norma cambie a futuro, el expediente cerrado mantiene los valores vigentes al momento de su cierre).
*   **Regla de Negocio / Criterio de Aceptación (QA):** Una Serie Documental debe tener configurado en el sistema AL MENOS un Valor Primario en `TRUE` para que pueda ser autorizada y habilitada en el entorno de producción para el registro de documentos.

📌 **Apartado / Fracción: [V. Instructivo de Uso - Numeral 6 (Plazos de Conservación)]**
*   **Mandato Legal:** Configurar los años en Archivo de Trámite (AT), años en Archivo de Concentración (AC) y la Vigencia Total (Total = AT + AC).
*   **Requerimiento Técnico (Software):** 
    *   **Diseño de DB:** Campos `plazo_at_anios` (Int) y `plazo_ac_anios` (Int) en la tabla `Series`.
    *   **Backend:** El sistema debe calcular programáticamente `vigencia_total = plazo_at_anios + plazo_ac_anios`. Debe existir un microservicio (Worker) ejecutándose cada 24 horas que evalúe: `Si (Fecha Actual - fecha_cierre_expediente) >= plazo_at_anios`, entonces generar una "Alerta de Transferencia Primaria Pendiente".
*   **Regla de Negocio / Criterio de Aceptación (QA):** El campo Vigencia Total NO será editable en el frontend. Su valor será exclusivamente una proyección matemática de lectura (Read-only) calculada siempre como la suma exacta de Archivo de Trámite + Archivo de Concentración.

📌 **Apartado / Fracción: [V. Instructivo de Uso - Numeral 8 (Técnicas de Selección)]**
*   **Mandato Legal:** Indicar disposición final: Eliminación, Conservación (Archivo Histórico) o Muestreo. "En los casos donde se identifique la técnica... muestreo, debe indicar el método de muestreo, el porcentaje a conservar y el procedimiento".
*   **Requerimiento Técnico (Software):** 
    *   **Backend:** En la definición del CADIDO, la tabla `Series` tendrá el campo `tipo_seleccion` (Enum: `ELIMINACION`, `CONSERVACION`, `MUESTREO`).
    *   **Validación de Formulario:** Si `tipo_seleccion` == `MUESTREO`, los campos de base de datos `muestreo_metodo` (VARCHAR) y `muestreo_porcentaje` (DECIMAL) pasan a requerir restricción de esquema `NOT NULL`.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si un administrador configura una serie para "Muestreo" y envía la petición sin especificar el porcentaje y método exacto, el API debe devolver un error de validación de negocio y no permitir guardar el catálogo.

📌 **Apartado / Fracción: [V. Instructivo de Uso - Numeral 9 (Acceso)]**
*   **Mandato Legal:** Las condiciones de acceso a la Serie Documental son: Pública, Reservada o Confidencial, en estricto apego a la Ley de Transparencia y Acceso a la Información Pública del Estado de Jalisco.
*   **Requerimiento Técnico (Software):** 
    *   **Capa de Seguridad / Middleware:** Se debe inyectar un *Access Control List (ACL)* intermedio. 
    *   **Base de datos:** Campo `clasificacion_informacion` (Enum: `PUBLICA`, `RESERVADA`, `CONFIDENCIAL`).
    *   **Regla de Criptografía (Sugerida):** Para expedientes marcados como `CONFIDENCIAL` (Ej. Datos Personales y/o de Salud), los documentos PDF y anexos almacenados en el servidor/S3 deben contar con cifrado en reposo (Encryption at Rest - AES-256).
*   **Regla de Negocio / Criterio de Aceptación (QA):** Un usuario de consulta general puede hacer peticiones GET a expedientes marcados como "Pública". Si hace una petición GET a un expediente "Reservado" o "Confidencial" sin tener privilegios específicos de la unidad de Transparencia o ser el titular de los datos, el sistema debe arrojar un error HTTP 403 Forbidden y generar una alerta de auditoría por "Intento de acceso no autorizado".

📌 **Apartado / Fracción: [VI. Relación de categorías de agrupamiento... - Tabla Maestra de Catálogo]**
*   **Mandato Legal:** El documento normativo lista exactamente 18 Secciones, 25 Subsecciones, 211 Series y 32 Subseries documentales con sus valores primarios (A, J/L, F/C), secundarios (I, T, E), plazos de conservación (AT, AC, TOTAL), histórico (SI/NO), técnicas de selección (E, C, M) y niveles de acceso (P, R, C). [Ej. Serie 1C.01.00.06 Juicios: AT 1 año, AC 11 años, Total 12 años].
*   **Requerimiento Técnico (Software):** 
    *   **Base de Datos / Migraciones (Seeders):** El sistema requiere un *Database Seeder* (script de inicialización) que inyecte inmutablemente esta matriz exacta de 211+ filas en las tablas maestras `Secciones`, `Series` y `Subseries`. 
    *   **Backend:** Los parámetros de vigencia (`plazo_at`, `plazo_ac`) y acceso de cada serie deben cargarse como constantes no modificables por el usuario final.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir que ningún usuario (ni siquiera con rol de Administrador de Archivo) modifique desde el frontend los años de retención ni las técnicas de selección predefinidas en este catálogo. Cualquier cambio en estas reglas de negocio requerirá una actualización de versión de la base de datos (Migration) respaldada por un nuevo dictamen legal.

📌 **Apartado / Fracción: [Párrafo Final del Catálogo / Numeralia de Cierre]**
*   **Mandato Legal:** “El presente Catálogo de Disposición Documental consta de 18 Secciones (16 Comunes y 2 Sustantivas), 25 Subsecciones (22 Comunes y 3 Sustantivas), 211 Series (183 Comunes y 28 Sustantivas), 32 Subseries (19 Comunes y 13 Sustantivas).”
*   **Requerimiento Técnico (Software):** 
    *   **Módulo de Auditoría (Dashboard):** El sistema debe contar con un monitor de integridad (Health Check) en el panel de control del Coordinador de Archivos que realice un `COUNT(*)` en tiempo real de la base de datos para verificar que la taxonomía activa coincida exactamente con estos números.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si la consulta a la base de datos activa arroja un conteo diferente a 211 Series o 18 Secciones, el sistema debe disparar una alerta crítica de "Desviación Normativa de Taxonomía" y bloquear la creación de nuevos expedientes en las ramas huérfanas hasta que se audite la base de datos.

📌 **Apartado / Fracción: [I. Listado de Documentos de Comprobación Administrativa Inmediata - Tipologías 1 al 18]**
*   **Mandato Legal:** Tipologías específicas como "Copias de comprobantes de pago", "Formatos obsoletos", "Copias simples de pases de salida", etc., tienen una vigencia obligatoria estricta de 1 año en Archivo de Trámite.
*   **Requerimiento Técnico (Software):** 
    *   **Frontend / UI:** En la pantalla de digitalización o carga de documentos, debe existir un Checkbox o Toggle de marcado rápido: `[ ] Es Documento de Comprobación Administrativa Inmediata`. Si se activa, debe desplegar un *Dropdown* bloqueado únicamente a estas 18 tipologías.
    *   **Backend:** Al marcar este flag (`es_comprobacion_inmediata = TRUE`), el backend debe ignorar la herencia de retención de la Serie padre y sobrescribir los metadatos de tiempo a: `plazo_at_anios = 1` y `plazo_ac_anios = 0`.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si un documento es etiquetado como "Comprobación Administrativa Inmediata", el sistema FORZARÁ matemáticamente su fecha de caducidad a exactamente 365 días desde su fecha de registro, bloqueando cualquier intento del usuario de extender o reducir este plazo.

📌 **Apartado / Fracción: [I. Listado de Documentos de Comprobación Administrativa Inmediata - Párrafo Final]**
*   **Mandato Legal:** Estos documentos "no se transfieren al archivo de concentración como expedientes de archivo... concluida su vigencia administrativa se informará al archivo de concentración para su traslado y eliminación."
*   **Requerimiento Técnico (Software):** 
    *   **Motor de Flujos (State Machine):** Se debe crear un flujo de trabajo asíncrono excepcional. El camino lógico para estos registros omitirá el nodo de estado `ARCHIVO_CONCENTRACION`.
    *   **Microservicio de Alertas:** Al cumplirse el año de vigencia, el cron job no generará una alerta de "Transferencia Primaria", sino que generará y enviará un reporte automatizado al rol "Responsable de Archivo de Concentración" notificando la lista de documentos listos para purga/eliminación.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema debe rechazar (HTTP 422 Unprocessable Entity) cualquier petición de la API que intente cambiar el estado de un Documento de Comprobación Inmediata de `ARCHIVO_TRAMITE` a `TRANSFERENCIA_PRIMARIA_EN_PROCESO`. El único salto de estado permitido será directo a `BAJA_DOCUMENTAL_APROBADA`.

📌 **Apartado / Fracción: [Definiciones - Conservación]**
*   **Mandato Legal:** Acciones que tienen por objeto garantizar la transmisión del documento en el mismo aspecto -forma, contenido- evitando la alteración de sus materiales.
*   **Requerimiento Técnico (Software):** 
    *   **Arquitectura de Almacenamiento (Storage):** Para garantizar que la "forma y contenido" no sean alterados en el tiempo (Preservación Digital), el repositorio de almacenamiento (Ej. AWS S3, Azure Blob) debe configurarse con políticas de inmutabilidad (WORM - Write Once, Read Many). 
    *   **Criptografía:** El backend generará un Hash (SHA-256) del documento binario al momento de su carga y lo guardará en la base de datos. 
*   **Regla de Negocio / Criterio de Aceptación (QA):** Cada vez que un usuario solicite descargar o visualizar un documento, el sistema recalculará el Hash en segundo plano. Si el Hash actual difiere del almacenado originalmente, el documento se marcará con una bandera roja de "Integridad Comprometida" en la UI de auditoría, impidiendo su uso como evidencia legal.

📌 **Apartado / Fracción: [Definiciones - Destino Final]**
*   **Mandato Legal:** Determinación de eliminación o preservación en un Archivo Histórico... para someter a consideración del Grupo Interdisciplinario, cuyos productos son el Inventario de Baja Documental y el Inventario de Transferencia Secundaria.
*   **Requerimiento Técnico (Software):** 
    *   **Módulo de Reportes / PDF Generation:** El sistema debe contar con un generador automático de PDFs paramétricos. Al solicitar una Baja o una Transferencia Secundaria, el sistema tomará todos los expedientes en ese lote y renderizará automáticamente el formato normativo correspondiente ("Inventario de Baja" o "Inventario de Transferencia").
    *   **Firmas Electrónicas (PKI):** El documento generado requerirá la inyección de una e-firma avanzada (con token/certificado digital) por parte de los tres actores involucrados: Unidad Productora, Archivo de Concentración y Área Coordinadora de Archivos.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Un lote de expedientes NO cambiará su estado final a `BAJA_COMPLETADA` o `ARCHIVO_HISTORICO` hasta que el motor de firmas del sistema registre de manera exitosa los tres tokens criptográficos exigidos en el "Inventario" generado. Faltando una sola firma, el flujo permanecerá en estado `PENDIENTE_DE_VALIDACION`.



