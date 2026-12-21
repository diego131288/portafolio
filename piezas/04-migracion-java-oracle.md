# Migración de arquitectura a Java 21, Oracle y OpenShift

**Java 21 · Spring Boot · Angular 21 · Oracle · Maven · APIs REST**

> Caso de estudio de arquitectura. El código de la migración no se publica: aquí va la explicación del método y de las decisiones, sin código del sistema.

## El problema

En paralelo al sistema que ya opera, estoy llevando a cabo su migración a una plataforma empresarial. El destino es Java 21 con Spring Boot, Angular 21 y Oracle, pensado para correr en OpenShift, y la forma de llegar ahí importa tanto como el destino: el sistema original resuelve la operación de hoy, pero una plataforma empresarial exige otro stack, otra base de datos y fronteras que permitan crecer sin reescribir todo otra vez. Migrar no era traducir pantallas: era conservar reglas, datos y permisos mientras cambia la tecnología completa.

## Cómo se está haciendo

Voy apartado por apartado, con el backend y el frontend juntos, definiendo los criterios de aceptación antes de escribir código. Aprendí por la mala que construir primero todo el backend esconde los botones, los datos y los catálogos que solo aparecen cuando alguien usa la pantalla, así que cada apartado se construye completo y se compara contra el sistema vivo, con datos reales, no contra una lista de pruebas.

Cada módulo declara cuál es su fuente de datos y respeta sus fronteras: dueño de tablas por apartado, contratos estables entre módulos y nada de escrituras directas cruzadas. La razón es práctica: cuando toque partir esto en microservicios, quiero que sea un trabajo mecánico y no haya que reconstruir nada. Los permisos son atómicos, por apartado y por operación, no roles gigantes que abren todo.

Los datos se migran con un proceso de extracción, validación y reconciliación contra la fuente: duplicados, fechas inválidas o claves sin correspondencia quedan en cuarentena, con su motivo, nunca descartados en silencio. Y el modelo separa a la persona de su plaza y de su centro de trabajo, para no amarrar el sistema a una sola unidad.

## Estado

La migración avanza apartado por apartado mientras el sistema original sigue en producción: la operación no se detiene para migrar. El punto de este caso es el método —cambiar de stack sin perder reglas, datos ni trazabilidad— más que una fecha de término.
