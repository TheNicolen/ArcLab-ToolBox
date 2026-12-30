# ArcLab ToolBox

Catalogo de proyectos, plantillas y mods revisados para ArcLab Studio.

## Proponer un recurso

Abre un issue en este repositorio y adjunta un ZIP de hasta 10 MiB (10485760 bytes). Incluye la licencia, la placa compatible y los pasos de prueba. Entrega un paquete de proyecto o datos.

## Publicar un recurso aprobado

Revisa el paquete y su licencia. Crea un release con una etiqueta propia y adjunta el ZIP si su tamano es de 1 a 10485760 bytes. Anade la entrada a catalogo.json mediante un pull request. La aplicacion comprueba el tamano declarado y el real antes de guardar el ZIP. Los archivos se descargan para que el usuario los revise y abra.

Cada entrada contiene id, titulo, descripcion, version, tipo (proyecto o mod), placa (basys3, nexysVideo o cualquiera), archivo (nombre del ZIP), bytes y url (enlace HTTPS del asset en Releases de este repositorio). Usa un id unico y un enlace a una version concreta.
