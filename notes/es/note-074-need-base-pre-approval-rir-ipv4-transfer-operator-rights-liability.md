---
title: "Nota 74: Base de necesidad y preaprobación: el veto de los RIR a las transferencias de IPv4"
author: "Lu Heng (卢恒)"
note: 74
language: es
published: 2026-07-04
source: https://heng.lu/es/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/
license: CC BY 4.0
credit: "Lu Heng (卢恒), heng.lu"
---

# Nota 74: Base de necesidad y preaprobación: el veto de los RIR a las transferencias de IPv4

Lu Heng (卢恒) — heng.lu — 2026-07-04

Por qué los ISP y los operadores de telecomunicaciones no deberían necesitar el permiso de su registrador para invertir

Un proveedor de servicios de Internet (ISP) no recurre a un registro para convertirlo en su comité de inversiones.

Considérese un operador que amplía su red. Sus ingenieros han diseñado el despliegue. Su equipo financiero ha conseguido el dinero. Un vendedor está dispuesto a transferir los recursos IPv4. Las partes han identificado el bloque, se han verificado mutuamente y han acordado las condiciones comerciales.

Entonces el registro pide al operador que justifique su necesidad empresarial.

Este es el problema que se aborda aquí: «base de necesidad», o evaluación de transferencias de IPv4 basada en necesidades, y los procesos de preaprobación construidos a su alrededor. El asunto no es autenticar una transferencia. Es exigir que un comprador satisfaga la evaluación de un Registro Regional de Internet (RIR) sobre cuánto espacio de direcciones debe adquirir y cuándo debe utilizarlo.

Para el operador, la pregunta es anterior a la velocidad de tramitación o a la compensación: ¿de dónde obtuvo el encargado del registro el derecho a tomar esa decisión de inversión?

Mi respuesta, conforme a la Primacía del Código en Ejecución, es que la función registral no proporciona tal derecho. La verificación técnica y el permiso comercial son funciones distintas. La existencia de la primera no establece la legitimidad de la segunda. Ese es el límite desarrollado en las Notas 64 y 65 y formulado en el artículo VI de la Nota 72, La Carta de Derechos de la Coordinación de la Unicidad.[^doctrine]

La prueba de primeros principios: cambie la previsión, mantenga constante la red

Comience por el problema real de coordinación, no por la descripción que la institución prefiere hacer de sí misma.

Los registros de recursos numéricos deben distinguir los cambios autorizados de las instrucciones falsificadas y las reclamaciones incompatibles. Los participantes necesitan pruebas fiables de control, un historial auditable y datos de seguridad coherentes. Esas exigencias se refieren a si se puede confiar en un cambio.

Ahora compare dos transferencias propuestas. El prefijo es idéntico. Las partes y su autoridad son idénticas. El instrumento de transferencia es auténtico. No existe ninguna reclamación incompatible. El enrutamiento y la transición de seguridad propuestos son idénticos.

Solo cambia la previsión del comprador: despliegue en dieciocho meses en un caso, despliegue en treinta y seis meses en el otro.

¿Qué cambió en el problema de la unicidad?

Nada.

Una evaluación de necesidades puede producir un resultado distinto de elegibilidad comercial. Pero las pruebas que autentican el cambio de control no se han debilitado. No ha aparecido un segundo titular. Ninguna firma falsificada se ha vuelto auténtica. Ningún defecto de seguridad del enrutamiento se ha subsanado acortando una previsión empresarial.

Cuando una regla cambia la elegibilidad comercial sin cambiar las condiciones técnicas pertinentes, su justificación no puede ser simplemente «la unicidad».

Esto no borra la historia. La RFC 7020 describe la gestión de un fondo finito, la asignación jerárquica y el registro como funciones distintas del Sistema de Registro de Números de Internet. La necesidad operativa formaba parte de ese marco de asignación.[^rfc7020] La cuestión es si esa historia establece un derecho continuo a resolver las compras de recursos que ya pertenecen a otra persona. No establece ese derecho por mera repetición.

Una regla para distribuir un fondo no asignado decide cómo se emite ese fondo. Una transferencia en el mercado secundario es un acontecimiento distinto. El registro no proporciona la contraprestación del vendedor ni financia la inversión del comprador. Aplicarle una prueba propia de la asignación exige una justificación separada.

Mi principio es más estrecho que afirmar que toda transacción de mercado sea sensata: el juicio comercial no pertenece a la capa de coordinación obligatoria salvo que la elección amenace realmente un invariante técnico compartido.[^doctrine]

El fraude exige controles probatorios. Las reclamaciones incompatibles exigen resolución. Las restricciones jurídicas vinculantes exigen el cumplimiento de quienes están sujetos a ellas. Ninguna de estas circunstancias crea un mandato registral general para decidir si el plan de expansión de un ISP es suficientemente convincente.

Qué significa «base de necesidad» en las reglas publicadas

Las diferencias entre registros importan. «Base de necesidad» no es una regla idéntica aplicada en todas partes.

APNIC hace explícita la distinción en la sección 11.1.3 de sus Políticas de Recursos Numéricos de Internet, APNIC-127, versión 015, de 20 de febrero de 2025. Los receptores de transferencias deben demostrar un plan detallado para utilizar los recursos en un plazo de veinticuatro meses. Los titulares existentes también deben mostrar el uso anterior y el cumplimiento relativo a delegaciones previas. La sección 11.2.3 aplica esas condiciones a los receptores de transferencias inter-RIR.[^apnic-policy]

ARIN separa la transferencia inicial mínima de las adquisiciones mayores. Su Manual de Política de Recursos Numéricos, sección 8.5.5, ofrece una vía para obtener un bloque inicial mayor o adicional mediante documentación de al menos un 50 % de uso en veinticuatro meses. La sección 8.5.6 exige una utilización eficiente de al menos el 50 % de las tenencias acumuladas a las organizaciones con una asignación de ARIN que soliciten direcciones adicionales. Otras disposiciones ofrecen alternativas y excepciones específicas. No son simples comprobaciones de que el vendedor autorizó la transferencia.[^arin-policy]

Las Políticas de Transferencia de Recursos de RIPE NCC de octubre de 2023 no imponen una demostración general de necesidades futuras a las transferencias ordinarias dentro de la región. La sección 3.2 exige por separado un plan para utilizar al menos el 50 % en cinco años en las transferencias entrantes desde regiones que exijan a la región receptora mantener políticas basadas en necesidades. Persisten otras restricciones de transferencia; la ausencia de una prueba general de necesidades no equivale a ausencia de reglas.[^ripe-policy]

Esta variación no demuestra que toda restricción sea ilícita. Demuestra algo más fundamental para el argumento técnico: una evaluación general de necesidades no es inseparable del mantenimiento de un registro de transferencias funcional.

Una prueba de necesidades también puede llegar a través de condiciones de compatibilidad entre registros. Es una condición vinculada a la cooperación institucional, no una prueba de que la previsión del comprador forme parte de la identidad técnica de una dirección.

La distinción importa a los operadores porque nuestros planes de despliegue no se vuelven más o menos auténticos cuando cambia el registro de origen de un bloque.

El registro histórico ya contiene la objeción

Este argumento no comenzó con la presente nota.

En APNIC 31, en 2011, Geoff Huston, hablando explícitamente a título individual, advirtió que las barreras artificiales para entrar en el registro podían empujar las transacciones fuera del registro y perjudicar su exactitud. En la misma transcripción, Nigel Titley explicó que las condiciones basadas en necesidades se habían mantenido en la política de transferencias anterior de RIPE para asegurar su aprobación: «Fue una concesión».[^apnic31]

Eso es prueba de una elección institucional controvertida, no de una exigencia de ingeniería atemporal.

En septiembre de 2017, APNIC debatió la prop-118, que proponía eliminar la evaluación de necesidades para las transferencias, sujeta a una excepción inter-RIR. El resumen de la Secretaría registró argumentos sobre el mantenimiento de registros, la distinción respecto de la distribución del fondo libre y la divulgación de información empresarial sensible. También registró las preocupaciones opuestas: especulación, acaparamiento, abuso y fraude. La propuesta no alcanzó consenso en esa reunión y finalmente fue abandonada en febrero de 2019.[^prop118-history][^prop118-discussion]

El resumen también registró la defensa de que solo se había rechazado una transferencia por no demostrar la necesidad en los doce meses anteriores.[^prop118-discussion]

Un bajo número de rechazos no mide el coste del proceso. No revela el tiempo consumido por los solicitantes aprobados, los compromisos reordenados, las solicitudes reducidas ni las transacciones que nunca se intentaron.

Tampoco una preocupación por transferencias fraudulentas responde a la distinción entre autenticar la instrucción de un vendedor y evaluar la previsión de demanda de un comprador. Un control propuesto debe contrastarse con el fallo concreto que afirma prevenir.

La cuestión histórica, por tanto, no es si alguien advirtió el límite. El registro demuestra que lo hicieron. La cuestión no resuelta es por qué la revisión de la demanda comercial siguió siendo una condición para registrar transferencias.

Un operador compra preparación, no solo utilización actual

La ventana de previsión del registro y el horizonte de inversión de un operador no son lo mismo.

Considérese un ISP regional que se prepara para atender a un nuevo cliente empresarial. El cliente quiere pruebas de que habrá capacidad antes de comprometerse a migrar. El ISP quiere adquirir los recursos antes de prometer la entrega. Una evaluación de necesidades que insista en pruebas más sólidas de demanda comprometida puede situar el insumo detrás del compromiso que ese insumo resulta necesario para obtener.

Esto no demuestra que toda solicitud tropiece con ese problema. Identifica una vía de fallo: exigir que el negocio ya completado sirva de prueba para adquirir un insumo necesario para construirlo.

La misma lógica se aplica a la capacidad de reserva, la expansión escalonada de la red y las adquisiciones destinadas a evitar compras repetidas. La capacidad no utilizada hoy puede tener valor de opción mañana. Su coste de tenencia da al operador una razón para no adquirirla a la ligera. El umbral de utilización de un registro no puede determinar por sí solo si esa opción merece su precio.

La desventaja comercial sigue siendo del operador. Si la previsión es errónea, el operador conserva inventario excedente. Si es correcta pero la adquisición se retrasa, puede perder al cliente. El registro no asume ninguna de las dos posiciones de inversión.

Este es el sentido de la Decisión Futura Localizada: estas decisiones comerciales deben permanecer fuera de las reglas comunes de validación, no devolverse al operador solo después de una aprobación central.[^doctrine]

La disposición a pagar no es una prueba completa del beneficio social. Es evidencia de que una parte identificada está dispuesta a comprometer capital. Afirmar que existe acaparamiento tampoco es una prueba completa del daño. Cuando hay fraude real, manipulación del mercado o conducta anticompetitiva, deben examinarse los hechos y las normas jurídicas pertinentes. Comprar antes del despliegue no demuestra por sí solo ninguna de esas conductas.

También existe el lado del vendedor. Un operador que vende direcciones excedentes puede convertir capacidad ociosa en financiación para fibra, tránsito o equipos. Bloquear al comprador puede retrasar simultáneamente las decisiones de capital de dos empresas.

El vendedor también puede ser miembro del registro. La institución no puede afirmar que protege a los miembros simplemente restringiendo lo que un miembro puede comprar a otro.

La preaprobación no responde a la cuestión de la autoridad

La preaprobación adelanta una evaluación. No establece por qué la evaluación corresponde a ese lugar.

APNIC ofrece a los receptores la opción de evaluar sus necesidades antes de localizar un vendedor. Su guía indica que la aprobación dura veinticuatro meses y que una transferencia dentro del tamaño aprobado no exige volver a justificarla.[^apnic-preapproval]

ARIN también ofrece preaprobación basada en la necesidad proyectada a veinticuatro meses y afirma que las solicitudes de transferencia que cumplan los requisitos y se presenten dentro de ese periodo no estarán sujetas a una nueva verificación de la evaluación de necesidades.[^arin-preapproval]

Son compromisos útiles dentro del proceso existente. Un operador debería preservarlos al hacer acuerdos comerciales. Una disputa posterior sobre reabrir una cuestión ya resuelta es distinta de la objeción más amplia a la revisión obligatoria de necesidades.

Pero incluso una preaprobación perfectamente respetada deja intacta la pregunta de fondo: ¿por qué el plan de adquisición del operador necesita el asentimiento comercial del encargado del registro?

También hay una distinción entre un plazo de respuesta y un plazo de finalización. La página de preaprobación de ARIN promete respuestas en dos días laborables, incluidos ciclos posteriores de preguntas y respuestas; no promete completar toda la evaluación en dos días.[^arin-preapproval]

Un proceso puede cumplir todos los objetivos de respuesta y tardar mucho más en resolver. Que una duración concreta esté justificada depende de las solicitudes y las pruebas reales. Un operador no puede evaluar el riesgo de ejecución solo a partir de la rapidez de respuesta.

Un permiso más rápido no es el mismo producto que la libertad de un requisito de permiso innecesario.

La membresía no convierte al registro en principal del miembro

Un miembro de un RIR mantiene varias relaciones separadas: con sus clientes, proveedores, inversores y el registro. Colapsarlas en «comunidad» oscurece quién asumió cada compromiso y quién soporta cada pérdida.

Un empleado técnico puede estar autorizado a mantener los registros del registro sin estar autorizado a delegar la estrategia de compras de la empresa. El alcance de cualquier autoridad debe establecerse a partir del nombramiento o acuerdo real. Participar en un debate no sustituye esa averiguación.

Del mismo modo, ser miembro no significa que todos los demás miembros tengan derecho a aprobar la inversión de un operador. Competidores comerciales pueden compartir un sistema de referencia técnica sin compartir un comité de inversiones.

La fuente práctica de la palanca registral es la sustitución. ¿Puede el operador obtener de otro proveedor la misma actualización reconocida conservando el recurso y su continuidad? ¿O debe abandonar la transacción, sustituir los recursos o aceptar una posición operativa diferente?

Comprar un activo distinto no equivale a sustituir al administrador del activo ya contratado.

Esa distinción es central en el argumento de portabilidad de la Nota 67: la portabilidad a nivel de recurso se refiere al registro y a la prueba de control, no simplemente a trasladar la membresía o el domicilio jurídico de una empresa.[^portability]

Una institución pequeña puede controlar una dependencia importante. El poder de mercado se evalúa mediante las restricciones competitivas y las alternativas, no por el número de empleados. La Comisión Australiana de Competencia y Consumo identifica expresamente las barreras de entrada y la libertad frente a las restricciones de clientes o competidores como consideraciones relevantes.[^accc-market]

La capacidad de retener una actualización establece una palanca práctica. No establece por sí sola un derecho jurídico a cada condición impuesta mediante esa palanca.

Exposición jurídica: impugnar tanto la conducta como la regla

El principio de responsabilidad es sencillo: una institución que obstruye ilícitamente el comercio debe responder por la pérdida económica recuperable que cause su conducta. La legislación australiana de competencia prevé expresamente una vía de indemnización por las pérdidas causadas por infracciones de sus disposiciones de competencia.[^cca-remedies]

Una demanda aún necesita causa de acción, jurisdicción, causalidad y pruebas. El argumento arquitectónico contra la aprobación basada en necesidades no sustituye esos elementos. Identifica qué debería impugnarse; el derecho determina el remedio disponible.

Hay dos disputas distintas. Una se refiere a una conducta que se aparta de un contrato o compromiso aplicable. La otra se refiere a una restricción que puede ser ilícita por sí misma incluso cuando el personal la aplica exactamente tal como está escrita.

Obligaciones contractuales y confianza

El acuerdo de membresía de APNIC le exige proporcionar derechos y servicios de conformidad con el anexo de membresía y otros documentos de APNIC. El acuerdo también elige el derecho y los tribunales de Queensland, sujeto a su documento de resolución de disputas.[^apnic-agreement]

Por tanto, el expediente jurídico del miembro debe identificar el acuerdo efectivamente firmado, los documentos incorporados y la aprobación específica. ¿Exigió el registro algo no requerido por esos instrumentos? ¿Reabrió una evaluación que el compromiso aplicable había cerrado? ¿Incumplió una obligación que ya era exigible?

Estas son cuestiones de interpretación y cumplimiento contractual, no simplemente de si un solicitante mantuvo la cortesía en un ticket de soporte.

La indemnización contractual suele comparar la posición real del reclamante con la posición que habría producido el cumplimiento correcto, con sujeción a los límites aplicables, incluidos los límites aplicables, como la previsibilidad del daño y la mitigación. No se limita automáticamente al precio del servicio administrativo.[^contract-damages]

Invocar un compromiso existente para mitigar la exposición no implica admitir que la aprobación basada en necesidades esté justificada como arquitectura permanente. Los operadores pueden hacer valer las obligaciones actuales mientras impugnan el diseño que las hizo necesarias.

Poder de mercado y perjuicio a la competencia

La sección 46 de la Ley australiana de Competencia y Consumo de 2010 prohíbe la conducta de una sociedad con un poder de mercado sustancial cuando tenga por objeto, efecto o probable efecto reducir sustancialmente la competencia en un mercado comprendido por la sección.[^cca46]

La investigación debe identificar el mercado pertinente y su relación con los servicios del registro. Debe examinar los sustitutos, las barreras de entrada y las consecuencias competitivas de la restricción. La sola incomodidad de un operador no demuestra una infracción del derecho de competencia. La ACCC deja clara la distinción: tener poder de mercado no es ilícito por sí mismo, y negarse a contratar no está automáticamente prohibido.[^accc-market]

Una demanda seria preguntaría si las condiciones impugnadas impiden a operadores capaces entrar o expandirse, excluyen un modelo de suministro competidor o restringen la movilidad de recursos de formas que perjudiquen materialmente la competencia. Son hipótesis que deben probarse mediante transacciones, pruebas de clientes y análisis de mercado, no conclusiones establecidas por este ensayo.

La comparación pertinente no es «ninguna coordinación». Es coordinación con control autenticado y registros exactos, pero sin la restricción comercial de necesidades que se impugna. Esa comparación prueba si la restricción adicional aporta algo necesario o simplemente limita la participación.

Cuando se establecen la infracción legal y la pérdida, la sección 82 permite reclamar daños. La sección 80 ofrece un mecanismo de medidas cautelares para las infracciones pertinentes.[^cca-remedies] Un miembro no tiene que tratar el debate interno sobre políticas como el único lugar concebible para impugnar una restricción comercial.

La cláusula de exclusión es otra cuestión, no la respuesta

El acuerdo de APNIC procura una amplia exclusión de responsabilidad, en la medida permitida por la ley y sujeta a excepciones especificadas. Al mismo tiempo obliga a los miembros a indemnizarla por las pérdidas derivadas de sus incumplimientos.[^apnic-agreement]

La redacción establece la asignación de riesgos que pretende la institución. Su exigibilidad y aplicación a una demanda concreta aún deben probarse.

Para los contratos australianos de formato estándar para pequeñas empresas elegibles, el régimen de cláusulas abusivas es especialmente pertinente. El marco posterior a noviembre de 2023 incluye empresas con menos de 100 empleados **o** una facturación anual inferior a 10 millones de dólares australianos, sujeto a los requisitos del contrato y de entrada en vigor. Examina el desequilibrio significativo, la necesidad para proteger intereses legítimos y el perjuicio. El tribunal considera el contrato en su conjunto; una cláusula desfavorable no es automáticamente inválida.[^accc-contracts]

Un operador debería examinar un supuesto veto comercial junto con la facultad alegada de modificar sus condiciones, la salida disponible y la limitación del remedio. Importa más su efecto combinado que cualquier cláusula leída aisladamente.

La defensa no puede terminar en «usted firmó». Del mismo modo, la demanda no puede terminar en «no teníamos alternativa». Ambas afirmaciones deben contrastarse con el acuerdo real y el derecho aplicable.

Las instituciones técnicas privadas ya han afrontado responsabilidad

La proposición más amplia de que la experiencia técnica o la condición sin ánimo de lucro excluyen la conducta comercial del escrutinio jurídico ya se ha puesto a prueba en otros lugares.

En American Society of Mechanical Engineers v. Hydrolevel Corp., 456 U.S. 556 (1982), el Tribunal Supremo de Estados Unidos consideró civilmente responsable conforme al derecho antimonopolio a la organización normativa sin ánimo de lucro por las infracciones antimonopolio de sus agentes cometidas con autoridad aparente. Se había utilizado una interpretación técnica contra un producto competidor.[^hydrolevel]

En Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492 (1988), el Tribunal rechazó la inmunidad antimonopolio de Noerr para la manipulación por un fabricante de un proceso privado de normalización. La influencia de la asociación y la adopción de su código por autoridades públicas no transformaron la conducta privada impugnada en una actuación gubernamental protegida.[^allied-tube]

Ninguna de esas sentencias determina la validez de una prueba de necesidades de un RIR. Establecen que la maquinaria privada de normalización no es un refugio jurídico general. El caso de un operador debe probar la conducta pertinente, no importar el resultado de una disputa distinta.

La ausencia de una impugnación exitosa de una práctica registral concreta no puede tratarse como una sentencia que la confirme. La falta de ejecución es una circunstancia, no una inmunidad.

La pérdida debe figurar en un expediente probatorio

Una demora del registro debe analizarse a través de la ruta crítica del operador.

Supóngase que un operador ha comprometido 2 millones de dólares estadounidenses de fondos prestados que no pueden devolverse ni desplegarse durante una retención adicional de sesenta días. A una tasa anual de financiación supuesta del 10 %, el interés simple durante ese periodo es aproximadamente de 32.877 dólares estadounidenses. Es una ilustración, no una pérdida observada de una transferencia ni una cotización financiera actual.

Una demanda real tendría que establecer si el dinero estuvo efectivamente inmovilizado, qué intereses se devengaron y si la conducta impugnada causó el periodo adicional. El capital que siguió estando libremente disponible no puede tratarse como atrapado solo para ampliar la demanda.

La misma disciplina se aplica a los costes de direcciones sustitutivas, la reprogramación de la implementación y la pérdida de negocio con clientes. Los ingresos perdidos no son automáticamente beneficios perdidos. El precio de compra no es automáticamente una pérdida si el comprador conserva su dinero. Deben contabilizarse los costes evitados y la mitigación exitosa.[^contract-damages]

El registro decisivo conecta cuatro elementos: los requisitos y las pruebas; la actuación del registro y su razón declarada; la transacción que de otro modo habría avanzado; y las consecuencias financieras incrementales.

Conserve las versiones de las reglas y de la aprobación en las que se basó. Separe el tiempo dedicado a obtener pruebas de autenticación faltantes del tiempo dedicado a responder preguntas sobre necesidades comerciales. Establezca cuándo estuvieron listos el vendedor, la financiación y el despliegue posterior. Registre con el mismo cuidado los obstáculos independientes y los creados por el registro.

Para una demanda de competencia, añada pruebas de efectos que vayan más allá de un balance: si se perjudicaron la elección de los clientes, la entrada o la expansión. Para una demanda contractual, identifique la obligación concreta incumplida. Las demandas pueden solaparse en los hechos sin volverse jurídicamente intercambiables.

Sobre todo, no confunda una aprobación final con la ausencia de pérdida. Un cargo financiero ya pagado o una oportunidad comercial realmente perdida no desaparece cuando se cierra un ticket.

El importe debe probarse. No debe presumirse que la institución está exenta de responder por él.

La responsabilidad no compra un derecho a gobernar

Hay una trampa en detenerse en la compensación.

Un registro podría aceptar más responsabilidad y conservar el mismo veto comercial innecesario. Eso pondría precio a algunas consecuencias. No corregiría el problema de autoridad.

Mi posición no es que los RIR puedan aprobar nuestros planes empresariales una vez que contraten suficiente seguro. Es que la aprobación de planes empresariales no pertenece a la función común de coordinación. La responsabilidad se refiere al daño ya causado; la arquitectura consiste en eliminar el mecanismo que puede causarlo de nuevo.

Los tres principios siguen siendo las restricciones de diseño. La Especificación inicial mínima limita las reglas comunes a los requisitos verificables de unicidad, control, seguridad e interoperabilidad. La Decisión futura localizada deja la inversión, el calendario de despliegue y los acuerdos comerciales fuera de esas reglas comunes. La Adopción voluntaria impide que preferencias institucionales posteriores se vuelvan obligatorias simplemente mediante su publicación.[^doctrine]

El objetivo a largo plazo es un estado portable y verificable de forma independiente, no un comité sustituto que administre la misma prueba de necesidades. La validez ordinaria no debería requerir la opinión de una institución establecida sobre el plan comercial de un operador.

Ese objetivo implica obligaciones de ingeniería. Hay que resolver la autenticación, los historiales incompatibles, las claves comprometidas, los ataques de repetición, la sucesión segura y los límites de compatibilidad. La Nota 64 reconoce expresamente los riesgos de seguridad y fragmentación; no promete que la descentralización elimine todos los modos de fallo.[^doctrine]

Durante la transición, los registros existentes pueden seguir manteniendo datos útiles y servicios de publicación. Esas funciones deben permanecer separadas de la adjudicación comercial. Replicar una base de datos por sí solo no basta para la sucesión del RPKI: la continuidad de la firma, los certificados y las entidades confiantes también requiere una transición operativa. Esa distinción se desarrolla en la Nota 70.[^continuity]

El objetivo no es eliminar las pruebas. Es eliminar la discreción innecesaria del encargado del registro sobre lo que las pruebas pueden describir.

Conclusión del operador

Para un ISP, un operador de telecomunicaciones u otro operador de red, la cuestión no es si un departamento de aprobaciones basadas en necesidades puede volverse más amable. Es si un proveedor de coordinación debe ocupar en absoluto ese punto de decisión.

Nosotros soportamos el coste de adquisición, la capacidad no utilizada, el despliegue y la entrega al cliente. El trabajo del registro no es sustituir nuestra previsión. Su función útil es hacer legible el control y fiables las transferencias sin convertirse en el principal comercial.

La base de necesidad no es prueba de control. La preaprobación no es la fuente del derecho de un operador a invertir. La membresía no es una delegación de la actividad empresarial del miembro a su registrador.

Cuando una obstrucción accionable causa una pérdida económica, la institución responsable debe afrontar la demanda conforme al derecho ordinario. Eso no legitima la obstrucción una vez que se le pone precio.

Conserve las pruebas. Preserve la unicidad y la continuidad. Elimine el veto comercial.

Nuestras redes necesitan registros fiables. No necesitan el permiso de un registro para tener futuro.

Fuentes y registro histórico

Las fuentes de políticas que siguen establecen requisitos publicados y debates registrados, no conclusiones judiciales de que un registro concreto haya actuado ilícitamente. Las autoridades jurídicas identifican pruebas y remedios aplicables; el análisis no informa de ninguna sentencia que haya invalidado la evaluación de transferencias basada en necesidades de un RIR. Los documentos se revisaron el 18 de septiembre de 2026. Las fechas identifican el documento o el acontecimiento, sin suponer que una página web actual describa cada transacción anterior.

[^doctrine]: Lu Heng, [Nota 64: Especificación inicial mínima, decisión futura localizada y adopción voluntaria]

[Nota 65: Primacía del Código en Ejecución]

[Nota 72: La Carta de Derechos de la Coordinación de la Unicidad] 1 de julio de 2026, especialmente el artículo VI. Los principios del autor se tomaron del *Heng.lu Notes Full Export* suministrado, exportado el 3 de julio de 2026; son el marco analítico, no decisiones judiciales.

[^rfc7020]: R. Housley, J. Curran, G. Huston y D. Conrad, [RFC 7020: El Sistema de Registro de Números de Internet], agosto de 2013, especialmente la sección 2. Describe la gestión de recursos finitos, la asignación jerárquica y el registro; es una descripción técnica histórica, no una sentencia sobre responsabilidad privada en transferencias.

[^apnic-policy]: APNIC, [Políticas de recursos numéricos de Internet de APNIC], APNIC-127, versión 015, 20 de febrero de 2025, secciones 11.1.3 y 11.2.3. La página figuraba como activa al revisarse.

[^arin-policy]: ARIN, [Manual de Política de Recursos Numéricos], secciones 8.5.2–8.5.7. La página recuperada mostraba «Versión 2025.1 – 3 de marzo de 2026»; ambos elementos del encabezado se conservan aquí sin reconciliarlos silenciosamente. La elegibilidad mínima inicial, las transferencias mayores o adicionales y los criterios alternativos son disposiciones separadas.

[^ripe-policy]: RIPE, [Políticas de transferencia de recursos de RIPE](https://www.ripe.net/media/documents/ripe-807.pdf), octubre de 2023, secciones 2 y 3.2. Nota del identificador de archivo: la URL recuperada termina en `ripe-807.pdf`, mientras que la portada del PDF imprime «Document ID: ripe-806». Por ello, la política se identifica aquí por su título, fecha, secciones y URL de recuperación. Esta fuente se comprobó visualmente en sus tres páginas.

[^apnic31]: APNIC 31, Hong Kong, [transcripción de las sesiones 1 y 2 del Policy SIG](https://conference.apnic.net/31/31/policy/transcript.html), 2011, debate sobre los requisitos de necesidad en las transferencias. Geoff Huston identificó expresamente su intervención como aportación individual. Las palabras citadas de Nigel Titley se refieren al compromiso de la política anterior de RIPE, no a una resolución jurídica ni a una declaración sobre toda la política posterior de RIPE.

[^prop118-history]: APNIC, [prop-118: Política de no necesidad en la región APNIC](https://www.apnic.net/community/policy/proposals/prop-118/), historial de la propuesta: debate de APNIC 44 el 14 de septiembre de 2017; abandono el 28 de febrero de 2019.

[^prop118-discussion]: Secretaría de APNIC, [Debate comunitario de la prop-118](https://www.apnic.net/community/policy/proposals/prop-118/discussion-118/), resumen del debate de APNIC 44 y de las aportaciones en listas, septiembre de 2017. Los puntos favorables y contrarios enumerados son argumentos registrados. La afirmación sobre un rechazo se refiere a los doce meses anteriores en ese debate histórico; no es una estadística actual ni una medida del daño comercial total.

[^apnic-preapproval]: APNIC, [Guía de transferencias de IPv4](https://www.apnic.net/manage-ip/manage-resources/transfer-resources/transfer-of-unused-ip-and-as-numbers/transfer-guide/), disposiciones sobre «preaprobación de transferencias» y vencimiento, revisada el 18 de septiembre de 2026.

[^arin-preapproval]: ARIN, [Presentación de una solicitud de preaprobación de transferencia](https://www.arin.net/resources/registry/transfers/preapproval/), evaluación de la necesidad proyectada, reverificación, tiempos de respuesta y duración de la aprobación, revisada el 18 de septiembre de 2026.

[^portability]: Lu Heng, [Nota 67: Cuando la compañía de agua dice que su casa le pertenece](https://heng.lu/when-the-water-company-says-your-house-belongs-to-it/), 4 de junio de 2026. La portabilidad a nivel de recurso se distingue de la migración de membresía en la exportación de notas suministrada.

[^accc-market]: Comisión Australiana de Competencia y Consumo, [Abuso de poder de mercado](https://www.accc.gov.au/business/competition-and-exemptions/misuse-of-market-power), revisado el 18 de septiembre de 2026. Poder de mercado, restricciones competitivas, negativa a contratar y restricciones sobre insumos esenciales.

[^cca46]: Australia, [Ley de Competencia y Consumo de 2010, sección 46](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_1/document_1.html), compilación de 27 de agosto de 2026. Los requisitos de conexión con el mercado y de reducción sustancial de la competencia deben establecerse para cada demanda.

[^cca-remedies]: Australia, [Ley de Competencia y Consumo de 2010, secciones 80 y 82](https://www.legislation.gov.au/C2004A00109/2026-08-27/2026-08-27/text/original/epub/OEBPS/document_2/document_2.html), compilación de 27 de agosto de 2026. Medidas cautelares pertinentes y acciones privadas de indemnización; el resarcimiento depende de las condiciones legales y de los hechos.

[^apnic-agreement]: APNIC, [Acuerdo de membresía](https://www.apnic.net/about-apnic/corporate-documents/documents/membership/membership-agreement/), cláusulas 3.1, 3.3, 5.2 y 5.3, revisado el 18 de septiembre de 2026. Es la plantilla publicada; el reclamante debe establecer qué acuerdo ejecutado y qué documentos incorporados rigen su relación.

[^accc-contracts]: Comisión Australiana de Competencia y Consumo, [Contratos](https://www.accc.gov.au/business/selling-products-and-services/contracts), cláusulas contractuales abusivas, cobertura de pequeñas empresas y cambios iniciados el 9 de noviembre de 2023. Las reglas de entrada en vigor, el requisito de contrato de adhesión, las exclusiones legales, la aplicación territorial y las circunstancias de cada contrato requieren un examen separado.

[^contract-damages]: Tribunal Supremo de Nueva Gales del Sur, [documento sobre la medida de los daños por incumplimiento contractual](https://supremecourt.nsw.gov.au/documents/Publications/Speeches/2025-speeches/20254CLQ3-5.pdf), Commercial Law Quarterly, marzo–mayo de 2025, especialmente el debate sobre el principio indemnizatorio, el contrafactual de cumplimiento, la lejanía del daño, la mitigación y la prueba de la pérdida. Es material explicativo alojado judicialmente, no un caso sobre un RIR.

[^hydrolevel]: Tribunal Supremo de Estados Unidos, [American Society of Mechanical Engineers, Inc. v. Hydrolevel Corp., 456 U.S. 556](https://supreme.justia.com/cases/federal/us/456/556/), 1982, especialmente pp. 565–576. Sentencia principal reproducida por Justia. Aborda la responsabilidad antimonopolio por agentes que actuaron con autoridad aparente; no es una decisión sobre un RIR.

[^allied-tube]: Tribunal Supremo de Estados Unidos, [Allied Tube & Conduit Corp. v. Indian Head, Inc., 486 U.S. 492](https://supreme.justia.com/cases/federal/us/486/492/), 1988, especialmente pp. 499–511. Sentencia principal reproducida por Justia. Se refiere a los límites de la inmunidad Noerr respecto de la conducta privada de normalización impugnada, no a una regla general que invalide las normas técnicas.

[^continuity]: Lu Heng, [Nota 70: La falacia de la continuidad registral: proteja el registro, no al guardián](https://heng.lu/the-registry-continuity-fallacy-protect-the-ledger-not-the-gatekeeper/), 24 de junio de 2026. Continuidad de la función registral, aislamiento de disputas y sucesión del RPKI, a partir de la exportación de notas suministrada.

---

Lu Heng (卢恒) · Note 74 · https://heng.lu/es/need-base-pre-approval-rir-ipv4-transfer-operator-rights-liability/ · CC BY 4.0

Lu Heng (卢恒) propuso la teoría de la Internet descentralizada, un punto de inflexión en la historia de Internet.
