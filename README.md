# Diego Pasillas V. — Portafolio

Soy Senior AI Engineer y desarrollador Full Stack. Mi trabajo no es tanto escribir código como dirigir a quienes lo escriben: defino el producto, las reglas de negocio y los criterios de aceptación, coordino agentes de IA que construyen, y verifico cada entrega contra su fuente, con evidencia, antes de publicarla. Lo que sigue es el trabajo real detrás de esa frase, pieza por pieza.

## Las piezas

### 1. [Sistema de gestión de personal en producción](piezas/01-sistema-gestion-personal.md)

Una aplicación web de uso diario donde viven el personal, las incidencias, las vacaciones, el comedor, el presupuesto y la supervisión de asistencias, con autenticación, roles y permisos, flujos de aprobación y reportes. React y TypeScript en el frente, Node.js y PostgreSQL detrás, desplegada en Railway. No es una demo: está en producción, con usuarios reales, y cada módulo se verifica en computadora, tableta y teléfono antes de darse por terminado. El código no se publica: el sistema se muestra funcionando en una demo con datos sintéticos (en preparación; el enlace quedará publicado aquí mismo, y las credenciales de acceso se entregan únicamente junto con mi CV), y quien quiera revisar el código puede solicitarme acceso privado.

### 2. [APRENDE — plataforma de estudio para admisión a media superior](piezas/02-aprende.md)

Una plataforma para los chavos que se preparan para el examen de admisión a media superior: un banco de 1,644 preguntas organizado en 10 materias y 95 temas, práctica tema por tema y avance registrado, para que el progreso se vea y no se adivine. Next.js, React, TypeScript y SQLite.

### 3. [Orquestación de agentes de IA con MCP](piezas/03-orquestacion-agentes-mcp.md)

El método con el que construyo todo lo demás: varios agentes de IA con roles separados —diseño, datos y backend, verificación— conectados a GitHub y a mi entorno de trabajo mediante servidores MCP. Cada encargo nace de una especificación versionada en git, con criterios de aceptación y casos límite definidos antes de escribir código, y ninguna entrega se cierra porque el agente diga que ya quedó.

### 4. [Migración de arquitectura a Java 21, Oracle y OpenShift](piezas/04-migracion-java-oracle.md)

El caso de estudio de la migración del sistema en producción a una plataforma empresarial: Java 21 con Spring Boot, Angular 21 y Oracle, apartado por apartado, con el backend y el frontend juntos y fronteras limpias entre módulos, pensado para que partirlo en microservicios en OpenShift sea un trabajo mecánico y no una reconstrucción.

## Cómo trabajo

El alcance, los criterios de aceptación y los casos límite se definen antes de construir (Spec-Driven Development). Quien construye no se certifica solo: cada entrega se coteja contra la especificación y contra el sistema vivo. Y el cierre de una entrega no es que las pruebas pasen, es ver el resultado funcionando con el flujo real, en los tres tamaños de pantalla.

## Contacto

Estado de México / CDMX · Trabajo remoto
diegopasillasvilchis@gmail.com · [LinkedIn](https://www.linkedin.com/in/diego-pasillas-vilchis-5b7302457/) · [GitHub](https://github.com/diego131288)

---

## English

I'm a Senior AI Engineer and Full Stack developer. My job is less about writing code than directing the ones who write it: I define the product, the business rules and the acceptance criteria, coordinate AI agents that build, and verify every delivery against its source, with evidence, before shipping. This repo holds the real work behind that, piece by piece: a personnel-management system running in production (shown through a demo with synthetic data; the code is not public and is shared privately on request), APRENDE, a study platform for high-school admission built with Next.js and TypeScript, my agent-orchestration method with MCP, and a case study on migrating the production system to Java 21, Spring Boot, Angular 21 and Oracle, designed to split into microservices on OpenShift.
