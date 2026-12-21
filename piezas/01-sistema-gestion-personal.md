# Sistema de gestión de personal en producción

**React · TypeScript · Node.js / Express · PostgreSQL · Railway · GitHub Actions**

> Demo con datos sintéticos: en preparación; en cuanto esté lista, el enlace para entrar a verla quedará publicado aquí mismo. Las credenciales de la cuenta de demostración se entregan únicamente junto con mi CV.
> El código no se publica: si quieres revisarlo, solicítame acceso y te lo comparto de forma privada.

## De dónde nació

Este sistema nació de un problema muy concreto: la gestión de personal estaba repartida en hojas de cálculo y procesos manuales, y así las incidencias se perdían, las vacaciones se cruzaban y nadie tenía la foto completa de nada. Cada área llevaba sus reglas en la memoria de quien la operaba, y cuando esa persona no estaba, la regla tampoco.

Lo que hice fue diseñar y dirigir la construcción de una aplicación web donde todo eso vive en un solo lugar: personal, incidencias, vacaciones, comedor, presupuesto y supervisión de asistencias, con su autenticación, sus roles y permisos, sus flujos de aprobación y sus reportes.

## Cómo está hecho

El frente es React con TypeScript; detrás hay una API en Node.js con Express y los datos viven en PostgreSQL. Corre en Railway, con despliegues desde GitHub apoyados en GitHub Actions, y la configuración y los secretos viven fuera del código. La aplicación es multiusuario: cada quien entra con su cuenta, ve solo los apartados que su rol le permite y cada movimiento importante deja asentado quién lo capturó y quién lo autorizó.

Las reglas de negocio viven en el sistema, no en la memoria del operador. Los límites se revisan antes de guardar y la pantalla dice qué regla se está aplicando; cuando la regla automática no alcanza, el sistema no bloquea a ciegas ni deja pasar en silencio: pide una decisión humana, la registra como excepción y deja la trazabilidad completa. Un registro que no cuadra tampoco desaparece: se guarda con su motivo o queda en revisión.

La interfaz se verifica en computadora, tableta y teléfono antes de dar un módulo por terminado, y los estados se comunican con texto e ícono, nunca solo con color, porque hay usuarios que no distinguen los colores.

## Mi papel

Defino el producto y las reglas, diseño los datos y los criterios de aceptación, y dirijo la construcción con agentes de IA. Cuando un usuario reporta una falla, el trabajo es buscar la causa raíz, probar la corrección en un entorno separado, publicarla y documentarla. Publicar no es terminar: la entrega se cierra cuando el usuario la ve funcionar con su flujo real.

## Sobre el código

El código de este sistema no se publica. Es el sistema real, en operación todos los días, y publicar su código sería entregar el mapa completo de algo que está trabajando. Lo que sí se puede ver es el sistema funcionando: la demo corre con datos sintéticos y una cuenta de demostración, y el enlace para entrar a verla quedará publicado en este mismo portafolio en cuanto esté lista; las credenciales de acceso se entregan únicamente junto con mi CV. Y si un reclutador o un evaluador técnico quiere revisar el código, puede solicitármelo y le doy acceso privado al repositorio.
