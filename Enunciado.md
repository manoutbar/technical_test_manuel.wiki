Clasificación de los pilotos en el World Kart Championship.

Dos objetivos:

1 - Responsive y UX aceptable

2 - Crear ruta para visualizar toda la info en una pantalla en la pared o se configura por defecto para resolución mayor?

Se mostrará la información global de todos los pilotos que han participado en las 10 carreras del campeonato.
Cada piloto cuenta con vista de detalle: información general, tiempos y posiciones en las distintas carreras.

Para la pantalla de visualización completa esta info irá rotando para la clasif general, la de cada carrera y los tiempos en cada una.
rota en todas las resoluciones o solo en la más grande?
(Lo que necesita es una página web donde pueda verse la clasificación global de todos los
pilotos que han participado en las 10 carreras de las que se compone este campeonato.
También necesitaría una pantalla individual de los pilotos donde saliera su información y
todos sus tiempos y posiciones en las diferentes carreras. Y que estas fueran rotando
automáticamente entre la clasificación general, la clasificación de cada cada carrera y los
tiempos en cada carrera de los pilotos.)

Datos en JSON con el formato
```
[
{
_id: 'ID DEL CHIP DE TIMING',
picture: 'FOTOGRAFÍA DEL PARTICIPANTE',
age: 'EDAD DEL PARTICIPANTE',
name: 'NOMBRE DEL PILOTO',
team: 'EQUIPO DEL PARTICIPANTE',
races: [
{

name: 'NOMBRE DE LA CARRERA',
time: 'TIEMPO EN LA CARRERA'
```