# Contribuir

Guía por defecto para los repositorios públicos de
[CSalcedoDataBI](https://github.com/CSalcedoDataBI). **Si el repositorio tiene su
propio `CONTRIBUTING.md`, ese manda** — suele traer los comandos concretos para
comprobar el cambio, que esta guía no puede saber.

## Antes de escribir código

**Abre un issue primero para cualquier cosa que no sea una errata.** No es
burocracia: sale más barato para los dos discrepar sobre el alcance en tres
frases que después de que hayas invertido una tarde en algo que no encaja.

Arreglos pequeños y evidentes —un enlace roto, un número equivocado, un ejemplo
que ya no corre— no necesitan issue. Mándalos.

## Antes de pedir revisión

Casi todos estos repositorios traen comprobaciones que se corren en local: mira
su README o su carpeta `.github/workflows/` para ver cuáles y cómo. Existen para
que la revisión trate de si el cambio es **correcto**, y no de si está **roto**.

Si están en rojo, no pidas revisión todavía. Y si no entiendes por qué fallan,
dilo en el PR — es información útil sobre la herramienta, no una falta tuya.

## Lo que suele entrar

- Un arreglo que viene con el caso que lo demuestra. Un número en el mensaje del
  commit vale más que un adjetivo.
- Un cambio que deja el proyecto más pequeño o más claro de como lo encontró.
- Documentación que elimina una pregunta que alguien hizo de verdad.

## Lo que no

- Una refactorización sin cambio de comportamiento y sin una medición detrás.
- Una dependencia nueva para algo que la librería estándar ya hace.
- Un cambio que amplía para qué sirve el repositorio.

Ninguna de esas es un rechazo a ti: son decisiones de alcance, y son más fáciles
de tomar antes del trabajo que después.

## Commits

Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`), en inglés. El mensaje
debe decir **por qué**, porque el diff ya dice qué.

## Licencia

Al contribuir aceptas que tu aportación se publique bajo la licencia de ese
repositorio (casi siempre MIT). Si contribuyes en nombre de una empresa,
asegúrate de que puedes.

## Conducta

Aplica el [código de conducta](CODE_OF_CONDUCT.md). Reportes a
**contacto@csalcedodatabi.com**.
