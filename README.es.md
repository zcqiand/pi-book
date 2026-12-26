# Pi de cero a la práctica - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

«Pi de cero a la práctica» es un libro tutorial sobre agentes de programación de IA para terminal, escrito con base en la versión congelada Pi 1.0.2 y orientado a la práctica de ingeniería: con Pi (la CLI pi), una herramienta de código abierto MIT e independiente del modelo, como vehículo, recorre la escalera completa «usar la herramienta → modificar la herramienta → incrustar la herramienta»: desde la instalación y la primera ejecución hasta el desarrollo de extensiones en TypeScript y la distribución mediante packages, luego la integración en tus propios sistemas y CI vía CLI / flujo de eventos JSON / RPC / SDK, y finalmente la práctica de proyectos en dos repositorios reales Next.js 15 full-stack con etiquetas congeladas. El texto principal trata solo conceptos estables (bucle del agente, árbol de sesiones, modelo de extensiones, contrato del SDK); los comandos de instalación y los detalles de interfaz, que cambian con facilidad, se recogen en el apéndice con la nota «a fecha de la versión congelada de Pi».

El libro tiene 36 capítulos en seis volúmenes: Volumen 1, Introducción — Conducir un agente de terminal por primera vez (modelo mental y selección de modelo); Volumen 2, Uso diario — Convertir Pi en tu herramienta principal (interacción, prompts y sesiones: tres habilidades y dos rondas de práctica); Volumen 3, Personalización — Del uso a la modificación (desarrollar tus propios paquetes de extensión y distribuirlos); Volumen 4, Automatización — De la línea de comandos a la integración embebida (dos canales programáticos, scripting e integración, y el límite de seguridad en modo desatendido); Volumen 5, Práctica de proyecto I — Rebanadas full-stack de una plataforma de identidad SaaS (rebanadas de seis capas con contrato primero: contrato → datos → servidor → frontend → pruebas → despliegue); Volumen 6, Práctica de proyecto II — A por el sistema de gestión de laboratorios (rebanadas de funcionalidad, colaboración entre repositorios, resolución de defectos, observación de rendimiento, con cierre de retrospectiva de dos repositorios y flujo de trabajo). Los 17 capítulos de práctica representan el 47 % del libro. No hace falta haber usado Pi: basta con fundamentos en cualquier lenguaje de programación y saber usar la línea de comandos; los desarrolladores que ya usan otras herramientas de programación con IA pueden entrar por la comparación de los tres tipos de herramientas del capítulo 1.

## Características del libro

**Primero, una línea principal abierta e independiente del modelo, sin ataduras a fabricantes.** Pi tiene licencia MIT y puede explicarse a nivel de código fuente; se pueden conectar suscripciones, claves de API y modelos locales, con 15+ proveedores de modelos para cambiar libremente, de modo que el libro no queda a merced del ritmo de iteración de producto de un solo fabricante.

**Segundo, la escalera completa «usar → modificar → incrustar» en un solo recorrido.** Desde el uso diario hasta el desarrollo de extensiones en TypeScript y la distribución mediante packages, pasando por la integración en producción y en pipelines de CI a través de cuatro canales (CLI, flujo de eventos JSON, RPC y SDK), sin conformarse con «saber usarlo».

**Tercero, dos repositorios de ejemplo reales recorren el libro; el destino no es una pequeña herramienta de demostración.** Los 17 capítulos de la segunda mitad realizan rebanadas con contrato primero, despliegue y resolución de problemas entre repositorios sobre dos repositorios Next.js 15 full-stack con etiquetas congeladas; los entregables de cada capítulo aterrizan en puertos verificables y en compilación y pruebas: clona y ejecuta.

**Cuarto, la seguridad se enseña como disciplina, con dos líneas de defensa en capítulos independientes.** Pi se ejecuta con privilegios de host y no ofrece sandbox: el capítulo 10 establece el mecanismo de confianza en modo interactivo y la interceptación de comandos peligrosos, y el capítulo 19 establece el límite de mínimo privilegio para la operación desatendida, entrenando tres disciplinas desde el primer día: confirmación de confianza, interceptación de comandos peligrosos y automatización con mínimo privilegio.

**Quinto, fundamentos generales como red de seguridad: el aprendizaje no se pierde si cambias de herramienta.** El libro abre con una comparación de selección de agentes de terminal (las fronteras entre agentes, herramientas de autocompletado y asistentes de chat), de modo que, aunque al final no elijas Pi, te llevas una metodología completa de ingeniería de IA para terminal.

**Sexto, cada capítulo está orientado a entregables, con una referencia de versión congelada trazable.** El criterio para dar por terminado un capítulo no es «haberlo leído», sino alcanzar uno a uno los entregables de fin de capítulo; el libro está anclado a la versión congelada Pi 1.0.2 y a las etiquetas congeladas de ambos repositorios, y el código y los comandos de cada capítulo indican el repositorio de origen y la referencia de versión: ejecutable, testeable y trazable.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| lab-management-system-nextjs @ v0.3.87-20261004 | Sistema de gestión de laboratorios basado en Next.js 15 + TypeScript (puerto de desarrollo 5201), proyecto integral del volumen 6: rebanadas de funcionalidad, cadenas de cambio de schema, enlace del módulo de reservas con la gestión de recursos, colaboración entre repositorios, resolución de defectos complejos, observación de rendimiento de consultas lentas y consolidación de ingeniería |
| saas-identity-platform-nextjs @ v0.7.70-20261004 | Plataforma de identidad SaaS multiinquilino y multiaplicación basada en Next.js 15 / App Router + TypeScript (puerto 5101), proyecto integral del volumen 5: rebanadas full-stack de seis capas con contrato primero — cambios de contrato openapi y generación de cliente, capa de datos drizzle, endpoints de servidor, integración de frontend con react-query, línea de defensa de pruebas y revisión cruzada, despliegue y verificación de humo |

> Los repositorios de ejemplo que acompañan al libro son proyectos reales e independientes, publicados con etiqueta congelada y anclados a los capítulos del libro; clona, cambia a la etiqueta correspondiente y síguelo capítulo a capítulo. Las direcciones de los repositorios se publican en los recursos adicionales del libro.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título "代码清单 N-M" (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Instalación de Pi (Node.js >= 22.19; todas las pruebas prácticas del libro están ancladas a Pi 1.0.2, y el capítulo 2 incluye una sección dedicada a la adaptación por plataforma)
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
# Tres opciones para conectar un modelo: suscripción / clave de API / modelo local (consulta el capítulo 4 para la integración y selección de 15+ proveedores)
# Requisitos de entorno de los volúmenes de casos (capítulos 20-36): Node.js, Git, PostgreSQL
node --version
git --version
psql --version
# Clona los dos repositorios de ejemplo y cambia a las etiquetas congeladas (las direcciones se publican en los recursos adicionales del libro)
cd saas-identity-platform-nextjs
git checkout v0.7.70-20261004
npm ci
npm run dev
# Abre http://localhost:5101 en el navegador (lab-management-system-nextjs usa 5201)
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单33-*   # Capítulos 1-33, 49 archivos de listado en total (nombrados 「代码清单N-M_ 描述.扩展名」, es decir, ListingN-M_description.ext)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
