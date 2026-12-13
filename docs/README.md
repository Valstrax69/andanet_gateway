# Diagramas de la arquitectura

Archivos editables de los diagramas que acompañan al documento arc42 de la EFT.
Están **sin comprimir**, así que Git muestra sus cambios y se pueden abrir y
corregir en draw.io (Archivo → Abrir desde → Dispositivo).

| Archivo | Qué contiene |
|---|---|
| `arquitectura-c4.drawio` | Cinco páginas: C4 niveles 1 a 4 y el diagrama de despliegue con el dimensionamiento |
| `procesos-bpmn.drawio` | Dos páginas: el BPMN AS-IS y el TO-BE del informe de mejora empresarial |
| `figuras/` | Las mismas figuras exportadas a PNG, que son las que van en el informe |

Los diagramas no se dibujaron a mano: se generan desde una definición única, de
modo que el `.drawio` y la figura del informe no se puedan desincronizar. Si hay
que corregir uno, conviene corregir la definición y volver a generar, no editar
solo el `.drawio`.
