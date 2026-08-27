# Política de seguridad

Esta política vale para todos los repositorios públicos de
[CSalcedoDataBI](https://github.com/CSalcedoDataBI), salvo que un repositorio
publique la suya propia.

## Cómo reportar

**No abras un issue público para un problema de seguridad.** Un issue es visible
para cualquiera desde el momento en que se crea, incluido el tiempo que pase
antes de que exista un arreglo.

Dos vías, en este orden:

1. **Reporte privado de GitHub** — en el repositorio afectado, pestaña
   **Security → Report a vulnerability**. Es la vía preferida: queda ligada al
   repositorio, es privada, y permite publicar después un aviso con crédito.
2. **Correo** a **contacto@csalcedodatabi.com**, si no tienes cuenta de GitHub o
   el reporte privado no está disponible en ese repositorio.

Incluye lo necesario para reproducirlo: la versión, los pasos, y qué esperabas
que pasara en su lugar. Un reporte imperfecto es mejor que ninguno — si no estás
seguro de que sea un fallo de seguridad, mándalo igual.

## Qué esperar

Esto lo mantiene una persona, no una empresa con guardia 24/7. El compromiso
honesto es modesto en vez de impresionante:

- **Acuse de recibo en 5 días hábiles.**
- Una evaluación, y un arreglo o una decisión de no arreglar, en cuanto sea
  practicable.
- Crédito en el aviso publicado cuando tu reporte lleve a un arreglo, salvo que
  prefieras lo contrario.

Si pasa una semana sin respuesta, insiste por la otra vía. No es desinterés: es
que se perdió.

## Alcance

Lo que vive en estos repositorios: el código, los scripts, las plantillas y los
flujos de trabajo publicados. La mayoría son herramientas de análisis y
plantillas de visualización que corren en la máquina de quien las instala, así
que lo más relevante suele ser la ejecución de código no previsto, un secreto
filtrado en el historial, o una dependencia comprometida.

Los hallazgos en dependencias de terceros pertenecen a su proyecto de origen —
pero cuéntamelos igual si alguno de estos repositorios queda afectado. Prefiero
enterarme dos veces que ninguna.

## Divulgación

La preferencia es divulgación coordinada: se arregla, se publica el aviso, y se
da crédito. Si un problema afecta a personas que ya usan la herramienta, la
prioridad es que puedan actualizar antes de que el detalle sea público.
