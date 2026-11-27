# MediConnect Plus: Especificación de Requisitos (v2)

Documento de requisitos del **Sistema de Gestión Hospitalaria y Telemedicina «MediConnect Plus»**, listo para que un desarrollador (humano o agente de IA) construya el software.

**Materia:** Ingeniería de Requisitos · **Equipo:** Pierre Junior y Cesar Melendez · **Versión:** 2.0 (27/11/2026)

| Archivo | Contenido |
|---|---|
| `README.md` | Este documento (fuente única de verdad) |
| `*.puml` | Código fuente PlantUML de cada diagrama |
| `*.png` | Diagramas exportados (los que se ven en este README) |

## Contenido

1. [Cómo usar este documento](#1-cómo-usar-este-documento)
2. [Contexto y alcance](#2-contexto-y-alcance)
3. [Requisitos (versión vigente)](#3-requisitos-versión-vigente)
4. [Casos de uso](#4-casos-de-uso)
5. [Modelo de dominio](#5-modelo-de-dominio)
6. [Ciclo de vida de la cita](#6-ciclo-de-vida-de-la-cita)
7. [Diagramas de secuencia](#7-diagramas-de-secuencia)
8. [Arquitectura y trazabilidad](#8-arquitectura-y-trazabilidad)
9. [Especificación para desarrollo](#9-especificación-para-desarrollo)
10. [Criterios de aceptación](#10-criterios-de-aceptación)
11. [Negociación de requisitos (WinWin)](#11-negociación-de-requisitos-winwin)
12. [Historial de cambios](#12-historial-de-cambios)

---

## 1. Cómo usar este documento

- **La sección 3 es la única versión vigente de cada requisito.** Si otra sección parece contradecirla, manda la sección 3.
- **La sección 9 define las decisiones técnicas** (stack, base de datos, API, roles, integraciones). El desarrollador no debe cambiarlas sin acuerdo del equipo.
- **IDs:** `RF` funcional, `RNF` no funcional, `RES` restricción, `RN` regla de negocio, `CU` caso de uso. Los mismos IDs se usan en diagramas, matriz y criterios de aceptación.
- **Prioridad MoSCoW:** *Must* (obligatorio en la versión 1), *Should* (importante), *Could* (deseable), *Won't* (fuera de la versión 1).
- Todo lo que el documento no menciona queda **fuera del alcance** (ver 2.2).

---

## 2. Contexto y alcance

### 2.1 Problema y beneficiarios

- **Problema:** la red MediConnect Plus (3 hospitales, 10 clínicas y telemedicina) opera con sistemas heredados aislados y expedientes en papel, lo que provoca retrasos en citas, recetas duplicadas y falta de trazabilidad.
- **Beneficiarios:** pacientes, médicos, enfermeros, personal de recepción y administración de toda la red.

### 2.2 Alcance

| Incluye (versión 1) | No incluye |
|---|---|
| Inicio de sesión con 2FA y roles | Facturación, pagos en línea y nómina |
| Búsqueda de médicos y agenda de citas presenciales y virtuales | Integración con aseguradoras |
| Confirmación, cancelación, reprogramación y recordatorios | App móvil nativa (la versión 1 es **web responsiva**) |
| Lista de espera con asignación automática de cupos | Envío real de SMS o correos (se **simulan**, ver 9.6) |
| Registro de urgencias | Conexión real con farmacias (se **simula**, ver 9.6) |
| Expediente clínico único con alergias | Inventario de farmacia, laboratorio e imagenología |
| Consulta con signos vitales y diagnóstico CIE-11 | |
| Receta electrónica con folio, QR y validación de alergias | |
| Videoconsulta por enlace | |
| Bitácora de auditoría | |
| Administración de usuarios, sedes y horarios | |

### 2.3 Interesados

| # | Interesado | Rol | Qué espera del sistema |
|---|---|---|---|
| 1 | Dra. Elena Ruiz | Directora Médica | Expediente clínico único, consultas con CIE-11 y recetas seguras con alerta de alergias |
| 2 | Carlos Mendoza | Coordinador de Recepción y Citas | Agendar, reprogramar y cancelar citas, confirmar asistencia, manejar la lista de espera y registrar urgencias |
| 3 | Ing. Mónica Valdés | Responsable de Seguridad e Infraestructura | 2FA, bitácora de auditoría inmutable, cifrado de datos y telemedicina segura |
| 4 | Paciente | Usuario final (web) | Buscar médicos, agendar o cancelar citas, recibir recordatorios, entrar a la videoconsulta y consultar su historial |

### 2.4 Actores del sistema

| Actor | Rol en el sistema (`Rol`) | Descripción |
|---|---|---|
| Paciente | `PACIENTE` | Agenda y administra sus propias citas; consulta su historial |
| Recepcionista | `RECEPCIONISTA` | Gestiona citas de cualquier paciente, lista de espera y urgencias |
| Médico | `MEDICO` | Atiende consultas, gestiona expedientes y emite recetas |
| Enfermero | `ENFERMERO` | Consulta expedientes y registra signos vitales y alergias |
| Administrador | `ADMIN` | Gestiona usuarios, sedes y horarios; consulta la bitácora |
| Temporizador | (sistema) | Proceso automático que corre cada 5 minutos para recordatorios y RN-01 |
| Servicio Farmacia | (externo, simulado) | Recibe la reserva de medicamentos de cada receta |

---

## 3. Requisitos (versión vigente)

### 3.1 Requisitos funcionales

| ID | Requisito | Prioridad | CU |
|---|---|---|---|
| RF-01 | Cuando el paciente o el recepcionista seleccione médico, fecha, hora y modalidad (presencial o virtual) y el horario siga libre, el sistema deberá registrar la cita en estado `AGENDADA`, bloquear ese horario y mostrar la confirmación con la sede o el enlace de videoconsulta; si el horario ya fue ocupado, deberá avisarlo con el error `HORARIO_OCUPADO` y volver a mostrar los horarios disponibles. | Must | CU-01 |
| RF-02 | El sistema debe permitir reprogramar o cancelar una cita en estado `AGENDADA` o `CONFIRMADA`, registrando el motivo en `HistorialCita`. El paciente solo puede hacerlo sobre sus citas y hasta 2 h antes (RN-06); el recepcionista, sobre cualquier cita y en cualquier momento antes de que inicie. | Must | CU-02 |
| RF-03 | El sistema debe permitir al médico registrar en cada consulta los signos vitales (presión arterial, frecuencia cardiaca, temperatura, peso, talla y saturación de oxígeno), el motivo, las notas de evolución y uno o más diagnósticos codificados en CIE-11. El enfermero puede registrar los signos vitales antes de que el médico inicie. | Must | CU-03 |
| RF-04 | El sistema debe mantener un único expediente clínico por paciente, compartido en toda la red, con antecedentes, alergias, consultas, diagnósticos y recetas. Solo médicos y enfermeros autenticados pueden consultarlo o modificarlo; el paciente puede ver su propio historial en modo lectura (RF-14). | Must | CU-04 |
| RF-05 | El sistema debe permitir al médico emitir una receta electrónica asociada a la consulta, con folio único (RN-05), uno o más medicamentos con dosis, frecuencia, duración y cantidad, y un código QR que apunta a la página de verificación de la receta. | Must | CU-05 |
| RF-06 | El sistema debe autenticar a todos los usuarios con correo y contraseña y, después, con un código de verificación de 6 dígitos válido por 5 minutos (2FA). | Must | CU-07 |
| RF-07 | El sistema debe permitir buscar médicos por especialidad y sede, y consultar los horarios libres de un médico para una fecha en bloques de 30 minutos (RN-03). | Must | CU-01 |
| RF-08 | El sistema debe permitir al paciente o al recepcionista inscribir a un paciente en la lista de espera de un médico para un rango de fechas; la lista se atiende por orden de inscripción. | Should | CU-13 |
| RF-09 | El sistema debe enviar recordatorios de cita y permitir al paciente o al recepcionista confirmar la asistencia, según RN-01. | Should | CU-14, CU-16 |
| RF-10 | Para cada cita virtual, el sistema debe generar un enlace de videoconsulta único y permitir que el paciente y el médico entren desde 10 minutos antes de la hora de la cita hasta que esta termine. | Should | CU-10 |
| RF-11 | Al emitir una receta, el sistema debe solicitar al servicio de farmacia la reserva de los medicamentos y guardar el resultado (`RESERVADA` con código de reserva, o `SIN_EXISTENCIA`). Si la farmacia no responde, la receta queda emitida con estado `SIN_EXISTENCIA`. | Should | CU-08 |
| RF-12 | El sistema debe registrar en una bitácora de auditoría, sin posibilidad de modificarla ni borrarla, cada inicio de sesión (exitoso o fallido), consulta o modificación de expediente, cambio de estado de cita y emisión de receta, con usuario, acción, entidad, IP y fecha. | Must | todos |
| RF-13 | El sistema debe permitir al recepcionista registrar una cita de urgencia para el día actual con cualquier médico de su sede, sin validar que el horario esté libre; la cita se marca con `esUrgencia = true` y aparece primero en la agenda del médico. | Should | CU-12 |
| RF-14 | El sistema debe permitir al paciente consultar su historial: citas, diagnósticos y recetas (sin notas de evolución). | Should | CU-11 |
| RF-15 | El sistema debe permitir al administrador crear, editar y desactivar usuarios, asignarles rol, registrar sedes y definir los horarios semanales de cada médico. | Must | CU-15 |
| RF-16 | El sistema debe permitir al médico o al recepcionista marcar una cita como `NO_ASISTIO` a partir de 15 minutos después de su hora de inicio, si la consulta no se ha iniciado. | Could | CU-02 |
| RF-17 | El sistema debe permitir que una persona se registre como paciente (nombre, correo, teléfono, CURP, fecha de nacimiento, sexo y contraseña) aceptando el aviso de privacidad; al registrarse se crea su expediente clínico vacío. | Must | CU-07 |

### 3.2 Requisitos no funcionales

| ID | Requisito | Categoría ISO 25010 | Prioridad |
|---|---|---|---|
| RNF-01 | Toda la información médica debe viajar cifrada con TLS 1.3 en el despliegue (en desarrollo local se permite HTTP). Los campos sensibles (`ExpedienteClinico.antecedentes`, `Alergia.reaccion`, `Consulta.notasEvolucion`) deben guardarse cifrados con AES-256-GCM, con la llave en una variable de entorno. Las contraseñas se guardan con bcrypt (costo 10) y nunca se devuelven en la API. | Seguridad | Must |
| RNF-02 | Tiempos de respuesta (percentil 95): búsqueda de horarios libres ≤ 1.2 s con 500 usuarios concurrentes; confirmación al agendar una cita ≤ 2 s; alerta de alergia al agregar un medicamento ≤ 1 s. | Rendimiento | Should |
| RNF-03 | El sistema desplegado debe tener una disponibilidad anual mínima de 99.9 %. Aplica a la infraestructura de producción; no se verifica en el entorno local. | Fiabilidad | Could |
| RNF-04 | La sesión debe cerrarse tras 15 minutos de inactividad. Tras 5 intentos fallidos de inicio de sesión, la cuenta se bloquea 15 minutos. | Seguridad | Must |
| RNF-05 | La interfaz debe estar en español y ser responsiva desde 360 px de ancho, sin desplazamiento horizontal. | Usabilidad | Must |
| RNF-06 | Cada usuario solo puede ejecutar las acciones de su rol (matriz 9.4); un paciente solo puede ver sus propios datos. Las violaciones responden `403`. | Seguridad | Must |
| RNF-07 | El código debe estar separado en `backend/` y `frontend/`, e incluir pruebas automatizadas de RF-01 (horario ocupado), RN-01 y RN-02. | Mantenibilidad | Should |

### 3.3 Restricciones

| ID | Restricción | Prioridad |
|---|---|---|
| RES-01 | El tratamiento de datos personales y de salud debe cumplir con la LFPDPPP (y tomar HIPAA como referencia). Se traduce en: aceptación del aviso de privacidad al registrarse (RF-17), acceso por rol (RNF-06), bitácora (RF-12) y cifrado (RNF-01). | Must |
| RES-02 | Los diagnósticos deben codificarse con CIE-11 de la OMS. La versión 1 usa un catálogo local con un subconjunto de códigos cargado como datos semilla (9.7). | Must |
| RES-03 | Tecnología obligatoria: backend en Node.js + Express, frontend en React + Vite, base de datos SQLite (detalle en 9.1). | Must |

### 3.4 Reglas de negocio

| ID | Regla | Prioridad |
|---|---|---|
| RN-01 | Se envía un recordatorio 24 h antes de la cita y, si no hay confirmación, un segundo recordatorio 3 h después (21 h antes). Si a las 18 h antes de la cita sigue sin confirmar **y** hay pacientes `EN_ESPERA` para ese médico cuyo rango incluye la fecha de la cita, la cita se cancela (motivo «Sin confirmación») y el cupo se asigna al primero de la lista: se crea su cita `AGENDADA`, la inscripción pasa a `ASIGNADO` y se le notifica. Si nadie espera, la cita se mantiene. Aplica solo a citas `AGENDADA` y no urgentes. | Should |
| RN-02 | Cuando el médico agregue a la receta un medicamento cuyo `componenteActivo` o `familia` coincida (sin distinguir mayúsculas ni acentos) con la `sustancia` de una alergia registrada del paciente, el sistema deberá bloquear la emisión de la receta y mostrar una alerta crítica con el medicamento y la alergia; el médico debe quitar o cambiar el medicamento para continuar. | Must |
| RN-03 | Cada cita dura 30 minutos. Solo se puede agendar dentro del horario semanal del médico, a partir de la hora actual y hasta 90 días después. | Must |
| RN-04 | Un paciente no puede tener dos citas activas (`AGENDADA` o `CONFIRMADA`) a la misma hora ni dos citas activas con el mismo médico el mismo día. | Must |
| RN-05 | El folio de receta tiene el formato `RX-AAAAMMDD-NNNNN` (consecutivo diario de 5 dígitos). La receta es vigente 30 días desde su emisión. | Must |
| RN-06 | El paciente puede cancelar o reprogramar su cita hasta 2 h antes de su hora de inicio; después solo puede hacerlo el recepcionista. | Should |
| RN-07 | Una consulta solo puede finalizarse si tiene al menos un diagnóstico. | Must |

---

## 4. Casos de uso

### 4.1 Diagrama

![Diagrama de casos de uso](casos_uso.png)

Código fuente: [`casos_uso.puml`](casos_uso.puml). Cada diagrama de este documento tiene su `.puml` con el mismo nombre que su imagen.

### 4.2 Casos de uso y requisitos

| CU | Nombre | Actor principal | Requisitos |
|---|---|---|---|
| CU-01 | Agendar cita | Paciente, Recepcionista | RF-01, RF-07, RN-03, RN-04, RNF-02 |
| CU-02 | Cancelar / reprogramar cita | Paciente, Recepcionista | RF-02, RF-16, RN-06 |
| CU-03 | Realizar consulta médica | Médico | RF-03, RES-02, RN-07 |
| CU-04 | Gestionar expediente clínico | Médico, Enfermero | RF-04, RNF-01, RES-01 |
| CU-05 | Emitir receta electrónica | Médico | RF-05, RN-05 |
| CU-06 | Validar alergias | (incluido en CU-05) | RN-02 |
| CU-07 | Iniciar sesión con 2FA / registrarse | Todos | RF-06, RF-17, RNF-04 |
| CU-08 | Reservar medicamentos | (incluido en CU-05) | RF-11 |
| CU-09 | Asignar cupo a lista de espera | Temporizador | RN-01, RF-08 |
| CU-10 | Entrar a videoconsulta | Paciente, Médico | RF-10 |
| CU-11 | Consultar mi historial | Paciente | RF-14 |
| CU-12 | Registrar urgencia | Recepcionista | RF-13 |
| CU-13 | Inscribirse en lista de espera | Paciente, Recepcionista | RF-08 |
| CU-14 | Confirmar asistencia | Paciente, Recepcionista | RF-09 |
| CU-15 | Administrar usuarios y horarios | Administrador | RF-15 |
| CU-16 | Enviar recordatorios | Temporizador | RF-09, RN-01 |

RF-12 (bitácora) y RNF-06 (permisos por rol) aplican a todos los casos de uso.

### 4.3 Fichas de casos de uso

#### CU-01: Agendar cita

| Campo | Contenido |
|---|---|
| Actores | Paciente (para sí mismo), Recepcionista (para cualquier paciente) |
| Precondición | Usuario autenticado (CU-07). |
| Flujo principal | 1. El actor elige especialidad y, opcionalmente, sede. 2. El sistema lista los médicos que coinciden. 3. El actor elige médico y fecha. 4. El sistema muestra los bloques libres de 30 min (RN-03). 5. El actor elige un bloque, la modalidad y escribe el motivo; el recepcionista además elige al paciente. 6. El sistema valida RN-03 y RN-04, crea la cita `AGENDADA`, genera el enlace si es virtual, registra la bitácora y envía la notificación de confirmación. 7. El sistema muestra la confirmación con sede o enlace. |
| Flujos alternos | 6a. El bloque se ocupó mientras el actor elegía: error `HORARIO_OCUPADO` y se vuelve al paso 4 con horarios actualizados. 6b. Se viola RN-04: error `CITA_DUPLICADA`. 4a. No hay bloques libres: el sistema ofrece inscribirse en la lista de espera (CU-13). |
| Postcondición | Cita `AGENDADA` con su primer registro en `HistorialCita`; el bloque ya no aparece como libre. |

#### CU-02: Cancelar / reprogramar cita

| Campo | Contenido |
|---|---|
| Actores | Paciente (sus citas), Recepcionista (cualquier cita), Médico (solo marcar no asistencia) |
| Precondición | La cita está `AGENDADA` o `CONFIRMADA`. |
| Flujo principal (cancelar) | 1. El actor abre la cita y elige Cancelar. 2. Escribe el motivo (obligatorio). 3. El sistema valida RN-06 y cambia la cita a `CANCELADA`. 4. Registra `HistorialCita` y bitácora y notifica al paciente. |
| Flujo principal (reprogramar) | 1. El actor elige Reprogramar. 2. El sistema muestra horarios libres del mismo médico. 3. El actor elige un bloque y escribe el motivo. 4. El sistema actualiza `fechaHora`, regresa la cita a `AGENDADA`, borra las marcas de recordatorio y confirmación, guarda `fechaHoraAnterior` en `HistorialCita` y notifica. |
| Flujos alternos | 3a. Faltan menos de 2 h y el actor es paciente: error `FUERA_DE_PLAZO`. 3b. Nuevo horario ocupado: `HORARIO_OCUPADO`. 1a. Han pasado 15 min de la hora y no se inició la consulta: Médico o Recepcionista marcan `NO_ASISTIO` (RF-16). |
| Postcondición | Cita `CANCELADA`, reprogramada o `NO_ASISTIO`, con historial. |

#### CU-03: Realizar consulta médica

| Campo | Contenido |
|---|---|
| Actor | Médico |
| Precondición | Cita del médico en estado `AGENDADA` o `CONFIRMADA` para el día actual. |
| Flujo principal | 1. El médico abre su agenda del día (urgencias primero). 2. Elige la cita e inicia la consulta: la cita pasa a `EN_ATENCION` y se crea la `Consulta`. 3. El sistema muestra el expediente y las alergias (CU-04). 4. El médico registra signos vitales, motivo, notas y diagnósticos buscando en el catálogo CIE-11. 5. Opcionalmente emite receta (CU-05). 6. El médico finaliza: el sistema valida RN-07 y pasa la cita a `COMPLETADA`. |
| Flujos alternos | 6a. Sin diagnóstico: error `SIN_DIAGNOSTICO`. 2a. Cita virtual: el médico abre el enlace (CU-10) en otra pestaña. |
| Postcondición | Consulta guardada en el expediente; cita `COMPLETADA`. |

#### CU-04: Gestionar expediente clínico

| Campo | Contenido |
|---|---|
| Actores | Médico, Enfermero |
| Precondición | Usuario autenticado con rol `MEDICO` o `ENFERMERO`. |
| Flujo principal | 1. El actor busca al paciente por nombre o CURP. 2. El sistema muestra antecedentes, alergias y consultas anteriores (descifrando los campos sensibles) y registra la consulta en la bitácora. 3. El actor edita antecedentes o agrega / quita alergias (sustancia, reacción, severidad). 4. El sistema guarda cifrado y registra la bitácora. |
| Flujos alternos | 1a. Paciente no encontrado: mensaje «Sin resultados». |
| Postcondición | Expediente actualizado y acceso registrado. |

#### CU-05: Emitir receta electrónica (incluye CU-06 y CU-08)

| Campo | Contenido |
|---|---|
| Actor | Médico |
| Precondición | Consulta `EN_ATENCION` sin receta. |
| Flujo principal | 1. El médico busca medicamentos en el catálogo y agrega cada uno con dosis, frecuencia, duración y cantidad. 2. Por cada medicamento agregado, el sistema valida alergias (CU-06). 3. El médico emite la receta. 4. El sistema genera folio (RN-05), vigencia y QR, y solicita la reserva a farmacia (CU-08). 5. Muestra la receta con QR y el estado de la reserva. |
| Flujos alternos | 2a. Coincidencia de alergia (RN-02): alerta crítica, botón Emitir deshabilitado y error `ALERGIA_CONTRAINDICADA` si se intenta emitir. 4a. Farmacia sin existencia o sin respuesta: receta emitida con estado `SIN_EXISTENCIA`. |
| Postcondición | Receta con folio único asociada a la consulta. |

#### CU-06: Validar alergias

Se ejecuta dentro de CU-05. Compara cada medicamento de la receta contra las alergias del expediente según RN-02. Responde en ≤ 1 s (RNF-02). Si hay coincidencia, devuelve el medicamento y la alergia que chocan.

#### CU-07: Iniciar sesión con 2FA / registrarse

| Campo | Contenido |
|---|---|
| Actores | Todos |
| Flujo principal | 1. El usuario escribe correo y contraseña. 2. El sistema valida credenciales y cuenta activa. 3. Genera un código de 6 dígitos válido 5 min y lo «envía» por correo simulado (9.6). 4. El usuario escribe el código. 5. El sistema entrega el token de sesión y redirige al inicio de su rol. |
| Flujos alternos | 2a. Credenciales incorrectas: mensaje genérico «Correo o contraseña incorrectos» y suma un intento fallido; al quinto se bloquea 15 min (RNF-04). 4a. Código incorrecto o vencido: se puede reenviar. R. Registro de paciente (RF-17): formulario, aceptación del aviso de privacidad, creación de `Usuario`, `Paciente` y `ExpedienteClinico` vacío, y luego login normal. |
| Postcondición | Sesión activa que expira tras 15 min sin actividad. |

#### CU-08: Reservar medicamentos

Se ejecuta dentro de CU-05. Envía `{folio, items[]}` al servicio de farmacia simulado (9.6) y guarda `codigoReservaFarmacia` y el estado. Un fallo de farmacia nunca impide emitir la receta.

#### CU-09: Asignar cupo a lista de espera

Lo dispara CU-16 cuando se cumple RN-01. El sistema cancela la cita sin confirmar, toma la primera inscripción `EN_ESPERA` del médico cuyo rango incluya la fecha, crea la nueva cita `AGENDADA` en el mismo horario, marca la inscripción como `ASIGNADO` y notifica a ambos pacientes.

#### CU-10: Entrar a videoconsulta

| Campo | Contenido |
|---|---|
| Actores | Paciente, Médico |
| Precondición | Cita `VIRTUAL` en estado `AGENDADA`, `CONFIRMADA` o `EN_ATENCION`. |
| Flujo principal | 1. El actor abre la cita. 2. Desde 10 min antes de la hora hasta el fin de la cita, el botón «Entrar a videoconsulta» está activo. 3. El sistema abre `enlaceVideo` en una pestaña nueva. |
| Flujos alternos | 2a. Fuera de horario: botón deshabilitado con el texto «Disponible 10 min antes». |

#### CU-11: Consultar mi historial

El paciente ve una lista de sus citas (todas las fechas y estados), y para las `COMPLETADA`: fecha, médico, diagnósticos (código y descripción) y receta (folio, medicamentos, QR). No ve las notas de evolución.

#### CU-12: Registrar urgencia

| Campo | Contenido |
|---|---|
| Actor | Recepcionista |
| Flujo principal | 1. El recepcionista busca o registra al paciente. 2. Elige un médico de su sede y escribe el motivo. 3. El sistema crea una cita `AGENDADA` para ahora mismo, presencial, con `esUrgencia = true`, sin validar horario (RF-13). 4. La cita aparece primero en la agenda del médico. |

#### CU-13: Inscribirse en lista de espera

El paciente (o recepcionista) elige médico y rango de fechas (máximo 30 días). El sistema crea la inscripción `EN_ESPERA`. El paciente puede retirarse (estado `RETIRADO`). No se permite más de una inscripción `EN_ESPERA` del mismo paciente con el mismo médico.

#### CU-14: Confirmar asistencia

El paciente pulsa «Confirmar asistencia» en la cita (o el recepcionista lo hace por él). La cita pasa de `AGENDADA` a `CONFIRMADA` y se guarda `confirmadaEn`. Una cita confirmada ya no puede cancelarse por RN-01.

#### CU-15: Administrar usuarios y horarios

| Campo | Contenido |
|---|---|
| Actor | Administrador |
| Flujo principal | 1. Lista usuarios con filtro por rol. 2. Crea un usuario (nombre, correo, teléfono, rol y contraseña temporal); si es médico, también cédula, especialidad y sede. 3. Edita o desactiva usuarios (un usuario desactivado no puede iniciar sesión). 4. Registra sedes. 5. Define el horario semanal de un médico (día, hora inicio, hora fin). 6. Consulta la bitácora con filtros por usuario, acción y fecha. |
| Flujos alternos | 2a. Correo o cédula repetidos: error `DUPLICADO`. 5a. Un horario se cruza con otro del mismo médico: error `HORARIO_TRASLAPADO`. |

#### CU-16: Enviar recordatorios

Cada 5 minutos el temporizador revisa las citas `AGENDADA` / `CONFIRMADA` no urgentes: envía el primer recordatorio a las que les faltan ≤ 24 h, el segundo a las `AGENDADA` a las que les faltan ≤ 21 h, y aplica RN-01 (CU-09) a las `AGENDADA` a las que les faltan ≤ 18 h. Cada envío se guarda en `Notificacion` y en los campos `recordatorio1EnviadoEn` / `recordatorio2EnviadoEn`, para no repetirlo.

---

## 5. Modelo de dominio

Los tipos están expresados para JavaScript / Prisma: `Int`, `String`, `Boolean`, `Decimal`, `Date` (solo fecha), `DateTime`. El signo `?` indica campo opcional. `<<cifrado>>` indica cifrado AES-256-GCM (RNF-01).

### 5.1 Usuarios, agenda y citas

![Modelo de dominio: usuarios, agenda y citas](clases_citas.png)

### 5.2 Expediente, consulta y recetas

![Modelo de dominio: expediente, consulta y recetas](clases_clinico.png)

Código fuente: [`clases_citas.puml`](clases_citas.puml) y [`clases_clinico.puml`](clases_clinico.puml).

### 5.3 Notas del modelo

- `Usuario` guarda los datos de acceso de todos los roles. `Paciente` y `Medico` son perfiles 1 a 1 con su usuario. Enfermero, Recepcionista y Administrador solo necesitan `Usuario` con su `rol`.
- `Sede.tipo` es `HOSPITAL` o `CLINICA`. Un médico trabaja en una sede.
- `HorarioMedico` define la disponibilidad semanal; los bloques libres se calculan restando las citas activas.
- La `sustancia` de una `Alergia` se compara con `Medicamento.componenteActivo` y `Medicamento.familia` (RN-02). Ejemplo: alergia a «penicilina» bloquea la amoxicilina porque su familia es «penicilina».
- `BitacoraAuditoria` solo admite inserciones: no hay endpoints ni código que la actualice o la borre.

---

## 6. Ciclo de vida de la cita

![Diagrama de estados de la cita](estados_cita.png)

| Desde | Hacia | Evento | Quién | Condición |
|---|---|---|---|---|
| (nueva) | `AGENDADA` | Crear cita / urgencia / asignación de lista de espera | Paciente, Recepcionista, Sistema | RF-01, RF-13, RN-01 |
| `AGENDADA` | `CONFIRMADA` | Confirmar asistencia | Paciente, Recepcionista | Antes de la hora de la cita |
| `AGENDADA`, `CONFIRMADA` | `AGENDADA` | Reprogramar | Paciente, Recepcionista | RN-06; nuevo horario libre |
| `AGENDADA`, `CONFIRMADA` | `CANCELADA` | Cancelar con motivo | Paciente, Recepcionista | RN-06 |
| `AGENDADA` | `CANCELADA` | RN-01 | Sistema | Sin confirmar a 18 h y con lista de espera |
| `AGENDADA`, `CONFIRMADA` | `EN_ATENCION` | Iniciar consulta | Médico | Cita del día del propio médico |
| `AGENDADA`, `CONFIRMADA` | `NO_ASISTIO` | Marcar no asistencia | Médico, Recepcionista | ≥ 15 min después de la hora |
| `EN_ATENCION` | `COMPLETADA` | Finalizar consulta | Médico | RN-07 |

`COMPLETADA`, `CANCELADA` y `NO_ASISTIO` son estados finales. Cualquier otra transición responde `409 TRANSICION_INVALIDA`. Cada transición crea un registro en `HistorialCita`.

---

## 7. Diagramas de secuencia

### 7.1 Agendar cita (CU-01)

![Secuencia: agendar cita](secuencia_agendar.png)

### 7.2 Consulta y receta con validación de alergias (CU-03, CU-05, CU-06, CU-08)

![Secuencia: consulta y receta](secuencia_consulta.png)

---

## 8. Arquitectura y trazabilidad

### 8.1 Estilo arquitectónico

| Estilo | Justificación |
|---|---|
| Arquitectura en 3 capas (cliente-servidor) | Separa la interfaz web, la lógica (organizada en módulos de Express) y los datos. Permite cifrar y auditar el acceso a la base de datos en un solo punto y tratar la farmacia, el video y las notificaciones como servicios externos reemplazables. |

### 8.2 Diagrama de componentes

![Diagrama de componentes](componentes.png)

### 8.3 Matriz de trazabilidad (requisito → componente)

| Requisito | Frontend | Auth | Citas | Clínico | Notificaciones | Admin | Auditoría | Externo |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| RF-01 | X | | X | | X | | X | Jitsi |
| RF-02 | X | | X | | X | | X | |
| RF-03 | X | | | X | | | X | |
| RF-04 | X | | | X | | | X | |
| RF-05 | X | | | X | | | X | |
| RF-06 | X | X | | | X | | X | |
| RF-07 | X | | X | | | | | |
| RF-08 | X | | X | | | | | |
| RF-09 | X | | X | | X | | | |
| RF-10 | X | | X | | | | | Jitsi |
| RF-11 | | | | X | | | | Farmacia |
| RF-12 | | X | X | X | | X | X | |
| RF-13 | X | | X | | | | X | |
| RF-14 | X | | | X | | | | |
| RF-15 | X | | | | | X | X | |
| RF-16 | X | | X | | | | X | |
| RF-17 | X | X | | X | | | X | |
| RNF-01 | | X | | X | | | | |
| RNF-02 | X | | X | X | | | | |
| RNF-03 | | | | | | | | Infraestructura |
| RNF-04 | X | X | | | | | | |
| RNF-05 | X | | | | | | | |
| RNF-06 | X | X | X | X | | X | | |
| RNF-07 | X | X | X | X | X | X | X | |
| RES-01 | X | X | | X | | | X | |
| RES-02 | | | | X | | | | |
| RES-03 | X | X | X | X | X | X | X | |
| RN-01 | | | X | | X | | | |
| RN-02 | X | | | X | | | | |
| RN-03 | | | X | | | | | |
| RN-04 | | | X | | | | | |
| RN-05 | | | | X | | | | |
| RN-06 | X | | X | | | | | |
| RN-07 | | | | X | | | | |

---

## 9. Especificación para desarrollo

### 9.1 Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | JavaScript (ES modules), Node.js 20 o superior |
| Backend | Express 4, Prisma ORM, `bcrypt`, `jsonwebtoken`, `zod` (validación), `node-cron`, `qrcode`, `cors`, `dotenv` |
| Base de datos | SQLite (archivo `backend/prisma/dev.db`), migraciones y semilla con Prisma |
| Frontend | React 18 + Vite, React Router, `fetch` nativo, CSS propio o una librería de componentes ligera |
| Pruebas | Vitest + Supertest en el backend |
| Ejecución | `npm install` y `npm run dev` en la raíz levantan backend (puerto 3000) y frontend (puerto 5173, con proxy de `/api` al backend) usando `concurrently` |

### 9.2 Estructura del repositorio del sistema

```
mediconnect/
├── package.json          ← scripts: dev, test, seed (usa concurrently)
├── README.md             ← cómo instalar, ejecutar y usuarios de prueba
├── backend/
│   ├── .env.example      ← PORT, JWT_SECRET, ENCRYPTION_KEY, DATABASE_URL, SEED_PASSWORD
│   ├── prisma/           ← schema.prisma, migraciones, seed.js
│   ├── src/
│   │   ├── app.js, server.js
│   │   ├── middleware/   ← auth (JWT + inactividad), roles, errores, auditoría
│   │   ├── modules/      ← auth, citas, clinico, notificaciones, admin, auditoria, farmacia-simulada
│   │   └── utils/        ← cifrado AES-256-GCM, folio, fechas
│   └── tests/
└── frontend/
    ├── vite.config.js    ← proxy /api → http://localhost:3000
    └── src/
        ├── api/          ← cliente HTTP con token
        ├── context/      ← sesión del usuario
        ├── pages/        ← una carpeta por rol
        └── components/
```

### 9.3 Autenticación y sesión

1. `POST /api/auth/login` valida correo y contraseña y responde `{ requiere2FA: true, tokenTemporal }` (JWT de 5 min que solo sirve para verificar el código).
2. El código de 6 dígitos se guarda con hash en `CodigoVerificacion` y se «envía» por correo simulado: se imprime en la consola del backend y se guarda en `Notificacion`.
3. `POST /api/auth/verificar-2fa` responde `{ token, usuario }`. El token es un JWT con `{ id, rol }` y expira en 15 min; cada petición válida devuelve un token renovado en el encabezado `X-Nuevo-Token`, de modo que la sesión solo expira tras 15 min **sin actividad** (RNF-04).
4. El frontend guarda el token en memoria y `sessionStorage`, lo manda en `Authorization: Bearer <token>` y, si recibe `401`, vuelve al login.

### 9.4 Permisos por rol

| Acción | Paciente | Recepcionista | Médico | Enfermero | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Buscar médicos y horarios | ✔ | ✔ | ✔ | ✔ | ✔ |
| Agendar / cancelar / reprogramar | Solo propias | ✔ | | | |
| Confirmar asistencia | Solo propias | ✔ | | | |
| Lista de espera | Solo propia | ✔ | | | |
| Registrar urgencia | | ✔ | | | |
| Marcar no asistencia | | ✔ | Solo sus citas | | |
| Ver agenda del día | | ✔ (todas) | Solo la suya | ✔ (su sede) | |
| Ver / editar expediente | | | ✔ | ✔ | |
| Registrar signos vitales | | | ✔ | ✔ | |
| Iniciar / finalizar consulta, diagnóstico | | | Solo sus citas | | |
| Emitir receta | | | Solo sus consultas | | |
| Ver mi historial | ✔ | | | | |
| Entrar a videoconsulta | Solo propias | | Solo sus citas | | |
| Usuarios, sedes y horarios | | | | | ✔ |
| Ver bitácora | | | | | ✔ |

### 9.5 API REST

Todas las rutas empiezan con `/api`, reciben y devuelven JSON y, salvo login, registro y verificación de receta, requieren token.

| Método | Ruta | Descripción | Roles |
|---|---|---|---|
| POST | `/auth/registro` | Registro de paciente (RF-17) | Público |
| POST | `/auth/login` | Paso 1: correo y contraseña | Público |
| POST | `/auth/verificar-2fa` | Paso 2: código de 6 dígitos | Público (con token temporal) |
| POST | `/auth/reenviar-codigo` | Reenvía el código | Público (con token temporal) |
| GET | `/auth/yo` | Usuario actual | Todos |
| GET | `/sedes` | Lista de sedes | Todos |
| GET | `/especialidades` | Especialidades disponibles | Todos |
| GET | `/medicos?especialidad=&sedeId=` | Buscar médicos | Todos |
| GET | `/medicos/:id/disponibilidad?fecha=AAAA-MM-DD` | Bloques libres de 30 min | Todos |
| GET | `/citas?fecha=&estado=&medicoId=` | Citas visibles para el rol | Todos |
| POST | `/citas` | Agendar (`{pacienteId?, medicoId, fechaHora, modalidad, motivo}`) | Paciente, Recepcionista |
| POST | `/citas/urgencia` | Registrar urgencia | Recepcionista |
| GET | `/citas/:id` | Detalle con historial | Según permisos |
| PATCH | `/citas/:id/confirmar` | Confirmar asistencia | Paciente, Recepcionista |
| PATCH | `/citas/:id/reprogramar` | `{fechaHora, motivo}` | Paciente, Recepcionista |
| PATCH | `/citas/:id/cancelar` | `{motivo}` | Paciente, Recepcionista |
| PATCH | `/citas/:id/no-asistio` | Marcar no asistencia | Médico, Recepcionista |
| GET | `/lista-espera` | Inscripciones visibles | Paciente, Recepcionista |
| POST | `/lista-espera` | `{pacienteId?, medicoId, fechaDesde, fechaHasta}` | Paciente, Recepcionista |
| DELETE | `/lista-espera/:id` | Retirarse (`RETIRADO`) | Paciente, Recepcionista |
| GET | `/pacientes?q=` | Buscar paciente por nombre o CURP | Recepcionista, Médico, Enfermero |
| GET | `/pacientes/:id/expediente` | Expediente completo | Médico, Enfermero |
| PUT | `/pacientes/:id/expediente` | `{antecedentes}` | Médico, Enfermero |
| POST | `/pacientes/:id/alergias` | `{sustancia, reaccion, severidad}` | Médico, Enfermero |
| DELETE | `/alergias/:id` | Quitar alergia | Médico, Enfermero |
| POST | `/citas/:id/consulta` | Iniciar consulta (`EN_ATENCION`) | Médico |
| PUT | `/consultas/:id` | Signos, motivo, notas, diagnósticos | Médico (signos también Enfermero) |
| POST | `/consultas/:id/validar-alergias` | `{medicamentoIds[]}` → coincidencias | Médico |
| POST | `/consultas/:id/receta` | Emitir receta (`{detalles[]}`) | Médico |
| POST | `/consultas/:id/finalizar` | Finalizar (`COMPLETADA`) | Médico |
| GET | `/cie11?q=` | Buscar en catálogo CIE-11 | Médico |
| GET | `/medicamentos?q=` | Buscar medicamentos | Médico |
| GET | `/recetas/verificar/:folio` | Verificación pública de receta (folio, fecha, vigencia, estado; sin datos clínicos) | Público |
| GET | `/mi-historial` | Historial del paciente (RF-14) | Paciente |
| GET, POST, PATCH | `/admin/usuarios` | Gestión de usuarios | Admin |
| GET, POST | `/admin/sedes` | Gestión de sedes | Admin |
| PUT | `/admin/medicos/:id/horarios` | Reemplaza el horario semanal | Admin |
| GET | `/admin/bitacora?usuarioId=&accion=&desde=&hasta=` | Consulta de bitácora | Admin |
| POST | `/farmacia-simulada/reservas` | Servicio de farmacia simulado (9.6) | Interno |
| POST | `/dev/ejecutar-recordatorios` | Ejecuta CU-16 al momento (solo si `NODE_ENV=development`) | Admin |

**Formato de error:** `{ "error": { "codigo": "HORARIO_OCUPADO", "mensaje": "texto para el usuario" } }`

| HTTP | Códigos |
|---|---|
| 400 | `VALIDACION` (datos inválidos), `FUERA_DE_PLAZO`, `SIN_DIAGNOSTICO` |
| 401 | `NO_AUTENTICADO`, `CODIGO_INVALIDO`, `SESION_EXPIRADA` |
| 403 | `SIN_PERMISO` |
| 404 | `NO_ENCONTRADO` |
| 409 | `HORARIO_OCUPADO`, `CITA_DUPLICADA`, `ALERGIA_CONTRAINDICADA`, `TRANSICION_INVALIDA`, `DUPLICADO`, `HORARIO_TRASLAPADO` |
| 423 | `CUENTA_BLOQUEADA` |

### 9.6 Integraciones simuladas

| Servicio | Cómo se implementa en la versión 1 |
|---|---|
| Correo / SMS | Módulo `notificaciones` con una función `enviar(usuario, asunto, mensaje)` que imprime en consola y guarda en `Notificacion`. Debe poder cambiarse por un proveedor real sin tocar el resto del código. |
| Farmacia | Ruta interna `POST /api/farmacia-simulada/reservas` que recibe `{folio, items: [{medicamentoId, cantidad}]}` y responde `{codigoReserva: "FAR-<6 caracteres>", estado: "RESERVADA"}`; si algún medicamento tiene `cantidad > 10`, responde `{estado: "SIN_EXISTENCIA"}`. |
| Videoconsulta | Enlace `https://meet.jit.si/MediConnect-<idCita>-<8 caracteres aleatorios>`, generado al crear o reprogramar una cita virtual. |
| CIE-11 | Tabla `CatalogoCIE11` cargada por la semilla. |
| QR de receta | Librería `qrcode`; contiene la URL `http://localhost:5173/recetas/verificar/<folio>`. |
| Temporizador | `node-cron` cada 5 minutos, más la ruta de desarrollo `/api/dev/ejecutar-recordatorios` para probar RN-01 sin esperar. |

### 9.7 Datos semilla

La semilla (`npm run seed`) debe crear:

- **Sedes:** «Hospital Central MediConnect» (`HOSPITAL`) y «Clínica Norte» (`CLINICA`).
- **Usuarios de prueba**, todos con la contraseña indicada en `backend/.env.example` (`SEED_PASSWORD`): 1 administrador, 1 recepcionista, 1 enfermero, 4 médicos (Medicina General, Pediatría, Cardiología, Dermatología, repartidos en las dos sedes y con horario de lunes a viernes de 09:00 a 14:00) y 3 pacientes. Uno de los pacientes tiene alergia registrada a «penicilina».
- **Catálogo CIE-11** (mínimo 15 códigos comunes), por ejemplo: `CA00` Resfriado común, `BA00` Hipertensión esencial, `5A11` Diabetes mellitus tipo 2, `CA40` Neumonía, `DA42` Gastritis, `8A80` Migraña, `GB51` Pielonefritis aguda, `EA80` Dermatitis atópica.
- **Medicamentos** (mínimo 12) con `componenteActivo` y `familia`, incluyendo: Amoxicilina (familia penicilina), Ampicilina (familia penicilina), Paracetamol (analgésico), Ibuprofeno (AINE), Naproxeno (AINE), Metformina (biguanida), Losartán (ARA II), Omeprazol (inhibidor de bomba de protones), Loratadina (antihistamínico), Azitromicina (macrólido), Salbutamol (broncodilatador), Clotrimazol (antimicótico).
- **Citas de ejemplo** en distintos estados para el día actual y los siguientes.

La pantalla de login del frontend debe mostrar, solo en modo desarrollo, los correos de los usuarios de prueba.

### 9.8 Pantallas del frontend

| Rol | Pantallas |
|---|---|
| Público | Login, verificación 2FA, registro de paciente, verificación de receta por folio |
| Paciente | Inicio (próximas citas), buscar médico y agendar, detalle de cita (confirmar, cancelar, reprogramar, entrar a videoconsulta), lista de espera, mi historial |
| Recepcionista | Agenda del día con filtros, agendar para un paciente, registrar urgencia, lista de espera, búsqueda de pacientes |
| Médico | Agenda del día (urgencias primero), pantalla de consulta (expediente, alergias, signos vitales, notas, diagnósticos CIE-11, receta con alerta de alergias), expedientes |
| Enfermero | Agenda de su sede, expediente (alergias, antecedentes), registro de signos vitales |
| Administrador | Usuarios, sedes, horarios de médicos, bitácora |

Todas las pantallas muestran el nombre del usuario, su rol y un botón para cerrar sesión.

### 9.9 Definición de terminado

El sistema se considera terminado cuando:

1. `npm install`, `npm run seed` y `npm run dev` funcionan en una máquina limpia con Node.js 20+.
2. Cada criterio de aceptación de la sección 10 se cumple.
3. `npm test` pasa las pruebas de RNF-07.
4. El `README.md` del sistema explica instalación, ejecución y usuarios de prueba.

---

## 10. Criterios de aceptación

| Requisito | Dado | Cuando | Entonces |
|---|---|---|---|
| RF-01 | Un médico con el horario de las 10:00 libre | El paciente agenda una cita virtual a las 10:00 | La cita queda `AGENDADA` con enlace de video, las 10:00 ya no aparecen como libres y la confirmación se muestra en ≤ 2 s en el 95 % de 100 pruebas |
| RF-01 | Dos usuarios eligen el mismo horario | Ambos confirman casi al mismo tiempo | Solo uno obtiene la cita; el otro recibe `409 HORARIO_OCUPADO` |
| RF-02 / RN-06 | Una cita de un paciente que empieza en 1 h | El paciente intenta cancelarla | Recibe `FUERA_DE_PLAZO`; el recepcionista sí puede cancelarla |
| RF-06 | Un usuario con credenciales correctas | Escribe un código de 2FA vencido | Recibe `CODIGO_INVALIDO` y puede pedir otro |
| RNF-04 | Un usuario con sesión iniciada | Pasa 15 min sin hacer peticiones | La siguiente petición responde `401 SESION_EXPIRADA` |
| RN-01 | Una cita `AGENDADA` a 18 h, sin confirmar, y un paciente `EN_ESPERA` con ese médico | Corre el temporizador | La cita queda `CANCELADA` con motivo «Sin confirmación», el paciente en espera obtiene una cita `AGENDADA` en el mismo horario y su inscripción pasa a `ASIGNADO` |
| RN-01 | La misma situación sin nadie en lista de espera | Corre el temporizador | La cita sigue `AGENDADA` |
| RN-02 | Un paciente con alergia registrada a «penicilina» | El médico agrega amoxicilina a la receta | Aparece la alerta crítica en ≤ 1 s, la receta no se puede emitir y el 100 % de 20 casos de prueba con alergias registradas quedan bloqueados |
| RN-05 | Dos recetas emitidas el 27/11/2026 | Se consultan sus folios | Son `RX-20261127-00001` y `RX-20261127-00002` |
| RN-07 | Una consulta sin diagnósticos | El médico intenta finalizarla | Recibe `SIN_DIAGNOSTICO` |
| RNF-01 | El sistema desplegado | Se escanean los endpoints y se revisa la base de datos | El 100 % negocia TLS 1.3 (en despliegue), las conexiones TLS 1.2 se rechazan y los campos marcados `<<cifrado>>` no se leen en texto plano en SQLite |
| RNF-06 | Un paciente autenticado | Pide `GET /api/pacientes/<id de otro paciente>/expediente` | Recibe `403 SIN_PERMISO` |
| RF-12 | Un médico abre un expediente | Se consulta la bitácora | Existe un registro con su usuario, acción `VER_EXPEDIENTE`, entidad, IP y fecha; no hay ruta para editarlo o borrarlo |

---

## 11. Negociación de requisitos (WinWin)

### Conflicto 1: liberación automática de cupos

| Campo | Contenido |
|---|---|
| En conflicto | RN-01 (liberación automática) vs. RF-02; Carlos Mendoza (Recepción) vs. Dra. Elena Ruiz (Dirección Médica) |
| Posición A | Cancelar automáticamente las citas no confirmadas a las 6 h del recordatorio para aprovechar los cupos. |
| Posición B | No cancelar a pacientes que no vieron el aviso (adultos mayores, pacientes en seguimiento). |
| Opciones | 1. Cancelar siempre. 2. Nunca cancelar. 3. Segundo recordatorio y cancelar solo si hay lista de espera. |
| Decisión | Opción 3; es la RN-01 vigente. |
| Justificación | Se liberan cupos solo cuando hay demanda real y el paciente recibe un segundo aviso. |

### Conflicto 2: 2FA y agilidad clínica

| Campo | Contenido |
|---|---|
| En conflicto | RNF-01 y RES-01 (seguridad) vs. RF-03 y RF-04 (agilidad); Ing. Mónica Valdés (Seguridad) vs. Dra. Elena Ruiz |
| Posición A | 2FA en cada acceso al expediente. |
| Posición B | Pedir el código en cada expediente retrasa consultas y urgencias. |
| Opciones | 1. 2FA en cada acceso. 2. 2FA solo al iniciar sesión, sesión abierta todo el día. 3. 2FA al iniciar sesión, cierre tras 15 min de inactividad y bitácora de cada expediente consultado. |
| Decisión | Opción 3; son RF-06, RNF-04 y RF-12 vigentes. |
| Justificación | Mantiene control de acceso y trazabilidad sin interrumpir al médico en cada paciente. |

---

## 12. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 21/10/2026 | Taller de análisis: 12 requisitos, casos de uso, modelo de dominio, arquitectura, negociación y 3 requisitos formales. |
| 2.0 | 27/11/2026 | Corrección de los 19 hallazgos de la revisión con IA (ver tabla siguiente). |

| Hallazgo | Corrección en v2 |
|---|---|
| C1 Estados de la cita | Estado inicial `AGENDADA`, nuevo estado `NO_ASISTIO`, diagrama y tabla de transiciones (sección 6) |
| C2 Versiones duplicadas | Una sola tabla vigente (sección 3); RF-01, RF-04, RN-01, RN-02 y RNF-01 ya integran la negociación y la formalización |
| C3 Funciones sin requisito | Nuevos RF-06 a RF-17 |
| C4 Casos de uso sin ficha | 16 casos de uso con tabla y ficha (sección 4) |
| C5 Entidades sin definir | Modelo completo con 19 clases y 5 enumeraciones (sección 5) |
| C6 Sin especificación técnica | Sección 9: stack, estructura, autenticación, permisos, API, errores, integraciones, semilla y pantallas |
| M1 Alergias | Entidad `Alergia` en el expediente y `Medicamento` con componente activo y familia |
| M2 Farmacia y QR | Contrato de farmacia simulada, formato de folio (RN-05) y contenido del QR |
| M3 CIE-11 | Catálogo local cargado por la semilla (RES-02) |
| M4 Roles | Actores Enfermero y Administrador, enumeración `Rol` y matriz de permisos (9.4) |
| M5 Sedes y duración | Entidad `Sede`, `HorarioMedico` y citas de 30 min (RN-03) |
| M6 Telemedicina y app móvil | Enlace Jitsi (RF-10) y versión 1 web responsiva (RNF-05) |
| M7 RNF poco verificables | RNF-01 con campos concretos, RNF-03 marcado como de infraestructura, RES-01 traducida a controles |
| M8 Diagrama de casos de uso | Casos de uso del paciente agregados y notación corregida |
| m1 Texto de plantilla | Eliminado |
| m2 Tiempos dispersos | Reunidos en RNF-02 |
| m3 Sin secuencias | Diagramas de secuencia (sección 7) |
| m4 Prioridad de RN-01 | Cambiada a *Should* |
| m5 Signos vitales | Campos con tipo y unidad en `Consulta` |

**Decisiones nuevas en la v2 que el equipo debe validar:** plazo de 2 h para que el paciente cancele (RN-06), citas de 30 min y agenda a 90 días (RN-03), un médico por sede, SQLite como base de datos, notificaciones y farmacia simuladas, y Jitsi para la videoconsulta.
