## El motor bajo el capó: Entendiendo los SGBD y sus funciones

En el punto anterior aprendimos que una Base de Datos es un almacén digital ordenado e inteligente de información, y que para gobernar ese almacén necesitamos un software especializado llamado **Sistema Gestor de Bases de Datos (SGBD)**. Pero, ¿qué hace realmente este software por dentro? ¿Por qué no nos basta con guardar los datos en una carpeta del sistema operativo y buscarlos manualmente?

El propósito real de un SGBD es actuar como una **capa intermediaria inteligente** entre los datos almacenados físicamente en el disco duro y las personas o aplicaciones que necesitan consultarlos o modificarlos. Gracias a esta capa, ni el usuario ni la aplicación tienen que preocuparse nunca de *dónde* ni *cómo* se guardan los datos exactos en el hardware. El SGBD abstrae internamente toda esa complejidad física y nos ofrece una interfaz limpia y sencilla desde la que sólo tenemos que "preguntar" (realizar consultas) y obtener respuestas instantáneas.

### Funciones fundamentales de un SGBD

Para cumplir esa misión de intermediario inteligente, todo SGBD lleva incorporadas de fábrica un conjunto de funciones críticas. Son los "superpoderes" que lo separan radicalmente de guardar datos sueltos en una simple hoja de cálculo:

1. **Definición de datos (Crear la estructura).**
   Antes de guardar el primer dato, alguien tiene que "levantar el edificio": crear la base de datos en sí, diseñar cada tabla, decidir qué campos (columnas) tendrá cada una y de qué tipo será cada campo (texto, número, fecha...). El SGBD proporciona las herramientas necesarias para crear, modificar y eliminar esas estructuras en cualquier momento. En los SGBD corporativos, esto se hace mediante un lenguaje de programación especializado llamado *DDL* (Lenguaje de Definición de Datos). En los SGBD ofimáticos como LibreOffice Base, lo haremos cómodamente a través de asistentes visuales y formularios gráficos sin escribir una sola línea de código.

2. **Manipulación de datos (El trabajo del día a día).**
   Una vez que la estructura está preparada, llega lo importante: trabajar con la información real. El SGBD permite realizar las cuatro operaciones esenciales sobre los registros:
   - *Insertar* datos nuevos (dar de alta un paciente, registrar una venta).
   - *Consultar* datos existentes (buscar todos los clientes de Castellón).
   - *Modificar* datos (actualizar el teléfono de un proveedor).
   - *Eliminar* datos (dar de baja un artículo descatalogado).

   En los SGBD profesionales, estas operaciones se realizan con un lenguaje de consultas llamado *SQL* (Structured Query Language). Por ejemplo, para consultar los clientes de Castellón, escribiríamos algo como esto:

   ```sql linenums="1"
   SELECT Nombre, Apellidos, Telefono
   FROM Clientes
   WHERE Ciudad = 'Castellón';
   ```

   En LibreOffice Base, las haremos también mediante formularios visuales y consultas diseñadas con asistentes gráficos sin necesidad de escribir código a mano.

3. **Integridad de los datos (El vigilante de las reglas).**
   De nada sirve tener una base de datos enorme si los datos que contiene son incorrectos o incoherentes. El SGBD aplica automáticamente un conjunto de *reglas de validación* que impiden que se introduzca información errónea o absurda. Por ejemplo:
   - Impide que dos alumnos tengan la misma Clave Primaria (el mismo ID).
   - Impide que en una matrícula se anote un código de alumno que no exista en la tabla de alumnos (protección de la Clave Foránea).
   - Impide que alguien escriba letras en un campo definido como numérico (la edad de una persona no puede ser "veintitrés").

   Si cualquier usuario o aplicación intenta romper una de estas reglas, el SGBD rechaza la operación en el acto y muestra un error. Así, la calidad de los datos queda protegida permanentemente.

4. **Control de concurrencia (Gestión de accesos simultáneos).**
   En una oficina o empresa real, muchas personas necesitan consultar o modificar los mismos datos al mismo tiempo. ¿Qué ocurre si dos administrativas intentan cambiar el teléfono del mismo cliente exactamente en el mismo segundo? Sin control, los datos colisionarían y se corromperían. El SGBD incorpora mecanismos internos de *bloqueo y turnos* que gestionan estas situaciones de forma transparente: mientras una persona está modificando un registro, el sistema puede bloquear temporalmente ese dato concreto para que nadie más lo altere hasta que la primera operación termine. Así se garantiza que todos los departamentos trabajen en paralelo sin que los datos se pisen entre sí.

5. **Gestión de transacciones (Todo o nada).**
   Imagina que un hospital está trasladando la historia clínica de un paciente de un departamento a otro dentro de la base de datos. Esta operación implica dos pasos: primero, borrar el registro del departamento antiguo y, segundo, insertarlo en el nuevo. ¿Qué ocurre si el sistema falla justo después del primer paso pero antes del segundo? El registro habría desaparecido del departamento original sin llegar nunca al destino: información perdida. Para evitar esta situación, el SGBD agrupa automáticamente las operaciones que van juntas lógicamente en un bloque llamado *transacción*. La regla es de hierro: o se ejecutan **todas** las operaciones del bloque con éxito, o si falla cualquiera de ellas, el sistema *deshace automáticamente* todo lo que ya había hecho, dejando la base de datos exactamente como estaba antes de empezar. Nunca a medias.

6. **Seguridad y autorizaciones (Control de acceso).**
   No todos los usuarios de una empresa deben poder ver o tocar toda la información. Un empleado de recepción necesita consultar datos de contacto de los pacientes, pero no debería poder acceder a sus historiales clínicos confidenciales ni, mucho menos, modificar la facturación. El SGBD permite definir *perfiles de usuario* con permisos muy detallados: quién puede leer, quién puede escribir, quién puede borrar, y sobre qué tablas o campos exactos. Este control estricto y granular protege la información sensible frente a accesos no autorizados, ya sean accidentales o intencionados.

7. **Copias de seguridad y recuperación (Supervivencia ante fallos).**
   Los discos duros fallan, la electricidad se corta, los usuarios cometen errores y borran datos sin querer. Un SGBD serio incorpora mecanismos automáticos o programables de *copia de seguridad (backup)* que permiten guardar una "fotografía" periódica del estado de toda la base de datos. Si ocurre un desastre, el sistema es capaz de *recuperar (restore)* la base de datos al último punto seguro conocido, minimizando la pérdida de información. Esta capacidad de resiliencia es absolutamente crítica para cualquier empresa que dependa de sus datos (es decir, todas).

8. **Diccionario de datos (El catálogo interno que lo sustenta todo).**
   Dentro de toda base de datos existe un registro oculto que el propio SGBD mantiene actualizado de forma automática. Este registro se llama *Diccionario de Datos* (o *catálogo del sistema*) y contiene la descripción exacta de cómo está organizada toda la información almacenada: qué tablas existen, qué campos tiene cada una, de qué tipo es cada campo, qué restricciones se han definido y qué relaciones cruzan unas tablas con otras. Es, en esencia, el "mapa del tesoro" que el motor consulta internamente cada vez que un usuario lanza una petición, para saber exactamente dónde y cómo buscar lo que se le pide. Todas las funciones anteriores dependen de este catálogo para funcionar correctamente.

![Ejemplo visual explicando qué son los Metadatos o Diccionario de Datos](img/tema1-011.png)



### Tipos de SGBD

No todos los SGBD son iguales. Dependiendo de dónde vayan a funcionar y de cuánta gente los vaya a usar al mismo tiempo, los dividimos en dos grandes familias:

#### SGBD Ofimáticos (o de Escritorio)

Están diseñados para ser instalados en el ordenador personal de un usuario o en una pequeña oficina. Son ideales para proyectos pequeños, registros de un comercio local o bases de datos de uso individual o de aprendizaje.

- **Características:** Son muy visuales, fáciles de aprender y todo (la base de datos y el motor de consultas) suele guardarse empaquetado en un único archivo de ordenador que te puedes llevar en un pen-drive.
- **Ejemplos clásicos:** [Microsoft Access](https://www.microsoft.com/es-es/microsoft-365/access) y **[LibreOffice Base](https://es.libreoffice.org/)** (el SGBD con el que trabajaremos de forma práctica en este módulo).

#### SGBD Corporativos (Cliente-Servidor)

Son los auténticos motores pesados de la industria tecnológica. Están diseñados para instalarse en grandes ordenadores (servidores) y atender las peticiones (consultas) de miles de usuarios al mismo tiempo de forma segura, a través de internet o una red de área local.

- **Características:** No suelen tener una interfaz visual gráfica amigable por defecto (se operan desde la consola u otras aplicaciones satélite), son extremadamente robustos, gestionan millones de registros al instante y cuentan con exhaustivos sistemas de seguridad corporativa y copias de respaldo automatizadas.
- **Ejemplos clásicos:** MySQL, MariaDB, PostgreSQL, Oracle Database o Microsoft SQL Server.

### El ecosistema tecnológico actual

Antes de que el Modelo Relacional dominara las oficinas, existieron bases de datos organizadas según el modelo *Jerárquico* o de *Red*, que hoy en día son auténticas piezas de museo. Sin embargo, no creas que "todo es Relacional" en el mundo moderno. Hoy en día existen potentes motores de bases de datos **No Relacionales (NoSQL)**, como *MongoDB* o *Redis*, diseñados para infraestructuras de Big Data, Redes Sociales o procesamiento masivo en la Nube. Aunque en este módulo de ofimática aprenderemos exclusivamente el SGBD Relacional, como futuro informático debes saber que ambos universos conviven.

---

### Autoevaluación rápida

??? question "¿Qué mecanismo utiliza el SGBD para evitar borrar datos a medias si se corta la luz?"
    La Gestión de transacciones. Agrupa operaciones de modo que o se ejecutan todas al 100%, o se cancelan todas sin hacer cambios a medias.

??? question "¿Dónde mira el SGBD para saber cuántas tablas hay creadas y de qué tipo es cada campo?"
    En el Diccionario de datos o Catálogo del sistema, que contiene la definición estructural de toda la base de datos.
