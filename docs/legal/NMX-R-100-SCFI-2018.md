# Norma Mexicana NMX-R-100-SCFI-2018 (Lineamientos para la Preservación de Acervos Documentales)

***

📌 **Numeral: 5.1 Generalidades (Políticas de preservación)**
*   **Mandato Legal:** "Coadyuvar en las actividades de adquisición y descarte que se realizan en la institución mediante la valoración del estado de conservación de los documentos".
*   **Requerimiento Técnico (Software):** El sistema debe contar con un módulo intermedio de "Valoración de Conservación" incrustado en el flujo de trabajo (Workflow) de alta (Ingreso/Adquisición) y baja documental (Descarte). La Base de Datos requerirá una tabla relacionada `estado_conservacion` que debe ser llenada de forma obligatoria por un perfil autorizado antes de que el registro cambie a un estado definitivo.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir que un expediente pase al estatus `ACTIVO_EN_ACERVO` o `BAJA_DOCUMENTAL` si la variable booleana `valoracion_conservacion_completada` es `FALSE`.

📌 **Numeral: 5.2.2 Almacenamiento**
*   **Mandato Legal:** "Los documentos de nuevo ingreso se deben revisar previo a su almacenamiento en los depósitos a fin de identificar posibles riesgos para el resto del acervo".
*   **Requerimiento Técnico (Software):** Creación de un "Buffer Topográfico" (ubicación topográfica virtual de Cuarentena). Al dar de alta un documento, el sistema lo asignará automáticamente a esta zona virtual/física de aislamiento. Se debe desarrollar una interfaz tipo "Checklist de Riesgos" (hongos, humedad, plagas) que debe ser llenada y firmada electrónicamente por el responsable.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE bloquear la asignación de una signatura topográfica de depósito definitivo si el checklist de "Revisión de Riesgos de Nuevo Ingreso" no ha sido completado y aprobado en la plataforma.

📌 **Numeral: 5.2.3 Monitoreo y control de las condiciones ambientales**
*   **Mandato Legal:** "Se deben monitorear y controlar permanentemente las condiciones ambientales, HR (Humedad Relativa) y T (Temperatura), de las áreas de consulta, almacenamiento, exhibición, tránsito".
*   **Requerimiento Técnico (Software):** Desarrollo de una API (REST o GraphQL) para la ingesta automatizada de telemetría IoT proveniente de dataloggers instalados en el archivo físico,. Los datos deben almacenarse en una Base de Datos de Series de Tiempo (ej. InfluxDB o TimescaleDB) para optimizar consultas por fecha y ubicación topográfica.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE recibir, procesar y almacenar de forma ininterrumpida las tramas de datos de Temperatura y Humedad, garantizando que cada registro esté vinculado al identificador único (UUID) de la sala o área específica.

📌 **Numeral: 5.2.4 Mantenimiento del acervo**
*   **Mandato Legal:** "Establecimiento y seguimiento de un programa integral de mantenimiento de las instalaciones y la limpieza periódica de los depósitos, así como impulsar un programa de manejo integral de plagas".
*   **Requerimiento Técnico (Software):** Desarrollo de un submódulo de *Facility Management* mediante tareas CRON (programadas). El sistema gestionará un calendario automatizado que generará tickets o incidentes (Issues) de mantenimiento, limpieza y control de plagas. 
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE escalar automáticamente una alerta (Push/Notificación) al nivel gerencial si un ticket de la categoría `Control de Plagas` excede su fecha límite (`Due Date`) sin tener un reporte de ejecución cargado en el sistema.

📌 **Numeral: 5.2.5 Manejo y uso del acervo**
*   **Mandato Legal:** "Considerar el estado de conservación de los documentos para la toma de decisiones durante su manejo y uso".
*   **Requerimiento Técnico (Software):** En el Frontend (Catálogo de consulta Pública/Interna), el botón para solicitar el "Préstamo Físico" debe tener un *Conditional Rendering* que lea desde el Backend el último estado de conservación registrado para la unidad documental (Ej. Óptimo, Frágil, Deteriorado).
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir la creación de un carrito de solicitud o ticket de préstamo físico si el documento tiene la etiqueta de conservación `ESTADO_CRITICO` o `FRAGIL`. En su lugar, debe mostrar una alerta denegando la acción.

📌 **Numeral: 5.2.6 Reprografía**
*   **Mandato Legal:** "Las políticas de reprografía... deben constituir una estrategia viable para incrementar el acceso y una medida de conservación al reducir la manipulación, especialmente en el caso de documentos vulnerables".
*   **Requerimiento Técnico (Software):** Integración de una lógica de redirección. El sistema conectará la tabla de `Documentos_Físicos` con la tabla de `Objetos_Digitales`. Si el objeto físico está marcado como "Vulnerable" pero posee un objeto digital (PDF/TIF), el visor web lo servirá automáticamente.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si la variable `requiere_reprografia` es TRUE y `existe_copia_digital` es TRUE, la Interfaz de Usuario (UI) DEBE inhabilitar la opción de préstamo físico y habilitar únicamente la visualización/descarga del archivo digital.

📌 **Numeral: 7.3.2 Áreas del inmueble (Compartimentación de Accesos)**
*   **Mandato Legal:** "Las áreas del inmueble deben estar definidas y debidamente señalizadas de acuerdo a sus restricciones... a) Áreas reservadas... b) Áreas restringidas... c) Áreas públicas"-.
*   **Requerimiento Técnico (Software):** Módulo de Control de Acceso Basado en Roles (RBAC) mapeado directamente a la infraestructura topográfica del sistema. El árbol de ubicaciones físicas de la Base de Datos tendrá un Enum de nivel de seguridad (`RESERVADO`, `RESTRINGIDO`, `PUBLICO`). Los roles de usuario tendrán matrices de permisos atadas a estos niveles de seguridad.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema NO debe permitir que un usuario con el rol `CONSULTOR_EXTERNO` pueda visualizar en el catálogo la ubicación topográfica exacta (pasillo, estante, charola) de un documento si dicha ubicación está categorizada como `RESERVADA`-.

📌 **Numeral: 8.2 Seguridad y riesgos dentro de los depósitos (Nitrato y Acetato)**
*   **Mandato Legal:** "Se deben proveer medidas de seguridad especiales para los documentos con valor excepcional y aquellos que puedan implicar un riesgo para el resto del acervo, como es el caso de los nitratos y acetatos de celulosa"-.
*   **Requerimiento Técnico (Software):** Lógica de validación *Cross-Table* (Regla de incompatibilidad de materiales) en el módulo de Asignación Topográfica. En los metadatos de documentos, los campos de `Soporte_Material` identificarán químicos volátiles. Las zonas físicas tendrán etiquetas de idoneidad material.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El backend DEBE rechazar la petición POST/PUT (lanzando un HTTP 409 Conflict) si un operador intenta asignar una signatura topográfica a un documento con soporte "Nitrato de celulosa" en un estante que no posea la directriz de seguridad "Aislamiento para Material Inflamable".

📌 **Numeral: 8.4.4 Diseño de guardas de primer y segundo nivel**
*   **Mandato Legal:** "Los datos de identificación y organización de los materiales, como números de inventario, clasificación, códigos de barra, etc., deben ser rotulados en las guardas para permitir su fácil localización".
*   **Requerimiento Técnico (Software):** Módulo de Generación de Etiquetas Inteligentes y Código de Barras (ZPL/PDF). El backend compilará el UUID, número de inventario y clasificación archivística, y generará códigos QR / Code128 de alta definición. Se requiere habilitar opciones de impresión masiva y unitaria, conectadas a impresoras térmicas.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Todo registro archivístico formalizado DEBE generar en tiempo real un endpoint con un código QR escaneable, que al ser leído por un dispositivo móvil resuelva exactamente al URI del expediente con una latencia menor a 2 segundos.

📌 **Numeral: 9.4 Establecimiento de las dinámicas y acciones de monitoreo**
*   **Mandato Legal:** "La evaluación de los factores ambientales debe incluir la representación gráfica, ya sea lineal, por columnas, de puntos o mapas climáticos de los resultados".
*   **Requerimiento Técnico (Software):** Desarrollo de un Dashboard Analítico utilizando librerías robustas de visualización de datos (Ej. Apache ECharts, Grafana o D3.js). El frontend solicitará a la BD de Series de Tiempo agregaciones por minuto, hora y día de las variables ambientales, generando gráficos y líneas de tendencia.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE permitir a un usuario administrador exportar un reporte gráfico comparando la Temperatura contra la Humedad Relativa en una ventana de tiempo predefinida de hasta 12 meses, sin que la consulta genere un *Timeout* o caída del servicio.

📌 **Numeral: 10.1 y 10.3 Limpieza y Control de Plagas**
*   **Mandato Legal:** "Se debe contar con un programa permanente de limpieza y control integral de plagas... y documentar las acciones realizadas".
*   **Requerimiento Técnico (Software):** Módulo de Mantenimiento de Instalaciones (*Facility Management*). El sistema debe contar con un gestor de bitácoras digitales (entidad `Bitacora_Limpieza_Plagas`) que agende tareas cíclicas y permita registrar evidencias (firmas, reportes en PDF). 
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si en un registro de inspección el parámetro `fauna_nociva_detectada` es marcado como `TRUE`, el sistema DEBE disparar un *webhook* o alerta urgente al nivel directivo, y el motor de base de datos DEBE cambiar automáticamente el estatus topográfico de esa área a `EN_CUARENTENA`, bloqueando transacciones de movimiento o préstamo de los documentos ahí resguardados.

📌 **Numeral: 11.1 Instrumentos de control (Trazabilidad)**
*   **Mandato Legal:** "Cada institución debe definir e implementar instrumentos de control para conocer la ubicación de los documentos y su responsable durante los procesos técnicos, consulta o préstamo".
*   **Requerimiento Técnico (Software):** Implementación de un Módulo de Trazabilidad y Cadena de Custodia (*Audit Trail*) inmutable. Se requiere habilitar tecnología de lectura por código de barras o RFID. La base de datos registrará cada transacción insertando: `ID_Documento`, `Ubicacion_Origen`, `Ubicacion_Destino`, `Usuario_Responsable`, `Timestamp` y `Proceso_Actual` (Consulta, Exposición, Restauración).
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE impedir (HTTP 403) la transferencia de custodia de un documento si el usuario receptor no confirma de manera explícita la recepción mediante un mecanismo de autenticación personal (ej. contraseña, PIN o biometría) y validación del código identificador del documento.

📌 **Numeral: 11.3 Consulta (Límites de préstamo)**
*   **Mandato Legal:** "...determinar en las políticas de cada institución, la cantidad de documentos que se prestan a un usuario simultáneamente".
*   **Requerimiento Técnico (Software):** Lógica de control en el carrito de préstamos del sistema (Frontend y Backend). Se creará una variable global configurable por el administrador `max_documentos_simultaneos`.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE abortar y rechazar (HTTP 422 Unprocessable Entity) la petición de un nuevo préstamo de consulta, si la suma aritmética de los documentos actualmente en estatus `EN_PRESTAMO` asociados al UUID del usuario, sumado a los documentos solicitados en el carrito actual, excede el valor configurado en `max_documentos_simultaneos`.

📌 **Numeral: 11.4.2 Préstamo para exposiciones externas**
*   **Mandato Legal:** "Se debe elaborar un acta de entrega-recepción, que incluya el reporte de condición de cada documento... fotografías y esquemas", y contar con seguros "clavo a clavo".
*   **Requerimiento Técnico (Software):** Submódulo de "Exposiciones Externas". Interfaz de usuario para la captura del *Condition Report* con capacidad de carga para múltiples objetos binarios grandes (BLOBs / Imágenes) alojados en un *bucket* de almacenamiento (Ej. AWS S3). Se requiere una tabla relacional `Polizas_Seguro` para vincular los montos de avalúo.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El flujo de `SALIDA_INSTITUCIONAL` de un documento NO DEBE ejecutarse si la variable `poliza_seguro_vigente` es `FALSE` o si el *Condition Report* de salida no cuenta con las firmas digitales criptográficas tanto de la institución prestadora como del comisario/prestatario.

📌 **Numeral: 12.1 Reprografía y Archivo Maestro**
*   **Mandato Legal:** "Los documentos deben someterse una sola vez al proceso reprográfico... la institución debe contar con un archivo maestro... de ahí futuras reproducciones y sus derivados".
*   **Requerimiento Técnico (Software):** Desarrollo de un Sistema de Gestión de Activos Digitales (DAM - *Digital Asset Management*). El pipeline de ingesta procesará los *uploads*. Aislizará el archivo original en un repositorio frío/seguro clasificándolo como `Archivo_Maestro` (Ej. TIFF alta resolución) y, mediante un servicio asíncrono (Web Worker o Lambda function), autogenerará las `Copias_Derivadas` (Ej. JPG/WEBP de baja resolución con marca de agua) para la consulta.
*   **Regla de Negocio / Criterio de Aceptación (QA):** El motor del portal de consulta pública DEBE servir única y exclusivamente las URIs correspondientes a la `Copia_Derivada`. Cualquier petición de descarga del `Archivo_Maestro` generará un *Timeout* o *Access Denied* a menos que el JWT del usuario valide privilegios de `SUPER_ADMIN_REPROGRAFIA`.

📌 **Numeral: 13.2.1 Preparación ante emergencias (Estructuración del DRP / Prioridad de Rescate)**
*   **Mandato Legal:** "Conocer y documentar el acervo, su naturaleza y ubicación topográfica a fin de establecer las acciones... Definir los documentos del acervo que tendrán prioridad en la fase de recuperación".
*   **Requerimiento Técnico (Software):** Mapeo de Plan de Continuidad y Recuperación (BCP/DRP) en la Base de Datos. La entidad `Fondo_Documental` o `Documento` tendrá un campo ENUM estricto llamado `Prioridad_Evacuacion` (CRITICO_1, ALTO_2, MEDIO_3, BAJO_4). Se debe desarrollar un *endpoint* de exportación rápida para generar un "Manifiesto de Evacuación".
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE ser capaz de emitir en menos de 3 segundos un listado o reporte plano (*Offline ready*) que filtre y agrupe los documentos marcados como `CRITICO_1`, ordenados lógicamente por su cercanía a las puertas de salida según las coordenadas del mapa topográfico virtual del almacén.

📌 **Numeral: 13.2.2.1 Directorio de Prevención y Coordinadores de Emergencia**
*   **Mandato Legal:** "Contar con un directorio actualizado de los coordinadores... de autoridades, voluntarios e instituciones externas de apoyo, aseguradoras".
*   **Requerimiento Técnico (Software):** Módulo de "Gestión de Crisis". Tabla relacional de `Brigada_Emergencia` vinculada al RBAC. Integración de una API de notificaciones (ej. Twilio, AWS SNS) capaz de lanzar alertas masivas por SMS, correo electrónico y *Push* a este directorio al presionar un botón de "Activar Protocolo de Emergencia".
*   **Regla de Negocio / Criterio de Aceptación (QA):** El sistema DEBE activar una alerta de sistema (Notificación bloqueante en Dashboard) exigiendo al rol `ADMINISTRADOR` que actualice o valide el directorio de contactos de emergencia obligatoriamente cada 6 meses. Sin esta validación, se restringirán configuraciones de sistema.

📌 **Numeral: 13.2.2.2 Documentación de la fase de Respuesta**
*   **Mandato Legal:** "Coordinador de documentación. Documentar de forma escrita y gráfica, mediante fotografía, videos, esquemas... el estado de los documentos y su rescate".
*   **Requerimiento Técnico (Software):** Arquitectura *Offline-First* (PWA - Progressive Web App o App Móvil). Dado que en un desastre los servidores o redes pueden caer, el frontend debe contar con un "Modo Emergencia". Utilizará bases de datos locales del navegador/dispositivo (SQLite, IndexedDB) para guardar los reportes y material multimedia recolectados por las brigadas.
*   **Regla de Negocio / Criterio de Aceptación (QA):** La aplicación móvil/web DEBE permitir a los brigadistas capturar y registrar el estado del rescate sin conexión a internet, encriptar el *payload* y colocarlo en una cola de mensajes que se auto-sincronizará con la base de datos central en el instante en que el dispositivo recobre el acceso a la red.

📌 **Apéndice A (Tabla A.1 y A.2) Tablas de Control Ambiental Óptimo**
*   **Mandato Legal:** Mantener los parámetros ambientales dentro de los valores de tolerancia predefinidos (Ej. Papel en conservación óptima: 18°C ±1, Humedad 45% ±3. Fotografía a color: Temperatura negativa hasta -10°C).
*   **Requerimiento Técnico (Software):** Desarrollo de un "Motor de Inferencia y Alertas Ambientales" atado a los *dataloggers* de IoT. La tabla de base de datos `Criterios_Ambientales` debe estar normalizada y pre-cargada con las reglas del Apéndice A. El microservicio evaluará continuamente la trama de datos de telemetría de cada sensor contra el tipo de material que resguarda esa área física.
*   **Regla de Negocio / Criterio de Aceptación (QA):** Si la lectura de los sensores detecta que la Humedad Relativa supera el 65% (límite para riesgo biológico y mecánico), o fluctúa por fuera de la banda de tolerancia asignada a ese tipo de soporte documental durante una ventana de monitoreo de 24 horas, el backend DEBE escalarlo como un incidente crítico (Log de error P1) enviando alertas inmediatas al equipo de preservación.

***
