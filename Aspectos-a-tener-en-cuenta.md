# Técnicas

- En la vista del administrador de bootcamps, disponer un botón para generar el cálculo del score del bootcamp con base en el modelo de puntaje del validador.
- Al momento de guardar una review se debe calcular con base en los 3 puntajes definidos (`overall`, `curriculum`, `job support`), en caso de no contar con los datos de estas categorías (cómo en los casos del scraping) tomar 1 solo score y fijarlo en el campo `score`

# Negocio

- Al crear el programa del bootcamp dentro de la plataforma tiene 2 opciones:
    - Opción 1: Cargar el pdf con el contenido del programa y mostrar el mismo (asociando un File al programa en el registro)
    - Opción 2: Crear el programa usando la plataforma (dejando sin asociar un File en el registro)


## Bootcamp

Estructura de los bootcamps

```
Bootcamp
  - Programas
      - Content (PDF)
      - Programs
 - Sucursales 
```

```mermaid
graph TD
A-->B;
A-->C;
B-->D;
C-->D;
```

