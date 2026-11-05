# MediConnect Plus: Ingeniería de Requisitos

Documento de análisis de requisitos del **Sistema de Gestión Hospitalaria y Telemedicina «MediConnect Plus»**.
Equipo: **Pierre Junior** y **Cesar Melendez**.

| Archivo | Contenido |
|---|---|
| `README.md` | Este documento: requisitos, casos de uso, modelo de dominio, arquitectura, negociación y requisitos formales |
| `*.puml` | Código fuente PlantUML de los diagramas |
| `*.png` | Diagramas exportados a PNG (los que se ven en este README) |

---

## Taller: Análisis de requisitos, del proyecto al modelo

**Materia:** Ingeniería de Requisitos
**Unidad II:** Elicitación y análisis de requisitos
**Duración:** 80 minutos
**Modalidad:** equipos de 3 o 4 estudiantes
**Entregable:** este mismo archivo `.md` completado (más su exportación a PDF)

---

## 0. Datos del equipo

| Campo | Respuesta |
|---|---|
| Nombre del proyecto | MediConnect Plus: Sistema de Gestión Hospitalaria y Telemedicina |
| Integrantes | Pierre Junior, Cesar Melendez |
| Fecha | 21/10/2026 |

**Roles del equipo** (asignen uno por persona; en equipos de 3, una persona toma dos roles):

| Rol | Responsable | Función |
|---|---|---|
| Analista líder | Pierre Junior | Coordina el tiempo y revisa la coherencia del documento |
| Modelador | Cesar Melendez | Escribe y renderiza los diagramas PlantUML |
| Arquitecto | Pierre Junior | Propone la arquitectura y la matriz de trazabilidad |
| Relator | Cesar Melendez | Documenta la negociación y presenta la conclusión final |

---

## Objetivo

Producir un mini documento de análisis de requisitos de su proyecto real que cubra los cinco elementos de la unidad: **clasificación, modelamiento conceptual, diseño arquitectónico y asignación, negociación y análisis formal**.

## Distribución del tiempo

| Tiempo | Bloque | Producto |
|---|---|---|
| 0-10 min | Contexto | Problema, alcance e interesados |
| 10-25 min | 1. Clasificación | Tabla de 12 requisitos clasificados y priorizados |
| 25-40 min | 2. Modelamiento conceptual | Diagrama de casos de uso y diagrama de clases (PlantUML) |
| 40-50 min | 3. Arquitectura y asignación | Diagrama de componentes y matriz de trazabilidad |
| 50-62 min | 4. Negociación | 2 conflictos resueltos con formato WinWin |
| 62-75 min | 5. Análisis formal | 3 requisitos reescritos y verificados |
| 75-80 min | Cierre | Revisión, entrega y conclusión oral de 1 minuto |

> **Tip de tiempo:** el Modelador puede empezar los diagramas del bloque 2 mientras los demás terminan la clasificación. Si el tiempo no alcanza, reduzcan a 8 requisitos y hagan solo el diagrama de casos de uso.

---

## Bloque de contexto (0-10 min)

### Descripción del proyecto

Escriban en 3 líneas: el problema que resuelve el proyecto, su alcance (qué incluye y qué no) y a quién beneficia.

> **Problema:** la red MediConnect Plus (3 hospitales, 10 clínicas y telemedicina) opera con sistemas heredados aislados y expedientes en papel, lo que provoca retrasos en citas, recetas duplicadas y falta de trazabilidad.<br>
> **Alcance:** incluye agendamiento de citas con confirmación y lista de espera, expediente clínico único, consulta con diagnóstico CIE-11, receta electrónica vinculada a farmacia, telemedicina cifrada, 2FA y auditoría; no incluye facturación, nómina, pagos en línea ni integración con aseguradoras.<br>
> **Beneficiarios:** pacientes, médicos especialistas, enfermeros y personal de recepción de toda la red.

### Interesados (mínimo 4)

| # | Interesado | Rol | Qué espera del sistema |
|---|---|---|---|
| 1 | Dra. Elena Ruiz | Directora Médica | Un expediente clínico único, registro de consultas con CIE-11 y recetas seguras con alerta de alergias |
| 2 | Carlos Mendoza | Coordinador de Recepción y Citas | Agendar, reprogramar y cancelar citas, confirmar asistencia, manejar la lista de espera y registrar urgencias |
| 3 | Ing. Mónica Valdés | Responsable de Seguridad e Infraestructura | Autenticación 2FA, bitácora de auditoría inmutable, cifrado de datos y telemedicina segura |
| 4 | Paciente | Usuario final (web y móvil) | Buscar médicos, agendar o cancelar citas, recibir recordatorios y entrar a la videoconsulta |

---

## Bloque 1. Clasificación de requisitos (10-25 min)

**Instrucciones:** redacten mínimo **12 requisitos** del proyecto y clasifíquenlos.

- **Tipo:** Funcional (RF), No funcional (RNF), Restricción (RES) o Regla de negocio (RN).
- **Categoría ISO 25010** (solo para RNF): rendimiento, seguridad, usabilidad, fiabilidad, mantenibilidad, compatibilidad, portabilidad, adecuación funcional.
- **Prioridad MoSCoW:** *Must* (indispensable), *Should* (importante), *Could* (deseable), *Won't* (no en esta versión).
- **ID único:** `RF-01`, `RNF-01`, `RES-01`, `RN-01`...

| ID | Descripción del requisito | Tipo | Categoría ISO 25010 | Prioridad MoSCoW |
|---|---|---|---|---|
| RF-01 | El sistema debe permitir al paciente o al recepcionista agendar una cita presencial o virtual, verificando que el horario del médico esté libre. | Funcional | N/A | Must |
| RF-02 | El sistema debe permitir al paciente o al recepcionista reprogramar o cancelar una cita existente, registrando el motivo. | Funcional | N/A | Must |
| RF-03 | El sistema debe permitir al médico registrar en cada consulta los signos vitales, el diagnóstico y las notas de evolución. | Funcional | N/A | Must |
| RF-04 | El sistema debe mantener un único expediente clínico por paciente, compartido en toda la red, con antecedentes, alergias, diagnósticos y notas. | Funcional | N/A | Must |
| RF-05 | El sistema debe permitir al médico emitir una receta electrónica con folio único y código QR, asociada a la consulta. | Funcional | N/A | Must |
| RNF-01 | Toda la información médica debe estar cifrada en tránsito y en reposo. | No funcional | Seguridad | Must |
| RNF-02 | La búsqueda de horarios disponibles al agendar una cita (RF-01) debe responder en 1.2 s o menos con 500 usuarios concurrentes. | No funcional | Rendimiento | Should |
| RNF-03 | El sistema debe tener una disponibilidad anual mínima de 99.9 %. | No funcional | Fiabilidad | Should |
| RES-01 | El tratamiento de datos personales y de salud debe cumplir con HIPAA (referencia) y la LFPDPPP. | Restricción | N/A | Must |
| RES-02 | Los diagnósticos deben codificarse con el estándar CIE-11 vigente de la OMS. | Restricción | N/A | Must |
| RN-01 | El recordatorio se envía 24 h antes de la cita; si el paciente no confirma en las 6 h siguientes (18 h antes de la cita), la cita se cancela y el cupo pasa al siguiente paciente de la lista de espera. | Regla de negocio | N/A | Could |
| RN-02 | Si un medicamento está contraindicado por una alergia registrada del paciente, se bloquea la emisión de la receta y se alerta al médico. | Regla de negocio | N/A | Must |

**Autoevaluación rápida:**

- [x] Cada requisito tiene un ID único
- [x] Hay al menos un requisito de cada tipo
- [x] Los RNF tienen una categoría ISO 25010
- [x] No todos los requisitos son *Must*

---

## Bloque 2. Modelamiento conceptual (25-40 min)

**Instrucciones:** elaboren **dos modelos** con PlantUML embebido en este archivo. Reemplacen el contenido de las plantillas con los datos de su proyecto. Si necesitan ayuda con la sintaxis, consulten la guía `guia_markdown_plantuml.md`.

### 2.1 Diagrama de casos de uso (actores y mínimo 5 casos de uso)

![Diagrama de casos de uso](casos_uso.png)

<details>
<summary>Ver código PlantUML (<code>casos_uso.puml</code>)</summary>

```plantuml
@startuml CasosDeUso_MediConnect
skinparam monochrome false
skinparam roundcorner 10
skinparam packageStyle rectangle
left to right direction

actor "Paciente" as pac
actor "Médico Especialista" as med
actor "Personal Recepción" as rec
actor "Servicio Farmacia" as far <<Sistema Externo>>
actor "Motor de Notificaciones" as notif <<Servicio>>

rectangle "MediConnect Plus - Núcleo Clínico" {
    usecase "CU-01: Agendar Cita Médica" as UC1
    usecase "CU-02: Cancelar / Reprogramar Cita" as UC2
    usecase "CU-03: Realizar Consulta Médica" as UC3
    usecase "CU-04: Gestionar Expediente Electrónico" as UC4
    usecase "CU-05: Emitir Receta Digital" as UC5
    usecase "CU-06: Validar Alergias de Paciente" as UC6
    usecase "CU-07: Iniciar Sesión con 2FA" as UC7
    usecase "CU-08: Reservar Medicamentos" as UC8
    usecase "CU-09: Despachar a Lista de Espera" as UC9
}

' Relaciones de Actores
pac --> UC1
pac --> UC2
rec --> UC1
rec --> UC2
med --> UC3

' Relaciones Include y Extend
UC1 ..> UC7 : <<include>>
UC3 ..> UC7 : <<include>>
UC3 ..> UC4 : <<include>>
UC3 ..> UC5 : <<include>>

UC5 ..> UC6 : <<include>>
UC5 ..> UC8 : <<include>>
UC8 --> far

UC2 ..> UC9 : <<extend>> : si tiempo límite expiró
UC1 ..> notif : genera recordatorio
@enduml
```

</details>

**Descripción breve de los casos de uso** (relacionen cada uno con los requisitos del bloque 1):

| Caso de uso | Actor principal | Requisitos que cubre |
|---|---|---|
| CU-01 | Paciente, Personal Recepción | RF-01, RNF-02 |
| CU-02 | Paciente, Personal Recepción | RF-02, RN-01 (vía CU-09) |
| CU-03 | Médico Especialista | RF-03, RES-02 |
| CU-04 | Médico Especialista (incluido desde CU-03) | RF-04, RES-01 |
| CU-05 | Médico Especialista (incluido desde CU-03) | RF-05, RN-02 (vía CU-06) |

### 2.2 Modelo de dominio / diagrama de clases conceptual (mínimo 5 entidades)

![Diagrama de clases (modelo de dominio)](diagrama_clases.png)

<details>
<summary>Ver código PlantUML (<code>diagrama_clases.puml</code>)</summary>

```plantuml
@startuml DiagramaClases_MediConnect
skinparam classAttributeIconSize false
skinparam class {
    BackgroundColor White
    ArrowColor #2B6CB0
    BorderColor #1A365D
}

abstract class Usuario {
    - idUsuario: UUID
    - nombreCompleto: String
    - correoElectronico: String
    - telefono: String
    - passwordHash: String
    - activo: Boolean
    + autenticar(token2FA: String): Boolean
    + actualizarPerfil(): void
}

class Paciente {
    - nss: String
    - fechaNacimiento: LocalDate
    - grupoSanguineo: String
    - alergiasConocidas: List<String>
    + consultarHistorial(): HistorialMedico
    + agendarCita(medico: Medico, fechaHora: LocalDateTime): Cita
}

class Medico {
    - cedulaProfesional: String
    - especialidad: String
    - horarioConsulta: Horario
    + atenderCita(cita: Cita): Consulta
    + recetarMedicamento(receta: Receta): void
}

class Cita {
    - idCita: UUID
    - fechaHora: LocalDateTime
    - estado: EstadoCita
    - modalidad: ModalidadConsulta
    + confirmarAsistencia(): void
    + cancelar(motivo: String): void
}

class ExpedienteClinico {
    - idExpediente: UUID
    - fechaCreacion: LocalDate
    - antecedentesPatologicos: String
    + agregarDiagnostico(diag: Diagnostico): void
}

class Consulta {
    - idConsulta: UUID
    - signosVitales: Map<String, Float>
    - motivoConsulta: String
    - notasEvolucion: String
    + emitirReceta(): Receta
}

class Receta {
    - folioReceta: String
    - fechaVigencia: LocalDate
    - surtida: Boolean
    + agregarMedicamento(item: DetalleMedicamento): void
}

enum EstadoCita {
    PENDIENTE
    CONFIRMADA
    EN_ATENCION
    COMPLETADA
    CANCELADA
}

' Relaciones
Usuario <|-- Paciente
Usuario <|-- Medico
Paciente "1" *-- "1" ExpedienteClinico : posee
Paciente "1" -- "0..*" Cita : solicita
Medico "1" -- "0..*" Cita : atiende
Cita "1" o-- "0..1" Consulta : deriva en
ExpedienteClinico "1" *-- "0..*" Consulta : historial
Consulta "1" *-- "0..1" Receta : genera
@enduml
```

</details>

**Pregunta de revisión:** ¿cada entidad del modelo aparece mencionada en al menos un requisito de la tabla del bloque 1? Si no, falta un requisito o sobra una entidad.

> Paciente, Medico y Cita aparecen en RF-01 y RF-02; ExpedienteClinico en RF-04; Consulta en RF-03; Receta en RF-05 y RN-02; EstadoCita se usa en RF-02 y RN-01 (cita cancelada, confirmada). La única que no aparece es **Usuario**: es la clase abstracta de la que heredan Paciente y Medico, y se relaciona con la autenticación 2FA (RF-14 del SRS), que no entró en estos 12 requisitos. No sobra; falta ese requisito en la tabla.

---

## Bloque 3. Diseño arquitectónico y asignación (40-50 min)

**Instrucciones:** propongan una arquitectura de alto nivel con **4 o más componentes** (por ejemplo: capas, cliente-servidor, microservicios) y asignen cada requisito al componente responsable.

### 3.1 Estilo arquitectónico elegido

| Estilo | Justificación (1-2 líneas) |
|---|---|
| Arquitectura en capas (cliente-servidor de 3 capas) | Separa la interfaz web/móvil, la lógica de citas y la lógica clínica, y los datos, lo que permite cifrar y auditar el acceso a la base de datos en un solo punto e integrar la farmacia como servicio externo por API. |

### 3.2 Diagrama de componentes

![Diagrama de componentes](componentes.png)

<details>
<summary>Ver código PlantUML (<code>componentes.puml</code>)</summary>

```plantuml
@startuml
skinparam componentStyle rectangle

package "Capa de presentación" {
  [Portal Web / App Móvil] as UI
}

package "Capa de lógica" {
  [Servicio de Citas] as SA
  [Servicio Clínico] as SB
}

package "Capa de datos" {
  database "DB MediConnect" as DB
}

[Servicio Farmacia] as EXT

UI --> SA : solicita
UI --> SB : solicita
SA --> DB : lee / escribe
SB --> DB : lee / escribe
SB --> EXT : consume API
@enduml
```

</details>

### 3.3 Matriz de trazabilidad (requisito → componente)

Marquen con una **X** el componente responsable de cada requisito. Ajusten las columnas a los componentes de su diagrama.

| Requisito | Portal Web / App Móvil | Servicio de Citas | Servicio Clínico | DB MediConnect | Servicio Farmacia |
|---|:---:|:---:|:---:|:---:|:---:|
| RF-01 | X | X | | X | |
| RF-02 | X | X | | X | |
| RF-03 | X | | X | X | |
| RF-04 | X | | X | X | |
| RF-05 | X | | X | X | X |
| RNF-01 | X | X | X | X | |
| RNF-02 | | X | | X | |
| RNF-03 | | X | X | X | |
| RES-01 | | | X | X | |
| RES-02 | | | X | | |
| RN-01 | | X | | | |
| RN-02 | | | X | | X |

**Verificación:**

- [x] Todos los requisitos están asignados al menos a un componente
- [x] Todos los componentes tienen al menos un requisito asignado (si alguno no tiene, ¿para qué existe?)

---

## Bloque 4. Negociación de requisitos (50-62 min)

**Instrucciones:**

1. Identifiquen **2 conflictos** entre requisitos o entre interesados (ejemplos: seguridad vs. usabilidad, costo vs. alcance, rendimiento vs. costo de infraestructura).
2. Realicen un **juego de roles de 6 minutos** por conflicto: dos integrantes defienden posiciones opuestas y los demás median.
3. Documenten el acuerdo con el formato WinWin: **conflicto → opciones → decisión → requisito modificado**.

### Conflicto 1

| Campo | Contenido |
|---|---|
| Requisitos o interesados en conflicto | RN-01 (liberación automática del cupo) vs. RF-02; Carlos Mendoza (Recepción) vs. Dra. Elena Ruiz (Dirección Médica) |
| Posición A (quién y qué defiende) | Carlos Mendoza: cancelar automáticamente las citas no confirmadas a las 6 h para aprovechar los cupos y reducir la lista de espera. |
| Posición B (quién y qué defiende) | Dra. Elena Ruiz: no cancelar a pacientes que no vieron el SMS o el correo (por ejemplo, adultos mayores o pacientes en seguimiento), porque perder la cita afecta su tratamiento. |
| Opciones consideradas | 1. Cancelar automáticamente a las 6 h sin excepción. <br> 2. No cancelar nunca; solo marcar la cita como "sin confirmar". <br> 3. Enviar un segundo recordatorio a las 3 h y cancelar a las 6 h solo si hay pacientes en la lista de espera. |
| Decisión tomada | Opción 3. |
| Justificación | Recepción sigue liberando cupos cuando hay demanda real y el paciente recibe un segundo aviso antes de perder la cita; si nadie espera ese horario, cancelar no aporta nada. |
| Requisito modificado (ID y nuevo texto) | RN-01: El recordatorio se envía 24 h antes de la cita y, si no hay confirmación, un segundo recordatorio 3 h después; si el paciente no confirma en las 6 h siguientes al primer recordatorio (18 h antes de la cita) y hay pacientes en la lista de espera, la cita se cancela y el cupo pasa al primero de la lista. |

### Conflicto 2

| Campo | Contenido |
|---|---|
| Requisitos o interesados en conflicto | RNF-01 y RES-01 (seguridad y privacidad) vs. RF-03 y RF-04 (agilidad en consulta); Ing. Mónica Valdés (Seguridad) vs. Dra. Elena Ruiz (Dirección Médica) |
| Posición A (quién y qué defiende) | Ing. Mónica Valdés: exigir 2FA en cada acceso al expediente clínico para cumplir HIPAA y la LFPDPPP. |
| Posición B (quién y qué defiende) | Dra. Elena Ruiz: pedir el código 2FA en cada expediente retrasa las consultas y las urgencias; el médico necesita abrir expedientes de forma continua durante su turno. |
| Opciones consideradas | 1. 2FA en cada acceso al expediente. <br> 2. 2FA solo al iniciar sesión, con sesión abierta todo el día. <br> 3. 2FA al iniciar el turno y nueva autenticación tras 15 min de inactividad, con registro en la bitácora de cada expediente consultado. |
| Decisión tomada | Opción 3. |
| Justificación | Mantiene el control de acceso y la trazabilidad que pide Seguridad sin interrumpir al médico en cada paciente; el cierre por inactividad protege equipos que se quedan abiertos. |
| Requisito modificado (ID y nuevo texto) | RF-04: El sistema debe mantener un único expediente clínico por paciente, compartido en toda la red, con antecedentes, alergias, diagnósticos y notas; solo podrán acceder médicos y enfermeros autenticados con 2FA al inicio de su turno, y la sesión se cerrará tras 15 min de inactividad. |

> **Atención:** el docente puede pasar por su equipo como "cliente difícil" e introducir un cambio de último minuto. Registren aquí cómo lo manejaron.
>
> No se presentó un cambio de último minuto durante la sesión.

---

## Bloque 5. Análisis formal de requisitos (62-75 min)

**Instrucciones:** elijan **3 requisitos críticos** (de prioridad *Must*) y reescríbanlos de forma no ambigua con una de estas plantillas.

**Plantilla EARS:**

```text
Cuando <evento o condición>, el sistema deberá <respuesta medible>.
```

**Plantilla Given/When/Then:**

```text
Dado <contexto inicial>
Cuando <acción del usuario o evento>
Entonces <resultado observable y medible>
```

### Requisito formal 1

| Campo | Contenido |
|---|---|
| ID original | RF-01 |
| Texto original (ambiguo) | El sistema debe permitir al paciente o al recepcionista agendar una cita presencial o virtual, verificando que el horario del médico esté libre. (No dice en qué estado queda la cita, qué pasa si el horario se ocupa ni en cuánto tiempo responde.) |
| Texto reescrito | (EARS) Cuando el paciente o el recepcionista seleccione médico, fecha, hora y modalidad (presencial o virtual) y el horario siga libre, el sistema deberá registrar la cita en estado AGENDADA, bloquear ese horario y mostrar la confirmación con sede o enlace virtual en 2 s o menos; si el horario ya fue ocupado, el sistema deberá avisarlo y volver a mostrar los horarios disponibles. |
| Criterio de aceptación medible | Dado un médico con el horario 10:00 libre<br>Cuando el paciente agenda una cita virtual a las 10:00<br>Entonces la cita queda en estado AGENDADA, el horario 10:00 ya no aparece como disponible y la confirmación se muestra en ≤ 2 s en el 95 % de 100 pruebas. |

### Requisito formal 2

| Campo | Contenido |
|---|---|
| ID original | RN-02 |
| Texto original (ambiguo) | Si un medicamento está contraindicado por una alergia registrada del paciente, se bloquea la emisión de la receta y se alerta al médico. (No define cómo se detecta la contraindicación ni cómo debe mostrarse la alerta.) |
| Texto reescrito | (EARS) Cuando el médico agregue a la receta un medicamento cuyo componente activo coincida con una alergia registrada en el expediente del paciente, el sistema deberá bloquear el botón de emitir receta y mostrar en 1 s o menos una alerta crítica con el medicamento y la alergia, que el médico debe atender (quitar o cambiar el medicamento) para continuar. |
| Criterio de aceptación medible | Dado un paciente con alergia registrada a la penicilina<br>Cuando el médico agrega amoxicilina a la receta<br>Entonces aparece la alerta crítica en ≤ 1 s, la receta no se puede emitir y el 100 % de 20 casos de prueba con alergias registradas quedan bloqueados. |

### Requisito formal 3

| Campo | Contenido |
|---|---|
| ID original | RNF-01 |
| Texto original (ambiguo) | Toda la información médica debe estar cifrada en tránsito y en reposo. (No indica qué algoritmo ni qué versión de protocolo se aceptan.) |
| Texto reescrito | (EARS) Cuando se transmita información médica entre cliente y servidor o entre servicios, el sistema deberá usar TLS 1.3 y rechazar conexiones con versiones anteriores; cuando se almacene, deberá cifrarla con AES-256. |
| Criterio de aceptación medible | Dado el sistema desplegado<br>Cuando se escanean todos los endpoints con una herramienta de análisis TLS y se intenta conectar con TLS 1.2<br>Entonces el 100 % de los endpoints negocia TLS 1.3, el 100 % de las conexiones TLS 1.2 se rechaza y la revisión de la base de datos confirma cifrado AES-256 en las tablas clínicas. |

### Lista de verificación de calidad

Marquen con una **X** si el requisito cumple. Si algún cuadro queda vacío, corrijan el requisito.

| Criterio | Req. 1 | Req. 2 | Req. 3 |
|---|:---:|:---:|:---:|
| **Completo:** no le falta información para implementarlo | X | X | X |
| **Consistente:** no contradice otro requisito | X | X | X |
| **Verificable:** se puede probar con un criterio medible | X | X | X |
| **No ambiguo:** admite una sola interpretación | X | X | X |
| **Trazable:** tiene ID y está asignado a un componente | X | X | X |

> **Señales de ambigüedad:** palabras como *rápido*, *fácil*, *adecuado*, *amigable*, *etc.*, *y/o*, *normalmente*. Sustitúyanlas por cifras (por ejemplo, "en menos de 2 segundos para el 95 % de las consultas").

---

## Cierre (75-80 min)

- [ ] Revisamos que los dos diagramas PlantUML se rendericen sin errores
- [ ] Revisamos que las tablas se vean correctamente en la vista previa
- [ ] Exportamos el documento a PDF
- [ ] Subimos el entregable
- [ ] El relator preparó su conclusión oral de 1 minuto

### Conclusión del relator

**Principal hallazgo o riesgo detectado durante el análisis:**

> El mayor riesgo es el equilibrio entre seguridad y agilidad clínica: el 2FA, el cifrado y la cancelación automática protegen a la red, pero si se aplican sin negociar con médicos y recepción frenan la atención; además, la autenticación 2FA (clase Usuario) quedó fuera de estos 12 requisitos y debe agregarse.

---

## Rúbrica de evaluación (100 puntos)

| Criterio | Excelente | Suficiente | Insuficiente | Puntos |
|---|---|---|---|:---:|
| **Clasificación y priorización** | 12+ requisitos, bien clasificados, con ISO 25010 y MoSCoW coherente (18-20) | 8-11 requisitos o errores menores de clasificación (12-17) | Menos de 8 o clasificación incorrecta (0-11) | /20 |
| **Modelos conceptuales** | Ambos modelos completos, coherentes entre sí y con los requisitos (18-20) | Modelos incompletos o con inconsistencias leves (12-17) | Falta un modelo o no se relacionan con los requisitos (0-11) | /20 |
| **Arquitectura y trazabilidad** | 4+ componentes, matriz completa y sin requisitos huérfanos (18-20) | Matriz con algunos requisitos sin asignar (12-17) | Sin matriz o arquitectura incoherente (0-11) | /20 |
| **Negociación documentada** | 2 conflictos reales, con opciones, decisión justificada y requisito modificado (18-20) | 2 conflictos con justificación débil, o solo 1 completo (12-17) | Conflictos superficiales o sin decisión documentada (0-11) | /20 |
| **Formalización y calidad** | 3 requisitos en EARS/GWT, medibles y con lista de verificación aplicada (14-15) | Requisitos reescritos pero con criterios poco medibles (9-13) | Sin reescritura o siguen siendo ambiguos (0-8) | /15 |
| **Organización y trabajo en equipo** | Documento ordenado, PlantUML renderiza, roles cumplidos (5) | Detalles menores de formato (3-4) | Documento desordenado o sin renderizar (0-2) | /5 |
| | | | **TOTAL** | **/100** |

**Retroalimentación del docente:**

> &nbsp;
>
> &nbsp;
