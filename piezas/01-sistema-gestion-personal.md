# Sistema de gestión de personal en producción

**React · TypeScript · Node.js / Express · PostgreSQL · Railway · GitHub Actions**

> **[Entrar a la demo en vivo](https://demo-reclutadores-hgz194-production.up.railway.app/)**, con datos ficticios. Las credenciales van junto con mi CV.
> El código no se publica: si quieres revisarlo, solicítame acceso privado.

## De dónde nació

Este sistema nació de un problema muy concreto: la gestión de personal estaba repartida en hojas de cálculo y procesos manuales, y así las incidencias se perdían, las vacaciones se cruzaban y nadie tenía la foto completa de nada. Cada área llevaba sus reglas en la memoria de quien la operaba, y cuando esa persona no estaba, la regla tampoco.

Lo que hice fue diseñar y dirigir la construcción de una aplicación web donde todo eso vive en un solo lugar, con su autenticación, sus roles y permisos por persona, sus flujos de aprobación y sus reportes. No es una pantalla bonita sobre datos sueltos: cada apartado aplica las reglas reales del instituto y deja asentado quién capturó y quién autorizó cada movimiento.

## Qué hace, apartado por apartado

**Personal y plantilla.** La plantilla del hospital y la delegacional viven en el sistema: plazas, categorías, turnos y adscripciones. Los permisos se otorgan por persona, no por categoría, y cada quien ve únicamente los apartados que su rol le permite.

**Incidencias.** Registro y control de las incidencias del personal, con sus tipos, sus flujos de autorización y su historial completo por trabajador.

**Vacaciones.** La programación anual entera se trabaja dentro del sistema. La de 2027 se cargó con 2,413 personas, y los días de cada quien se calculan con la regla real — antigüedad y marca de inclusión, con conteo en días hábiles según el turno de cada persona —, no con un tope genérico. Incluye los roles vacacionales por categoría en el formato que usan las jefaturas, la revisión de vacaciones por rol, los cambios de fechas y los días a cuenta, todo con trazabilidad.

**Tiempo por tiempo y Personal 08.** Las compensaciones y sustituciones se controlan con los factores de cada turno — matutino, vespertino, nocturno, jornada acumulada — y el sistema lleva la cuenta de horas y montos por persona y por periodo.

**Presupuesto.** El gasto de personal se controla por concepto, con las categorías permitidas definidas para cada concepto y validación en el servidor. El saldo avisa cuando se rebasa, sin bloquear el trabajo. De aquí salen los reportes oficiales en Excel — los formatos 08, 10, 35 y 37 — generados desde los datos del sistema, no capturados a mano.

**Comedor.** El personal registra su comida con su matrícula en un quiosco táctil, sin biométricos. El quiosco consulta la plantilla delegacional completa — 13,040 plazas —, controla las autorizaciones para personal de otros centros y produce los conteos y reportes del servicio.

**Ausentismo.** El reporte de ausentismo no programado se genera desde los registros del sistema y se coteja periodo a periodo hasta que las cifras cuadran al renglón: en la migración reciente, noviembre cerró 825 de 825 y diciembre 907 de 907.

**Indicadores y estadística.** Las cédulas e indicadores del área de estadística — hospitalización, urgencias, consultas — se arman con los datos del sistema y salen en sus formatos oficiales.

**Reportes para jefes.** Cada jefe recibe el reporte de su gente en PDF, separado por jefe y por turno, y consulta las vacaciones de su propio equipo. Nadie ve el personal de otra jefatura.

**Supervisión de presencias.** El pase de lista de enfermería se captura en el sistema, en el formato que las jefaturas ya conocen, con su simbología completa, y se imprime o se exporta a Excel con una hoja por trabajador.

**Señalización digital.** Un panel programa los contenidos que se ven en las pantallas del hospital — avisos, horarios, campañas — con vigencias y prioridades, y cada pantalla corre la aplicación del sistema que los reproduce.

**Asistente de IA.** Dentro de la misma aplicación vive un asistente que responde preguntas consultando los datos y los documentos del propio sistema, con la fuente citada. No es un chat suelto: trabaja sobre la información que el sistema ya tiene.

## El fundamento: 58 documentos normativos

Nada de esto se inventó. Las reglas que el sistema aplica — cómo se cuentan las vacaciones, qué factor lleva cada turno, qué formato oficial usa cada reporte — salen de cotejar el programa contra 58 documentos normativos del instituto: procedimientos, manuales y el contrato colectivo de trabajo. Cuando una regla no tiene fundamento en esos documentos, el sistema no la aplica por ocurrencia: el caso se escala y se decide con el documento en la mano. Los reportes salen en los documentos normados que el instituto pide y en Excel, nunca en formatos improvisados.

## La migración en curso

El sistema está en migración hacia la arquitectura que pidió la dirección de tecnología: Java 21 con Angular al frente, Oracle como base de datos y OpenShift como plataforma. Cada apartado se construye completo — su parte de datos y su pantalla juntas — y delimitado, con dueño de sus propias tablas y contratos estables entre apartados, de modo que el conjunto pueda operar como microservicios sin reescribirse. La migración de datos se hizo por mapeo campo por campo, con cotejo de contenido entre el sistema actual y el nuevo: cada diferencia encontrada tiene explicación o queda registrada como pendiente; ninguna se barre debajo de la alfombra. La estructura está pensada para operar a escala delegacional y nacional, con la jerarquía Estado, Delegación y Centro y vistas consolidadas por nivel.

## Cómo está hecho

El frente del sistema actual es React con TypeScript; detrás hay una API en Node.js con Express y los datos viven en PostgreSQL. Corre en Railway, con despliegues desde GitHub apoyados en GitHub Actions, y la configuración y los secretos viven fuera del código. La aplicación es multiusuario: cada quien entra con su cuenta, ve solo los apartados que su rol le permite y cada movimiento importante deja asentado quién lo capturó y quién lo autorizó.

Las reglas de negocio viven en el sistema, no en la memoria del operador. Los límites se revisan antes de guardar y la pantalla dice qué regla se está aplicando; cuando la regla automática no alcanza, el sistema no bloquea a ciegas ni deja pasar en silencio: pide una decisión humana, la registra como excepción y deja la trazabilidad completa. Un registro que no cuadra tampoco desaparece: se guarda con su motivo o queda en revisión.

La interfaz se verifica en computadora, tableta y teléfono antes de dar un módulo por terminado, y los estados se comunican con texto e ícono, nunca solo con color, porque hay usuarios que no distinguen los colores.

## Mi papel

Defino el producto y las reglas, diseño los datos y los criterios de aceptación, y dirijo la construcción con agentes de IA. Cuando un usuario reporta una falla, el trabajo es buscar la causa raíz, probar la corrección en un entorno separado, publicarla y documentarla. Publicar no es terminar: la entrega se cierra cuando el usuario la ve funcionar con su flujo real.

## Sobre el código

El código de este sistema no se publica. Es el sistema real, en operación todos los días, y publicar su código sería entregar el mapa completo de algo que está trabajando. Lo que sí se puede ver es el sistema funcionando en la [demo en vivo](https://demo-reclutadores-hgz194-production.up.railway.app/), con datos ficticios; las credenciales de acceso se entregan únicamente junto con mi CV. Y si un reclutador o un evaluador técnico quiere revisar el código, puede solicitármelo y le doy acceso privado al repositorio.
