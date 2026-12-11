# Feature Specification: Ofertas y solicitudes de oportunidades

**Feature Branch**: `001-ofertas-solicitudes`

**Created**: 2026-12-11

**Status**: Draft

**Input**: User description: "JobLink es una plataforma orientada a jóvenes que buscan adquirir experiencia laboral y oportunidades profesionales. Una misma cuenta permite buscar y publicar ofertas. Tanto empresas como particulares pueden publicar trabajos a tiempo completo, parcial, temporal y proyectos colaborativos. Los usuarios pueden buscar y filtrar ofertas, consultar sus detalles y enviar solicitudes para participar. Los publicadores pueden consultar las solicitudes recibidas y aceptarlas o rechazarlas. Los solicitantes pueden consultar el estado de sus solicitudes. No se incluye la mejora del currículum mediante IA ni el sistema de niveles de experiencia."

## Clarifications

### Session 2026-12-11

- Q: ¿Puede un usuario volver a solicitar una oferta después de que su solicitud anterior haya sido rechazada? → A: Se puede volver a solicitar mientras la oferta esté disponible.
- Q: ¿Las ofertas de JobLink deben ser siempre remuneradas o pueden publicarse también oportunidades sin remuneración? → A: Pueden ser remuneradas o no remuneradas, pero la compensación debe indicarse claramente.
- Q: Cuando el publicador acepta una solicitud, ¿puede aceptar también otras solicitudes para la misma oferta? → A: El publicador define un número máximo de participantes al publicar la oferta.
- Q: ¿Qué información debe enviar un usuario cuando solicita participar en una oferta? → A: Se envía el perfil del usuario y un mensaje breve opcional.
- Q: ¿Quién puede consultar el perfil del solicitante y su mensaje breve asociado a una solicitud? → A: Solo el solicitante y el publicador pueden verlo tras enviar la solicitud.

### Aclaración posterior a /speckit-clarify — 2026-12-11

- Cuando una oferta alcanza el número máximo de participantes aceptados, las solicitudes restantes se mantienen pendientes por si algún candidato aceptado abandona. Mientras el número de participantes aceptados alcance el máximo establecido, no se pueden aceptar más participantes. Queda por definir cómo se registra y gestiona el abandono de un candidato aceptado.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Descubrir oportunidades relevantes (Priority: P1)

Como usuario de JobLink, quiero buscar y filtrar ofertas para encontrar oportunidades laborales o proyectos que se ajusten a mis intereses y disponibilidad.

**Why this priority**: Es el punto de entrada principal para que los jóvenes encuentren oportunidades y para que las ofertas publicadas tengan visibilidad.

**Independent Test**: Con ofertas existentes, un usuario puede realizar una búsqueda, aplicar filtros y abrir una oferta desde los resultados.

**Acceptance Scenarios**:

1. **Given** que existen ofertas publicadas, **When** el usuario busca por una palabra clave, **Then** se muestran las ofertas cuyo título, descripción o categoría coincide con la búsqueda.
2. **Given** que existen ofertas de distintos tipos, **When** el usuario filtra por modalidad, **Then** solo se muestran ofertas que corresponden a la modalidad seleccionada: tiempo completo, tiempo parcial, temporal o proyecto colaborativo.
3. **Given** que una oferta aparece en los resultados, **When** el usuario consulta su detalle, **Then** puede ver como mínimo el título, descripción, tipo de trabajo, requisitos, ubicación o modalidad remota, publicador y forma de participar.

---

### User Story 2 - Publicar una oportunidad (Priority: P1)

Como empresa o particular, quiero publicar una oferta para encontrar personas interesadas en un trabajo o proyecto.

**Why this priority**: Sin una oferta clara y accesible no puede existir el flujo de solicitudes ni el intercambio de oportunidades de la plataforma.

**Independent Test**: Un usuario autenticado puede completar los datos obligatorios, publicar una oferta y verla disponible en la búsqueda.

**Acceptance Scenarios**:

1. **Given** que el usuario está autenticado, **When** completa los campos obligatorios y selecciona un tipo de trabajo válido, **Then** puede publicar la oferta.
2. **Given** que el usuario intenta publicar sin completar un dato obligatorio, **When** confirma la publicación, **Then** el sistema identifica los campos pendientes y no publica la oferta.
3. **Given** que una oferta se ha publicado correctamente, **When** cualquier usuario la busca, **Then** la oferta aparece con estado disponible y sus datos coinciden con lo introducido por el publicador.

---

### User Story 3 - Solicitar participar en una oferta (Priority: P1)

Como usuario interesado, quiero enviar una solicitud a una oferta para que el publicador valore mi participación.

**Why this priority**: Convierte el interés por una oferta en una oportunidad concreta de contacto y colaboración.

**Independent Test**: Un usuario autenticado puede abrir una oferta disponible, enviar una solicitud y comprobar que la solicitud queda registrada.

**Acceptance Scenarios**:

1. **Given** que el usuario está autenticado y no ha solicitado esa oferta, **When** envía la solicitud, **Then** el sistema registra la solicitud con estado pendiente y confirma el envío.
2. **Given** que el usuario ya tiene una solicitud pendiente para una oferta, **When** intenta enviarla de nuevo, **Then** el sistema evita duplicados y muestra el estado de la solicitud existente.
3. **Given** que la oferta ya no admite solicitudes, **When** el usuario intenta solicitarla, **Then** el sistema informa de que la oportunidad no está disponible y no crea una solicitud.

---

### User Story 4 - Gestionar solicitudes recibidas (Priority: P2)

Como publicador, quiero consultar las solicitudes recibidas y aceptarlas o rechazarlas para gestionar la selección de participantes.

**Why this priority**: Permite al publicador avanzar desde la publicación hasta la selección de las personas participantes.

**Independent Test**: El publicador de una oferta puede consultar sus solicitudes y cambiar el estado de cada una a aceptada o rechazada.

**Acceptance Scenarios**:

1. **Given** que una oferta tiene solicitudes, **When** el publicador consulta las solicitudes recibidas, **Then** ve cada solicitud asociada a esa oferta y su estado actual.
2. **Given** que una solicitud está pendiente, **When** el publicador la acepta, **Then** la solicitud pasa a aceptada y el solicitante puede consultar ese resultado.
3. **Given** que una solicitud está pendiente, **When** el publicador la rechaza, **Then** la solicitud pasa a rechazada y el solicitante puede consultar ese resultado.
4. **Given** que un usuario no es el publicador de una oferta, **When** intenta gestionar sus solicitudes, **Then** no puede consultar ni modificar las solicitudes de esa oferta.

---

### User Story 5 - Consultar mis solicitudes (Priority: P2)

Como solicitante, quiero consultar el estado de mis solicitudes para saber si siguen pendientes, han sido aceptadas o han sido rechazadas.

**Why this priority**: Da visibilidad al resultado de la participación y evita que el usuario dependa de comunicaciones externas para conocer el estado.

**Independent Test**: Un usuario con solicitudes puede abrir su listado personal y comprobar el estado actualizado de cada solicitud.

**Acceptance Scenarios**:

1. **Given** que el usuario ha enviado solicitudes, **When** consulta sus solicitudes, **Then** ve cada oferta solicitada y el estado pendiente, aceptada o rechazada.
2. **Given** que un publicador cambia el estado de una solicitud, **When** el solicitante vuelve a consultar sus solicitudes, **Then** ve el nuevo estado.

### Edge Cases

- Una oferta debe indicar si es remunerada o no remunerada y, cuando corresponda, describir la compensación ofrecida.
- Un usuario puede volver a solicitar una oferta después de un rechazo mientras la oferta siga disponible; no puede mantener más de una solicitud activa para la misma oferta.

- El publicador debe definir un número máximo de participantes mayor que cero; al alcanzar ese límite de solicitudes aceptadas, las solicitudes restantes permanecen pendientes y no se pueden aceptar más participantes mientras el límite siga completo.
- La forma de registrar y gestionar el abandono de un candidato aceptado queda fuera de esta aclaración y debe definirse posteriormente.

- Una búsqueda sin coincidencias muestra un mensaje informativo y permite modificar los criterios.
- Los filtros se pueden combinar; si la combinación no devuelve resultados, se informa claramente sin mostrar ofertas incompatibles.
- Una oferta debe tener al menos un tipo de trabajo válido y no puede publicarse con información obligatoria vacía.
- El publicador no puede solicitar su propia oferta.
- Un usuario no autenticado puede consultar ofertas públicas, pero debe autenticarse antes de publicar o enviar una solicitud.
- La eliminación o cierre de una oferta impide nuevas solicitudes y conserva para las partes autorizadas el estado de las solicitudes ya registradas.
- Las acciones sobre ofertas y solicitudes deben rechazar accesos a datos que no pertenecen al usuario solicitante o publicador autorizado.
- La solicitud incluye el perfil del usuario y un mensaje breve opcional; no incluye un currículum adjunto.
- El perfil y el mensaje de una solicitud no son visibles para otros usuarios que solo consulten la oferta.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-004b**: El sistema MUST exigir que cada oferta indique si es remunerada o no remunerada y muestre los detalles de la compensación cuando exista.
- **FR-010a**: El sistema MUST permitir que un usuario vuelva a solicitar una oferta después de un rechazo mientras la oferta siga disponible, conservando el historial de solicitudes anteriores.

- **FR-004a**: El sistema MUST exigir que el publicador defina un número máximo de participantes mayor que cero antes de publicar una oferta.
- **FR-014a**: El sistema MUST impedir nuevas solicitudes cuando el número de solicitudes aceptadas alcance el máximo de participantes definido para la oferta.
- **FR-014b**: El sistema MUST mantener en estado pendiente las solicitudes restantes cuando el número de participantes aceptados alcance el máximo definido.
- **FR-014c**: El sistema MUST impedir que el publicador acepte más participantes mientras el número de participantes aceptados alcance el máximo definido.
- **FR-011a**: El sistema MUST permitir que una solicitud incluya el perfil del solicitante y un mensaje breve opcional.
- **FR-011b**: El sistema MUST conservar el contenido del mensaje enviado junto con la solicitud para que pueda ser consultado por el solicitante y el publicador autorizado.
- **FR-011c**: El sistema MUST restringir la consulta del perfil y del mensaje de una solicitud al solicitante y al publicador de la oferta, una vez enviada la solicitud.

- **FR-001**: El sistema MUST permitir que una misma cuenta autenticada actúe como solicitante y como publicador.
- **FR-002**: El sistema MUST permitir que empresas y particulares publiquen ofertas.
- **FR-003**: El sistema MUST permitir publicar ofertas de tiempo completo, tiempo parcial, temporales y proyectos colaborativos.
- **FR-004**: El sistema MUST exigir título, descripción, tipo de trabajo y datos suficientes de participación antes de publicar una oferta.
- **FR-005**: El sistema MUST mostrar las ofertas publicadas que estén disponibles para consulta.
- **FR-006**: El sistema MUST permitir buscar ofertas mediante palabras clave.
- **FR-007**: El sistema MUST permitir filtrar ofertas por, como mínimo, tipo de trabajo y modalidad o ubicación cuando esos datos estén definidos en la oferta.
- **FR-008**: El sistema MUST mostrar el detalle completo de una oferta disponible, incluido su publicador y los requisitos o condiciones indicados.
- **FR-009**: El sistema MUST permitir que un usuario autenticado envíe una solicitud a una oferta disponible.
- **FR-010**: El sistema MUST impedir más de una solicitud activa del mismo usuario para la misma oferta.
- **FR-011**: El sistema MUST registrar cada solicitud con una relación entre solicitante, oferta, fecha de envío y estado.
- **FR-012**: El sistema MUST iniciar cada solicitud nueva en estado pendiente.
- **FR-013**: El sistema MUST permitir al publicador consultar las solicitudes de sus propias ofertas.
- **FR-014**: El sistema MUST permitir al publicador aceptar o rechazar solicitudes pendientes de sus propias ofertas.
- **FR-015**: El sistema MUST permitir al solicitante consultar sus propias solicitudes y su estado actualizado.
- **FR-016**: El sistema MUST restringir la consulta y modificación de solicitudes a los usuarios autorizados: el solicitante y el publicador de la oferta, según corresponda.
- **FR-017**: El sistema MUST informar de forma comprensible cuando una acción no puede completarse por datos incompletos, falta de autenticación, falta de autorización o indisponibilidad de la oferta.
- **FR-018**: El sistema MUST mantener fuera de esta funcionalidad la mejora del currículum mediante IA y el sistema de niveles de experiencia.

### Key Entities *(include if feature involves data)*

- **Compensación**: Información que indica si una oferta es remunerada o no remunerada y describe el pago o beneficio ofrecido cuando proceda.

- **Límite de participantes**: Número máximo de personas que pueden ser aceptadas para una oferta, definido por el publicador al crearla.

- **Usuario**: Cuenta que puede buscar ofertas y, con autenticación, publicar ofertas o enviar solicitudes. Puede actuar en ambos roles.
- **Oferta**: Oportunidad laboral o proyecto publicado por una empresa o particular, con título, descripción, tipo de trabajo, requisitos, modalidad o ubicación, publicador y disponibilidad.
- **Solicitud**: Petición de un usuario para participar en una oferta, vinculada a un solicitante y una oferta, con fecha y estado pendiente, aceptada o rechazada.
- **Historial de solicitudes**: Conjunto de solicitudes anteriores y actuales de un usuario para una oferta, que permite conservar rechazos previos sin permitir más de una solicitud activa simultánea.
- **Contenido de solicitud**: Perfil del solicitante y mensaje breve opcional asociados a una solicitud; no incluye un currículum adjunto en esta versión.
- **Visibilidad de solicitud**: El perfil y el mensaje asociado solo son accesibles para el solicitante y el publicador autorizado de la oferta.
- **Estado de solicitud**: Situación actual de una solicitud; comienza como pendiente y puede cambiar a aceptada o rechazada por el publicador.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 90% de los usuarios de prueba puede encontrar y abrir una oferta relevante en menos de 2 minutos usando búsqueda o filtros.
- **SC-002**: Al menos el 95% de las ofertas válidas publicadas por usuarios de prueba aparece en los resultados de búsqueda en menos de 10 segundos.
- **SC-003**: Al menos el 90% de los usuarios de prueba puede enviar una solicitud válida en menos de 3 minutos desde la consulta del detalle de la oferta.
- **SC-004**: El 100% de las solicitudes de prueba muestra siempre uno de los estados permitidos: pendiente, aceptada o rechazada, y el estado es coherente para solicitante y publicador.
- **SC-005**: El 100% de las pruebas de autorización impide que un usuario consulte o modifique solicitudes ajenas a sus ofertas o a sus propias solicitudes.
- **SC-006**: Al menos el 90% de los usuarios de prueba identifica correctamente cómo publicar una oferta, solicitar una oportunidad y consultar el estado de una solicitud sin ayuda externa.

## Assumptions

- La autenticación y la gestión básica de cuentas existen o se proporcionarán como dependencia del producto; esta especificación define su uso, no su diseño detallado.
- Las ofertas y solicitudes pertenecen a usuarios identificables dentro de JobLink y se conservan mientras sean necesarias para consultar su historial y estado.
- Los estados permitidos de una solicitud son pendiente, aceptada y rechazada; no se incluye un flujo adicional de entrevistas, mensajería o contratación.
- No se define todavía cómo un candidato aceptado abandona una oferta ni cómo se libera formalmente una plaza; las solicitudes pendientes se conservan para una futura gestión de esa situación.
- La plataforma admite consulta desde dispositivos habituales con conexión a internet; no se define aquí una aplicación nativa independiente.
- Las empresas y particulares comparten el mismo flujo de publicación; la distinción de tipo de publicador se conserva como información de perfil u oferta cuando sea necesaria.
- La mejora del currículum mediante IA y el sistema de niveles de experiencia están explícitamente fuera del alcance de esta versión.
