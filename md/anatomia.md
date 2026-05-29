## Anatomía de una Base de Datos Relacional

Como vimos en el punto anterior, el SGBD es el software que gobierna internamente toda la información almacenada. Pero para poder hacerlo de forma eficiente y sin errores, necesita organizar los datos bajo una estructura muy concreta. De entre todos los modelos que han existido a lo largo de la historia (jerárquicos, en red, NoSQL...), el **Modelo Relacional** sigue siendo el estándar organizativo universal indiscutible para la gestión administrativa, comercial y contable tradicional. Es el modelo que aprenderemos en este módulo y sobre el que trabajan los SGBD ofimáticos como LibreOffice Base.

### ¿Por qué se llama "Relacional"?

El término "relacional" proviene de su brillante forma de solucionar el problema de la redundancia que vimos en el punto anterior. En lugar de meter absolutamente todos los datos de una empresa en una única "sábana" o lista gigante (como haríamos en un documento o una hoja de cálculo simple), este modelo **divide lógicamente la información en apartados separados** y luego **establece vínculos o "relaciones"** entre ellos.

Piénsalo así: si guardamos toda la información de un instituto de una vez, tendríamos que escribir el nombre de un profesor y su correo electrónico treinta veces repetidas si imparte clase a treinta alumnos distintos. El modelo relacional detecta que esto es ineficiente y nos permite aislar las cosas. Creamos un listado *único* de profesores, un listado *único* de alumnos, y simplemente los "relacionamos" asociando un código entre ellos en el momento de la matrícula. Si el correo del profesor cambia, solo lo modificamos una vez en su listado aislado.

### Los Tres Elementos de su Anatomía

En una base de datos relacional, la información se organiza visualmente en forma de cuadrículas o rejillas. Su anatomía completa se construye apilando tres bloques básicos elementales:

1. **La Tabla (o Entidad)**:
   Es el contenedor principal y de mayor jerarquía dentro de un archivo de base de datos. Una tabla agrupa **exclusivamente** información sobre un único "tema" lógico del mundo real. Por ejemplo, en el sistema de un instituto, nunca mezclaríamos ordenadores y exámenes académicos en el mismo sitio; tendríamos una tabla específica y exclusiva para *Alumnos*, otra totalmente separada para *Asignaturas* y otra para *Equipos Informáticos*. Las bases de datos corporativas suelen tener cientos de tablas simultáneas.

2. **El Registro (Fila o Tupla)**:
   Si miramos el interior de una tabla de forma horizontal, cada línea completa o fila es un **Registro**. Representa un objeto, producto, matrícula o persona única. Tomando como ejemplo la tabla *Alumnos*, un registro será toda la franja horizontal que contiene toda la información de "Ana Gómez", y el siguiente registro será la información de "Luis Pérez". Cada vez que damos de alta a un usuario en una página web, el motor añade un registro a la tabla correspondiente.

3. **El Campo (Columna o Atributo)**:
   Si miramos la tabla de forma vertical, veremos los **Campos**. Son las categorías exactas de información que hemos decidido recoger (las cabeceras). Actúan como las preguntas cerradas de un formulario en papel: *¿Cuál es tu Nombre?*, *¿Cuál es tu DNI?*, *¿En qué ciudad vives?*. Todos los registros (filas) de una tabla comparten obligatoriamente las mismas columnas, aunque las dejen en blanco. El cruce exacto entre una fila (Ana) y una columna determinada (su Ciudad) es donde se inyecta o aloja un dato real.

![Tabla mostrando qué es un Registro, un Campo y un Dato](img/tema1-012.png)

### Las Piezas Clave: Claves Primarias y Foráneas

A medida que una base de datos crece, almacenar miles o millones de filas exige que el motor sepa distinguir unas tuplas de otras sin margen de error. Si tuviéramos tres alumnas que se llaman "Ana Gómez", el ordenador sufriría un colapso lógico al ordenarles sus notas si solo buscara por el cuadro del nombre. Para evitar esta ambigüedad, el modelo introdujo unas llaves muy concretas:

- **Clave Primaria (Primary Key - PK)**:
  Es un campo especial (una columna) que se designa y bloquea para identificar de forma **absolutamente única e irrepetible** a cada registro de la tabla. Sus reglas son de hierro: un motor SGBD jamás aceptará crear dos filas que tengan el mismo valor de PK, y prohibirá terminantemente que un usuario deje ese campo totalmente vacío (Regla de la no nulidad).
  *Ejemplos clásicos en la vida real:* El DNI/NIE oficial de un estudiante, la matrícula inconfundible de un coche, el número de la Seguridad Social, o simplemente un número ID informático autoincremental que la máquina va asignando sistemáticamente (+1, +2, +3).

- **Clave Foránea (Foreign Key - FK) o Clave Externa**:
  Aquí es donde ocurre la magia técnica de la palabra "Relacional". Cuando necesitamos que dos tablas separadas se crucen, simplemente creamos un campo especial, llamado **Clave Foránea**, y guardamos ahí el código PK de la base original. Ese simple valor numérico sirve de puente para que el SGBD pueda recuperar de inmediato toda la biografía asociada sin repetir datos en el disco duro.

![Tablas con Claves primarias, claves foráneas y relaciones](img/tema1-010.png)

### Otros objetos fundamentales de la base de datos

Aunque las "Tablas" son la estructura principal del Modelo Relacional y el **único** lugar donde se guardan los datos físicamente, los sistemas gestores de escritorio incorporan herramientas adicionales:

1. **Las Consultas**: Sirven para hacer preguntas complejas al SGBD y filtrar información.
2. **Los Formularios**: Proporcionan "caretas visuales" con casillas y botones para agregar o editar datos de forma cómoda.
3. **Los Informes**: Maquillan, estructuran y paginan los datos para convertirlos en documentos imprimibles.

---

### Ejemplo visual simplificado

*Fíjate cómo el valor "A001" de la primera tabla sirve de puente mágico en la segunda tabla.*

**Tabla 1: ALUMNOS (La Entidad Aislada Principal)**

| **ID_Alumno (PK)** | Nombre Completo | DNI Oficial | Población |
| :--- | :--- | :--- | :--- |
| **A001** | Ana Gómez | 12345678A | Valencia |
| **A002** | Luis Pérez | 87654321B | Alicante |

**Tabla 2: MATRICULAS (La Entidad Relacionada)**

| ID_Matricula (PK) | Fecha de alta | **Alumno (FK)** | Asignatura |
| :--- | :--- | :--- | :--- |
| MAT-1050 | 12/09/2026 | **A001** | Aplicaciones Ofimáticas |
| MAT-1051 | 12/09/2026 | **A002** | Sistemas Periféricos |



---

### Autoevaluación rápida

??? question "¿Qué es lo que JAMÁS puede repetirse ni quedarse en blanco dentro de una tabla?"
    El valor de la Clave Primaria (Primary Key - PK), ya que es el identificador absolutamente único del registro.

??? question "¿Cuál es la función de la Clave Foránea (FK)?"
    Servir como "puente" lógico para enlazar los datos de dos entidades distintas sin tener que repetir la misma información en las dos tablas.
