# Clarify log · 001-ofertas-solicitudes

## 1. Ambigüedades detectadas antes de clarify

1. ¿Las ofertas y proyectos deben ser remunerados obligatoriamente o pueden existir proyectos sin remuneración?
2. ¿Puede un usuario volver a solicitar una oferta después de que su solicitud haya sido rechazada?
3. ¿Cuántas personas puede aceptar un publicador en una misma oferta y cuándo debe cerrarse?

## 2. Preguntas de /speckit-clarify y respuestas razonadas

**Pregunta 1:** ¿Puede el publicador aceptar varias solicitudes para una misma oferta?

**Respuesta:** Opción C. El publicador define un número máximo de participantes al publicar la oferta.

**Justificación:** JobLink incluye tanto ofertas laborales individuales como proyectos colaborativos y trabajos que requieren varias personas. Por ello, cada publicador debe poder establecer el número de participantes que necesita.


**Pregunta 2:** ¿Qué información debe enviar un usuario cuando solicita participar en una oferta?

**Respuesta:** Opción B. Se envía el perfil del usuario y un mensaje breve opcional.

**Justificación:** JobLink está orientado a jóvenes sin experiencia laboral, por lo que exigir un currículum podría limitar su participación. El mensaje opcional permite al candidato expresar su interés sin complicar el proceso de solicitud.


**Pregunta 3:** ¿Quién puede consultar el perfil del solicitante y su mensaje breve asociado a una solicitud?

**Respuesta:** Opción B. Solo el solicitante y el publicador pueden verlo tras enviar la solicitud.

**Justificación:** Se protege la privacidad de los usuarios, evitando que terceros accedan a información personal y permitiendo al publicador valorar las candidaturas recibidas.



**Pregunta 4:** ¿Las ofertas de JobLink deben ser siempre remuneradas o pueden publicarse también oportunidades sin remuneración?

**Respuesta:** Opción B. Pueden ser remuneradas o no remuneradas, pero la compensación debe indicarse claramente.

**Justificación:** JobLink busca facilitar tanto la obtención de ingresos como la adquisición de experiencia profesional mediante proyectos colaborativos. Indicar la remuneración permite al usuario decidir qué oportunidades le interesan.


**Pregunta 5:** ¿Puede un usuario volver a solicitar una oferta después de que su solicitud anterior haya sido rechazada?

**Respuesta:** Opción C. Se puede volver a solicitar mientras la oferta esté disponible, manteniendo como máximo una solicitud activa por usuario y oferta.

**Justificación:** Permite dar una segunda oportunidad a los candidatos que hayan mejorado su perfil, adquirido nuevas habilidades o cambiado su disponibilidad.

## 3. Comparación

### Ambigüedades detectadas por el equipo

- Remuneración de las ofertas y proyectos: corresponde a la pregunta 4 de `/speckit-clarify`, resuelta con la opción B. La herramienta confirmó esta ambigüedad y concretó que pueden existir ofertas remuneradas y no remuneradas, siempre que la compensación se indique claramente.
- Reintento de solicitud tras un rechazo: corresponde a la pregunta 5 de `/speckit-clarify`, resuelta con la opción C. La herramienta confirmó que se puede volver a solicitar mientras la oferta esté disponible, manteniendo como máximo una solicitud activa por usuario y oferta.
- Número de participantes y cierre de la oferta: corresponde a la pregunta 1 de `/speckit-clarify`, resuelta con la opción C. La herramienta concretó que el publicador define el número máximo de participantes al publicar la oferta.

### Ambigüedades detectadas por la herramienta

- Las tres ambigüedades iniciales del equipo fueron detectadas y resueltas por la herramienta: remuneración (pregunta 4, B), reintento tras rechazo (pregunta 5, C) y número máximo de participantes (pregunta 1, C).
- La herramienta detectó además dos ambigüedades no incluidas en la lista inicial del equipo: la información que acompaña a una solicitud (pregunta 2, B: perfil del usuario y mensaje breve opcional) y quién puede consultar esa información (pregunta 3, B: solo el solicitante y el publicador tras enviar la solicitud).

### Ambigüedades no detectadas por ninguno

- No se registraron otras ambigüedades en la revisión inicial aparte de las cinco preguntas formuladas y respondidas durante `/speckit-clarify`. Posteriormente se detectó la gestión de solicitudes pendientes cuando una oferta alcanza su límite.

## 4. Aclaración detectada después de clarify

**Ambigüedad:** Cuando una oferta alcanza el número máximo de participantes, no estaba definido qué ocurre con las solicitudes restantes.

**Decisión:** Las solicitudes restantes se mantienen pendientes por si algún candidato aceptado abandona. No se pueden aceptar más participantes mientras el número de aceptados alcance el máximo establecido.

**Justificación:** Mantener las solicitudes pendientes permite conservar candidaturas disponibles para cubrir una plaza si queda libre, sin superar el máximo de participantes definido por el publicador.

**Pendiente de definir:** Cómo abandona un candidato aceptado, cómo se registra ese abandono y cuándo se considera liberada una plaza.
