# Orquestación de agentes de IA con MCP

**LLM · MCP · GitHub · Google Workspace · Spec-Driven Development**

## El problema que resuelve

Generar código con inteligencia artificial es lo fácil; lo difícil es que lo que salga sea correcto, verificable y se pueda mantener. Un agente suelto produce código rápido y también errores rápidos: inventa datos, cierra tareas que no verificó y pierde el contexto entre sesiones. El trabajo útil no es pedirle cosas a un chat; es montar un sistema de trabajo donde varias IA construyan, se auditen entre sí y dejen evidencia.

## Cómo trabajo

Mi trabajo no es tanto escribir código como dirigir a quienes lo escriben: coordino varios agentes de IA con roles separados, unos en diseño, otros en datos y backend, otros verificando, conectados a GitHub y a mi entorno de trabajo mediante servidores MCP y conectores. Cada encargo nace de una especificación que queda versionada en git, con sus criterios de aceptación y sus casos límite definidos desde antes —eso es el Spec-Driven Development en la práctica— y el seguimiento vive en tableros y bitácoras, para que ninguna entrega dependa de la memoria de una sesión.

Y ninguna entrega se cierra porque el agente diga que ya quedó: yo cotejo cada una contra la fuente, con evidencia —integridad del paquete, alcance real de los cambios, reglas verificadas en el código y el resultado funcionando en pantalla— y el cierre real es ver el resultado operando. Los agentes ejecutan; especificar, dirigir y verificar es lo mío.

## Decisiones que sostienen el método

Quien construye no se certifica solo: otra revisión compara la entrega contra el encargo y contra el sistema real. Sin evidencia no hay cierre, porque una declaración de «listo» no vale sin pantalla, prueba o archivo que lo sostenga. El contexto se escribe: decisiones, reglas y estado quedan en documentos que cualquier agente puede retomar en la siguiente sesión. Y los datos personales no viajan sueltos: se tapan, se recortan o se sustituyen antes de compartir una captura o un paquete con un ejecutor.

El mismo método sostiene el sistema en producción, su migración a stack empresarial y la automatización documental de mi entorno: varias IA trabajando en paralelo, con control de cambios, auditoría y verificación antes de publicar. La IA acelera; la responsabilidad del resultado no se delega.
