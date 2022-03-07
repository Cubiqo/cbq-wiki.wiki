El funcionamiento de la institución cuenta con varios procesos:

## Registro de nuevos alumnos
Los nuevos alumnos ingresan al sistema como Aspirantes. Desde el menú **Alumnos -> Aspirantes** es posible crear y administrar nuevos Aspirantes, como veremos más adelante en detalle, sin embargo es posible que un candidato realice una pre carga de datos desde la web, lo cual hace que el proceso de creación de aspirantes sea más rápido.

### Pre Inscripción
El proceso de Pre Inscripción consiste en el ingreso de información por parte del interesado mediante un formulario web y la posterior confirmación y completación de datos en el sistema SIIGAA. (ver modelo `AlumnoPreinscripto`)

#### Formulario Web
Mediante un formulario web alojado en la plataforma educativa los interesados pueden registrar sus datos para luego continuar con el proceso de inscripción como Aspirante en la Institución. El formulario no permite que una persona se registre dos veces a la misma carrera. Al enviar el formulario se crea una instancia del modelo `AlumnoPreinscripto` con el campo **activo = True** (ver endpoint `api/v1/pre_inscriptos/`).

(FOTO FORMULARIO)

#### Confirmación de datos
El listado de los interesados que completaron el formulario web de Pre Inscripción se encuentra en el Sistema en el menú **Alumnos -> Pre Inscripciones** 

(FOTO LISTADO PREINSCRIPTOS).

Aquí se listan las personas que completaron el formulario y que poseen el campo **activo = True** (ver endpoint `api/v2/get_pre_inscriptos` y archivo frontend `AlumnoAspirantePreInscripto.jsx`).

En esta vista podemos eliminar preinscripciones haciendo click en el icono del cesto de basura o editar los datos de una persona al hacer click en el icono del lápiz. Al editar una pre inscripción, se comienza con el proceso de creación de aspirante. 

### Creación de aspirantes
La creación de aspirantes consta de varios pasos. En el Paso 0 (archivo frontend `InscripcionPaso0.jsx`)tenemos una vista para realizar búsquedas manuales de personas por apellido o por documento, lo cual sirve para detectar alumnos existentes y evitar inscripciones duplicadas (ver endpoint `api/v2/list_alumnos_inscripciones`  y archivo frontend `AlumnoTableView.jsx`).

(FOTO PASO 0)

En caso de haber seleccionado editar una pre inscripción, en este paso la comprobación se realiza de manera automática haciendo una búsqueda de _documento_ primero y de _apellido_ y _nombre_ en caso de no tener resultados en la primer búsqueda (ver endpoint `api/v2/list_alumnos_inscripciones`  y archivo frontend `AlumnoTableView.jsx`).

Se trate de una búsqueda manual o automática, el resultado se puede ver en la tabla:

(FOTO PASO 0 con resultados)

Esta tabla muestra los resultados de los posibles alumnos coincidentes con los datos suministrados y el detalle de sus inscripciones a carreras. En caso de que alguno de los resultados coincida con la persona que se está tratando de crear como Aspirante, **se debe hacer click en la fila** de la tabla para que de esta manera el sistema vincule al alumno existente con esta nueva inscripción y actualice los datos en la base de datos. De lo contrario, en caso de omitir este paso y tratarse de un alumno previo, el sistema arrojará un error y no permitirá avanzar con la confirmación de la pre inscripción.



## Proceso de confirmación de Aspirantes como alumnos definitivos
## Confirmación de inscripciones a materias

