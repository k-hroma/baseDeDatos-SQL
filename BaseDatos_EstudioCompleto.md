# BASE DE DATOS I — Material de Estudio Completo

> **Tecnicatura Universitaria en Programación**

---

# PARTE 1: RESUMEN TEÓRICO

---

## 1. INTRODUCCIÓN A LAS BASES DE DATOS

### 1.1 ¿Qué es una Base de Datos?

Un **sistema de base de datos** (también llamado DBMS — _DataBase Management System_) es un conjunto de datos estructurados e interrelacionados junto con el software que permite acceder, almacenar, recuperar y manipular dichos datos para producir información.

Una base de datos consta de dos partes:

- **Los datos**: la información propiamente dicha (ej: nombre, edad, curso de un alumno).
- **Los metadatos**: describen la estructura de los datos (nombre del atributo, tipo de dato, longitud, etc.).

**Definición de modelo de base de datos**: es un concepto (no un objeto físico) que especifica cómo van a estar organizados y relacionados los datos dentro de la base de datos.

---

### 1.2 Componentes de un Sistema de Base de Datos

Un DBMS está formado por dos grandes componentes:

#### Gestor de Almacenamiento

- Función principal: almacenar, recuperar y actualizar datos.
- Recibe instrucciones en **DML** (Data Manipulation Language) y las traduce a instrucciones del sistema de archivos.
- Se compone de:
  - **Gestor de archivos**: gestiona las operaciones contra el disco rígido.
  - **Gestor de memoria**: trae datos desde el disco a la RAM y gestiona la caché.

#### Procesador de Consultas

- **Intérprete de DDL**: interpreta instrucciones de definición de datos.
- **Compilador de DML**: traduce instrucciones DML a un plan de evaluación optimizado.
- **Motor de evaluación de consultas**: ejecuta los planes generados por el compilador.

---

### 1.3 Ventajas del Enfoque de Bases de Datos

| Ventaja                     | Descripción                                                                     |
| --------------------------- | ------------------------------------------------------------------------------- |
| **Compartir datos**         | Varias aplicaciones acceden a los mismos datos sin modificarlos.                |
| **Reducir la redundancia**  | Se evita almacenar el mismo dato múltiples veces.                               |
| **Evitar inconsistencias**  | Datos duplicados con valores distintos; se eliminan con control de redundancia. |
| **Manejo de transacciones** | Una transacción aplica todas sus operaciones o ninguna (atomicidad).            |
| **Integridad de datos**     | Garantiza la correctitud de los datos mediante reglas de negocio.               |
| **Control de seguridad**    | Acceso solo por canales adecuados; restricciones por usuario y operación.       |

---

### 1.4 Independencia de los Datos

**Definición**: la inmunidad de las aplicaciones a cambios en la representación física y técnicas de acceso de los datos.

Esto significa que se puede cambiar la forma de almacenar físicamente los datos (codificación, indexado, representación) sin modificar el código de la aplicación. Permite además que la base de datos crezca (nuevos atributos en una entidad) sin afectar a las aplicaciones que no los usan.

---

## 2. EVOLUCIÓN DE LOS SISTEMAS DE BASES DE DATOS

### 2.1 Sistema de Archivos (File Systems)

- Datos en archivos planos (texto o binarios).
- Toda relación, búsqueda y validación debe ser programada explícitamente.
- **Desventaja principal**: capacidad de crecimiento limitada; no hay relaciones nativas entre datos.

---

### 2.2 Modelo Jerárquico (Hierarchical)

- Estructura de **árbol invertido**: relaciones padre-hijo.
- Un nodo hijo tiene **un único padre**; un padre puede tener **múltiples hijos**.
- Introduce relaciones **1 a N** (uno a muchos).
- Las relaciones son **físicas** (a nivel de direcciones de memoria): el registro hijo almacena la dirección de su padre.

**Desventajas**:

- Hay que conocer toda la estructura para acceder a un dato.
- No implementa claves primarias ni campos únicos → posible duplicidad.
- No hay integridad referencial: se puede borrar un padre sin eliminar sus hijos.
- Desnormalización: sin controles que impidan redundancia de datos.
- Difícil de mantener si se agrega una nueva relación.

---

### 2.3 Modelo de Red (Network)

- Refinamiento del modelo jerárquico.
- Un nodo hijo puede tener **más de un padre** → soporta relaciones **N a M** (muchos a muchos).
- Las relaciones se denominan **sets**. Cada set tiene un **owner** (dueño) y cero o más **members** (miembros).

**Ventajas** respecto al jerárquico:

- Más tipos de relaciones.
- Mayor flexibilidad.

**Desventajas**:

- Aun hay que conocer todo el modelo para navegar los datos.
- Curva de aprendizaje alta del lenguaje de consulta.
- Cambios estructurales son difíciles: las relaciones son físicas, no lógicas.
- Un cambio estructural implica cambios en el código de la aplicación.

---

### 2.4 Modelo Relacional (Relational)

- Surge para mejorar las restricciones de los modelos anteriores.
- **Cualquier dato puede accederse sin recorrer toda la estructura**: basta con saber qué se busca.
- Las relaciones entre tablas no dependen de su posición jerárquica.
- Permite agregar tablas y relaciones en cualquier momento sin reestructurar todo el modelo.
- Las consultas se expresan en **SQL** (Structured Query Language).

> Este modelo es la base de los **RDBMS** (_Relational DataBase Management System_), como PostgreSQL, MySQL, SQL Server, etc.

---

## 3. ARQUITECTURA ANSI/SPARC (TRES NIVELES)

La arquitectura ANSI/SPARC describe tres niveles de abstracción en un DBMS:

### Nivel Externo (Lógico de Usuario)

- El más cercano al usuario.
- Cada usuario ve la base de datos de la manera que le corresponde (una **vista**).
- Para un usuario final: interfaz gráfica o lenguaje de consulta.
- Para un desarrollador: lenguaje de programación con interfaces DDL y DML.

### Nivel Conceptual (Lógico)

- Nivel de indirección entre el externo y el interno.
- Es **único**: describe la estructura global de la base de datos (qué datos se almacenan y sus relaciones).
- Se define con DDL.
- No contiene referencias a la representación física.

### Nivel Interno (Físico)

- El más cercano al almacenamiento físico.
- Describe tipos de registros, índices, etc.
- No define páginas de memoria ni detalles de hardware.

**Ejemplo**: una misma tabla `empleados` almacenada como registros de 20 bytes (nivel interno), representada con campos `código`, `departamento`, `salario` (nivel conceptual), y expuesta con diferentes vistas según el rol del usuario (nivel externo: tesorería ve todo, RRHH solo ve código y departamento).

---

## 4. EL MODELO RELACIONAL

### 4.1 Conceptos Fundamentales

| Término                        | Definición                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Entidad**                    | Objeto del mundo real distinguible de los demás (ej: persona, cuenta, libro). Posee atributos que la identifican unívocamente. |
| **Dominio**                    | Conjunto de valores posibles para un atributo (ej: dominio de `edad` = enteros entre 0 y 130).                                 |
| **Registro / Fila / Tupla**    | Una instancia concreta de datos; una entidad dentro de la tabla.                                                               |
| **Campo / Columna / Atributo** | Propiedad de la entidad; se repite en todos los registros pero no necesariamente con los mismos valores.                       |
| **Tabla**                      | Representación de un conjunto de entidades del mismo tipo. Estructura lógica (abstracción del almacenamiento físico).          |

**Principio clave**: los operadores del modelo relacional actúan sobre tablas y producen tablas como resultado. Esto permite **anidar operaciones** (el resultado de una puede ser la entrada de otra).

---

### 4.2 Relaciones entre Entidades

Una **relación** es una asociación entre entidades. Sus características son:

- **Grado**: cantidad de tablas que intervienen. El más común es el **binario** (2 tablas); también hay ternario (3), etc.
- **Cardinalidad**: cuántas entidades de una tabla se asocian con entidades de la otra.

#### Tipos de Cardinalidad

**Uno a Uno (1-1)**

- Una entidad en A se asocia con a lo sumo una entidad en B, y viceversa.
- Ejemplo: persona ↔ historia clínica.
- Son poco comunes; se usan principalmente para eliminar valores NULL en campos con baja frecuencia de uso.

**Uno a Muchos (1-N)**

- Una entidad en A se asocia con una o más en B, pero una entidad en B solo se asocia con una en A.
- Ejemplo: país ↔ provincias.
- **Las más comunes** en bases de datos relacionales.

**Muchos a Muchos (N-M)**

- Una entidad en A se asocia con una o más en B, y viceversa.
- Ejemplo: alumnos ↔ materias.
- Para implementarlas correctamente se crea una **tabla intermedia** y dos relaciones 1-N, evitando redundancia de datos y facilitando consultas.

#### Restricciones sobre las Relaciones

- **Obligatoria**: el atributo que referencia otra entidad **no puede quedar vacío** (NOT NULL).
- **Única**: el atributo que referencia otra entidad **no puede repetirse** (UNIQUE).
- **Obligatoria y Única**: combinación de ambas.

---

### 4.3 Claves (Keys)

Una **clave** es un campo (o conjunto de campos) que puede vincular tablas y/o identificar registros. Las claves también son **índices**.

#### Clave Primaria (Primary Key — PK)

- Identifica de forma **unívoca** un registro dentro de una tabla.
- Los campos que la conforman deben ser **únicos** y **no nulos** (obligatorios).
- Solo puede haber **una clave primaria por tabla**.
- Por convención y rendimiento, se usan campos de tipo entero.

#### Clave Única (Unique Key)

- Establece una restricción de **unicidad** sobre uno o más campos.
- A diferencia de la PK, puede haber **múltiples claves únicas** por tabla.
- Los campos con clave única no se usan como referencia en relaciones a menos que también sean NOT NULL.
- Ejemplo: campo `email` en tabla `usuarios`.

#### Clave Foránea (Foreign Key — FK)

- Campo cuyos valores son copias de la clave primaria de otra tabla ("tabla padre").
- Define la referencia entre el registro de la tabla "hijo" y el de la tabla "padre".
- Por definición: el valor puede ser **nulo** (relación no obligatoria), o si tiene valor debe existir en la tabla padre.
- Puede haber **múltiples claves foráneas** por tabla.
- Un campo solo puede participar en **una clave foránea**.

---

### 4.4 Integridad Referencial

Mecanismo que **asegura la integridad** de las relaciones definidas por PK y FK:

- Los valores de una PK no se repiten ni son nulos.
- Los valores de una FK deben existir en el campo referenciado de la tabla padre (o ser nulos).
- Si se intenta modificar o eliminar un registro padre que tiene hijos relacionados, se impide la operación para evitar **registros huérfanos**.

---

### 4.5 Índices

Un **índice** es una estructura que almacena una copia de los valores de un campo en un formato optimizado para búsqueda, similar al índice de un libro.

#### ¿Cómo funciona?

El procesador de consultas decide si usa un índice o un escaneo secuencial. Para tablas pequeñas, el escaneo secuencial puede ser más rápido que usar un índice. Cada actualización a la tabla impacta en sus índices, por lo que demasiados índices bajan el rendimiento en operaciones INSERT/UPDATE/DELETE.

#### Tipos de Índices en PostgreSQL

| Tipo                                 | Ideal para                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| **B-Tree**                           | Columnas con valores únicos; permite ordenamiento; mejor para concurrencia. Es el tipo **por defecto**. |
| **GIN** (Generalized Inverted Index) | Columnas con muchos duplicados; documentos JSON, arrays.                                                |
| **GiST** (Generalized Search Tree)   | Datos complejos que no caben en B-Tree: datos geográficos, arrays.                                      |
| **Índice por Expresión**             | Definido sobre una función o expresión (ej: `lower(nombre)`).                                           |
| **Índice Parcial**                   | Definido para un subconjunto de filas; reduce el tamaño y overhead.                                     |

> **Resumen**: B-Tree para valores únicos, GIN para duplicados, GiST para todo lo demás. Solo B-Tree, GIN y GiST soportan índices multicolumna.

---

### 4.6 Diagramas Entidad-Relación (ERD)

Un **ERD** (Entity Relationship Diagram) muestra gráficamente las tablas y las relaciones entre ellas.

#### Notación Crow Foot (Pata de Cuervo)

- El **crow foot** (tres "dedos") representa el lado "muchos" de una relación.
- Se combinan símbolos para indicar: cero, uno o muchos.
  - **Cero**: el registro no tiene que existir en la tabla de destino.
  - **Uno (sin cero)**: debe existir exactamente un registro.
  - **Uno (con cero)**: puede existir o no.
  - **Muchos**: puede existir más de un registro.

---

## 5. SQL — STRUCTURED QUERY LANGUAGE

SQL es el lenguaje estándar para comunicarse con bases de datos relacionales. Sus comandos siguen una estructura casi de "frases en lenguaje natural".

### 5.1 Familias de Comandos SQL

| Familia | Nombre completo              | Comandos principales   | Función                                                         |
| ------- | ---------------------------- | ---------------------- | --------------------------------------------------------------- |
| **DDL** | Data Definition Language     | CREATE, ALTER, DROP    | Crear, modificar o borrar estructuras (tablas, bases, índices). |
| **DML** | Data Manipulation Language   | INSERT, UPDATE, DELETE | Insertar, modificar o borrar datos.                             |
| **DQL** | Data Query Language          | SELECT                 | Consultar datos.                                                |
| **DCL** | Data Control Language        | GRANT, REVOKE          | Control de accesos y permisos.                                  |
| **TCL** | Transaction Control Language | COMMIT, ROLLBACK       | Control de transacciones.                                       |

---

### 5.2 Tipos de Datos en SQL

| Tipo                   | Descripción                                                     | Ejemplo        |
| ---------------------- | --------------------------------------------------------------- | -------------- |
| `INT` / `INTEGER`      | Enteros sin decimales                                           | `50`           |
| `DECIMAL(p,s)`         | Números con decimales exactos. `p`=total dígitos, `s`=decimales | `1999.99`      |
| `FLOAT`                | Decimales aproximados (puede perder precisión)                  | `1.732`        |
| `CHAR(n)`              | Texto de longitud fija (rellena con espacios)                   | `'AB123'`      |
| `VARCHAR(n)`           | Texto de longitud variable (máx. n caracteres)                  | `'Ana Pérez'`  |
| `DATE`                 | Solo fecha (año-mes-día)                                        | `'2025-08-13'` |
| `BOOLEAN`              | Verdadero o falso                                               | `TRUE`         |
| `SMALLINT`             | Entero pequeño                                                  | —              |
| `BIGINT` / `BIGSERIAL` | Entero grande (con o sin autoincremento)                        | —              |
| `TEXT`                 | Texto de longitud ilimitada                                     | —              |
| `TIMESTAMP`            | Fecha y hora                                                    | —              |

---

## 6. RESTRICCIONES SOBRE CAMPOS (CONSTRAINTS)

| Restricción   | Descripción                                                       |
| ------------- | ----------------------------------------------------------------- |
| `NOT NULL`    | El campo es obligatorio; no puede quedar vacío.                   |
| `UNIQUE`      | El valor no puede repetirse entre registros.                      |
| `PRIMARY KEY` | Implica NOT NULL + UNIQUE. Identifica unívocamente cada registro. |
| `FOREIGN KEY` | El valor debe existir en la tabla referenciada (o ser NULL).      |
| `CHECK`       | Validación personalizada sobre el valor del campo.                |
| `DEFAULT`     | Valor por defecto si no se proporciona uno.                       |

---

## 7. TRANSACCIONES

Una **transacción** es una unidad de trabajo lógica compuesta por una o más operaciones sobre la base de datos. La propiedad fundamental es **todo o nada**: se aplican todas las operaciones o ninguna, garantizando la consistencia de los datos ante fallos.

---

# PARTE 2: COMANDOS SQL

---

## DDL — DATA DEFINITION LANGUAGE

### CREATE DATABASE — Crear una base de datos

```sql
-- Sintaxis
CREATE DATABASE <nombre_base>;

-- Ejemplo
CREATE DATABASE tienda;
```

---

### CREATE TABLE — Crear una tabla

```sql
-- Sintaxis básica
CREATE TABLE <nombre_tabla> (
    <columna1> <tipo_dato> <restricciones>,
    <columna2> <tipo_dato> <restricciones>,
    ...
    <restricciones_de_tabla>
);

-- Ejemplo simple
CREATE TABLE empleados (
    id_empleado INT,
    nombre      VARCHAR(50),
    salario     DECIMAL(10,2),
    id_depto    INT
);

-- Ejemplo con PRIMARY KEY simple
CREATE TABLE modelos (
    id_modelo INT PRIMARY KEY,
    nombre    VARCHAR(50),
    tipo      VARCHAR(30)
);

-- Ejemplo con PRIMARY KEY compuesta
CREATE TABLE inscripciones (
    id_alumno INT,
    id_curso  INT,
    fecha     DATE,
    PRIMARY KEY (id_alumno, id_curso)
);

-- Ejemplo con FOREIGN KEY y restricciones
CREATE TABLE versiones (
    id_version INT PRIMARY KEY,
    id_modelo  INT,
    nombre     VARCHAR(50),
    motor      VARCHAR(30),
    precio     DECIMAL(12,2),
    FOREIGN KEY (id_modelo) REFERENCES modelos(id_modelo)
);

-- Ejemplo con múltiples constraints
CREATE TABLE usuarios (
    id      BIGSERIAL PRIMARY KEY,
    nombre  VARCHAR(30) NOT NULL,
    email   VARCHAR(30) NOT NULL UNIQUE,
    edad    SMALLINT CHECK (edad > 0),
    tipo    CHAR DEFAULT ('C')
);

-- Ejemplo con FOREIGN KEY nombrada
CREATE TABLE telefonos (
    id         SERIAL CONSTRAINT tel_pk PRIMARY KEY,
    id_usuario BIGINT REFERENCES usuarios(id),
    telefono_1 VARCHAR(15)
);

-- Ejemplo complejo con CONSTRAINT nombrado a nivel tabla
CREATE TABLE direcciones (
    id         SERIAL,
    id_usuario BIGINT,
    direccion  VARCHAR(50),
    CONSTRAINT dir_pk PRIMARY KEY(id),
    CONSTRAINT usr_fk FOREIGN KEY (id_usuario) REFERENCES usuarios(id)
);
```

---

### DROP TABLE IF EXISTS — Eliminar tabla si existe (útil para limpieza previa)

```sql
-- Se usa CASCADE para eliminar también las dependencias (FK que apuntan a esta tabla)
DROP TABLE IF EXISTS sucursales CASCADE;
DROP TABLE IF EXISTS versiones CASCADE;
DROP TABLE IF EXISTS modelos CASCADE;
```

---

### ALTER TABLE — Modificar estructura de una tabla

```sql
-- Agregar una columna
ALTER TABLE versiones
ADD COLUMN año INT;

ALTER TABLE sucursales
ADD COLUMN telefono VARCHAR(20);

-- Modificar el tipo de dato de una columna
ALTER TABLE modelos
ALTER COLUMN nombre TYPE VARCHAR(100);

-- Renombrar una columna
ALTER TABLE usuarios
RENAME COLUMN description TO comments;

-- Eliminar una columna
ALTER TABLE versiones
DROP COLUMN origen;

-- Agregar restricción NOT NULL a una columna
ALTER TABLE usuarios
ALTER COLUMN comments SET NOT NULL;

-- Eliminar restricción NOT NULL de una columna
ALTER TABLE usuarios
ALTER COLUMN comments DROP NOT NULL;

-- Agregar PRIMARY KEY a tabla existente (solo si no tiene)
ALTER TABLE <tabla>
ADD PRIMARY KEY (<columna>);

-- Agregar FOREIGN KEY a tabla existente
ALTER TABLE inscripciones
ADD FOREIGN KEY (id_curso) REFERENCES cursos(id_curso);
```

---

### DROP TABLE / DROP DATABASE — Eliminar tabla o base de datos

```sql
-- Eliminar una tabla
DROP TABLE <nombre_tabla>;

-- Eliminar una base de datos
DROP DATABASE <nombre_base>;
```

---

### CREATE INDEX — Crear un índice

```sql
-- Sintaxis general (PostgreSQL)
CREATE [UNIQUE] INDEX [CONCURRENTLY] [nombre] ON tabla [USING metodo]
    ( { columna | (expresion) } [ASC | DESC] [NULLS {FIRST | LAST}] )
    [WHERE predicado];

-- Índice B-Tree simple (por defecto)
CREATE INDEX idx_empleados_nombre ON empleados (nombre);

-- Índice único
CREATE UNIQUE INDEX idx_email ON usuarios (email);

-- Índice sobre expresión
CREATE INDEX idx_nombre_lower ON empleados (lower(nombre));

-- Índice parcial
CREATE INDEX state_idx ON customer (state) WHERE state = 'AZ';

-- Mantenimiento de índices (ejecutar después de crear índices con datos)
VACUUM FULL ANALYZE empleados;
```

---

## DML — DATA MANIPULATION LANGUAGE

### INSERT — Insertar datos

```sql
-- Insertar un único registro
INSERT INTO <tabla> (<col1>, <col2>, ...)
VALUES (<val1>, <val2>, ...);

-- Ejemplos
INSERT INTO clientes (id_cliente, nombre, email)
VALUES (1, 'Juan Pérez', 'juan.perez@email.com');

INSERT INTO modelos VALUES (1, 'Yaris', 'hatchback');

-- Insertar múltiples registros
INSERT INTO modelos VALUES
    (1, 'Yaris', 'hatchback'),
    (2, 'Corolla', 'sedan'),
    (3, 'Corolla Cross', 'suv'),
    (4, 'Hilux', 'pickup');

INSERT INTO empleados (id_empleado, nombre, salario, id_departamento) VALUES
    (1, 'Miguel Torres', 55000, 2),
    (2, 'Mariana Díaz',  60000, 2),
    (3, 'Mario Fernández', 48000, 3),
    (6, 'Matías Suárez', NULL, 4);   -- NULL en campo nullable
```

---

### UPDATE — Actualizar datos

```sql
-- Actualizar todos los registros
UPDATE versiones
SET año = 2025;

-- Con condición
UPDATE versiones
SET precio = precio * 1.10
WHERE id_version = 5;

-- Actualizar campo con valor calculado
UPDATE versiones
SET precio = precio * 1.10;   -- aumentar 10% a todos

-- Actualizar un campo de texto con condición
UPDATE versiones
SET motor = 'hibrido'
WHERE nombre = 'XEI 2.0 CVT';

UPDATE sucursales
SET stock = 0
WHERE ciudad = 'Salta';

UPDATE sucursales
SET nombre = 'Toyota Centro'
WHERE nombre = 'Toyota Caballito';

-- Corrección de datos con NULL
UPDATE pelicula
SET director = NULL
WHERE anio_estreno < 1995;
```

---

### DELETE — Borrar datos

```sql
-- Borrar registros con condición
DELETE FROM versiones
WHERE precio < 35000000;

DELETE FROM sucursales
WHERE stock = 0;

DELETE FROM modelos
WHERE tipo = 'hatchback';

-- Borrar todos los registros de una tabla
DELETE FROM <tabla>;
```

---

## DQL — DATA QUERY LANGUAGE

### SELECT básico

```sql
-- Todos los campos de todos los registros
SELECT * FROM empleados;

-- Campos específicos
SELECT nombre, email FROM clientes;

-- Con alias de columna
SELECT nombre, salario * 12 AS salario_anual FROM empleados;

-- Concatenar campos (CONCAT)
SELECT CONCAT(nombre, ' ', apellido) AS nombre_completo FROM actor;

-- Redondear con ROUND
SELECT ROUND(recaudacion::numeric, 2) AS recaudacion_usd FROM pelicula;
```

---

### WHERE — Filtrar registros

```sql
-- Condición simple (igual)
SELECT * FROM clientes WHERE id_cliente = 1;

-- Rango (BETWEEN ... AND ...)
SELECT nombre FROM empleados WHERE salario BETWEEN 50000 AND 60000;

-- Patrón de texto (LIKE)
-- % = cualquier cantidad de caracteres; _ = un solo carácter
SELECT nombre FROM empleados WHERE nombre LIKE 'M%';          -- empieza con M
SELECT * FROM pelicula WHERE titulo LIKE '%Max%';             -- contiene "Max"

-- Lista de valores (IN / NOT IN)
SELECT nombre FROM empleados WHERE id_departamento IN (2, 3);
SELECT * FROM pelicula WHERE anio_estreno NOT IN (2006, 2010, 2015);

-- Valores nulos
SELECT * FROM productos WHERE precio IS NULL;
SELECT nombre, salario FROM empleados WHERE salario IS NOT NULL;

-- Comparaciones
SELECT * FROM versiones WHERE precio > 50000000;
SELECT * FROM pelicula WHERE anio_estreno <> 2016;   -- distinto de

-- Condiciones compuestas (AND / OR)
SELECT * FROM actor
WHERE anio_nacimiento = 1974 AND pais_nacimiento = 5;

SELECT * FROM pelicula
WHERE (anio_estreno > 2010 AND anio_estreno < 2016) OR recaudacion < 100;
```

---

### ORDER BY — Ordenar resultados

```sql
-- Orden ascendente (por defecto)
SELECT nombre, salario FROM empleados ORDER BY salario;

-- Orden descendente
SELECT nombre, salario FROM empleados ORDER BY salario DESC;

-- Múltiples criterios
SELECT nombre, salario FROM empleados ORDER BY salario DESC, nombre ASC;

-- Por un alias
SELECT nombre, salario * 12 AS salario_anual FROM empleados
ORDER BY salario_anual DESC;

-- Por una expresión (longitud del nombre)
SELECT nombre FROM empleados ORDER BY LENGTH(nombre) DESC;

-- NULL al final (primero con valor, luego NULL)
SELECT nombre, salario FROM empleados ORDER BY salario IS NULL, salario DESC;

-- Orden personalizado con CASE WHEN
SELECT nombre, id_departamento FROM empleados
ORDER BY CASE WHEN id_departamento = 3 THEN 0 ELSE 1 END, nombre ASC;

-- Orden aleatorio
SELECT nombre FROM empleados ORDER BY RANDOM();

-- Ordenar por columna que no está en el SELECT
SELECT nombre FROM empleados ORDER BY salario DESC;
```

---

### LIMIT / OFFSET — Paginar resultados

```sql
-- Mostrar solo los 3 primeros resultados
SELECT nombre, salario FROM empleados
WHERE salario IS NOT NULL
ORDER BY salario DESC
LIMIT 3;

-- Paginación: saltear 5 y mostrar los siguientes 10
SELECT id_empleado, nombre, salario FROM empleados
ORDER BY salario DESC
LIMIT 10 OFFSET 5;

-- El director más joven (1 solo resultado)
SELECT nombre, apellido FROM director
ORDER BY anio_nacimiento DESC
LIMIT 1;
```

---

### DISTINCT — Eliminar duplicados

```sql
-- Valores únicos de una columna
SELECT DISTINCT id_categoria FROM productos;

-- Combinación de columnas sin repetir
SELECT DISTINCT id_departamento, nombre FROM empleados;

-- Contar valores distintos
SELECT COUNT(DISTINCT id_categoria) AS total_categorias FROM productos;
SELECT COUNT(DISTINCT director) AS total_directores FROM pelicula WHERE director IS NOT NULL;
```

---

### Funciones de Agregación

Las funciones de agregación operan sobre un conjunto de valores y devuelven un único resultado.

| Función      | Descripción                              | Ejemplo                                 |
| ------------ | ---------------------------------------- | --------------------------------------- |
| `COUNT(*)`   | Cuenta todas las filas                   | `SELECT COUNT(*) FROM pedidos;`         |
| `COUNT(col)` | Cuenta filas donde col NO es NULL        | `SELECT COUNT(salario) FROM empleados;` |
| `SUM(col)`   | Suma los valores de una columna numérica | `SELECT SUM(monto) FROM pedidos;`       |
| `AVG(col)`   | Promedio de los valores                  | `SELECT AVG(salario) FROM empleados;`   |
| `MIN(col)`   | Valor mínimo                             | `SELECT MIN(salario) FROM empleados;`   |
| `MAX(col)`   | Valor máximo                             | `SELECT MAX(salario) FROM empleados;`   |

```sql
-- Ejemplo combinado
SELECT
    COUNT(*) AS total_pedidos,
    SUM(monto) AS total_vendido,
    AVG(monto) AS promedio,
    MIN(monto) AS pedido_mas_barato,
    MAX(monto) AS pedido_mas_caro
FROM pedidos;

-- Con condición
SELECT AVG(salario) AS promedio_salario FROM empleados WHERE id_departamento = 2;
SELECT MAX(salario) AS salario_maximo FROM empleados WHERE salario > 50000;
SELECT MIN(salario) AS salario_minimo FROM empleados WHERE id_departamento = 3;
SELECT COUNT(*) AS cantidad_empleados FROM empleados WHERE id_departamento = 1;
SELECT COUNT(salario) AS empleados_con_salario_alto FROM empleados WHERE salario > 55000;
```

---

### GROUP BY — Agrupar registros

`GROUP BY` agrupa las filas que tienen los mismos valores en la(s) columna(s) indicada(s), permitiendo aplicar funciones de agregación por grupo.

```sql
-- Contar empleados por departamento
SELECT id_departamento, COUNT(*) AS cantidad
FROM empleados
GROUP BY id_departamento;

-- Precio promedio por categoría
SELECT id_categoria, AVG(precio) AS promedio
FROM productos
GROUP BY id_categoria;

-- Suma, mínimo y máximo por categoría
SELECT id_categoria, SUM(precio), MIN(precio), MAX(precio)
FROM productos
GROUP BY id_categoria;

-- Cuántos productos tienen precio cargado por categoría
-- (COUNT(col) ignora NULLs)
SELECT id_categoria, COUNT(precio) AS con_precio
FROM productos
GROUP BY id_categoria;

-- Número de películas por director
SELECT d.nombre, d.apellido, COUNT(p.id) AS total_peliculas
FROM director d
LEFT JOIN pelicula p ON d.id = p.director
GROUP BY d.id, d.nombre, d.apellido
ORDER BY total_peliculas DESC;
```

---

### HAVING — Filtrar grupos

`HAVING` es como un `WHERE` pero aplicado **después** de agrupar (actúa sobre los grupos, no sobre las filas individuales).

```sql
-- Solo categorías con precio promedio mayor a 1500
SELECT id_categoria, AVG(precio) AS promedio
FROM productos
GROUP BY id_categoria
HAVING AVG(precio) > 1500;

-- Solo categorías con 3 o más productos
SELECT id_categoria, COUNT(*) AS cantidad
FROM productos
GROUP BY id_categoria
HAVING COUNT(*) >= 3;

-- Directores que estrenaron menos de 5 películas
SELECT d.nombre, d.apellido, COUNT(p.id) AS total_peliculas
FROM director d
LEFT JOIN pelicula p ON d.id = p.director
GROUP BY d.id, d.nombre, d.apellido
HAVING COUNT(p.id) < 5;

-- Categorías con promedio de recaudación > AR$ 500000
SELECT c.nombre AS categoria,
       ROUND(AVG(p.recaudacion * 1400)::numeric, 2) AS promedio_ars
FROM pelicula p
JOIN categoria c ON p.categoria = c.id
GROUP BY c.id, c.nombre
HAVING AVG(p.recaudacion * 1400) > 500000;
```

---

### JOINs — Consultas Multitabla

Los JOINs combinan datos de dos o más tablas a través de un campo en común.

#### INNER JOIN (o simplemente JOIN)

Devuelve solo los registros que tienen correspondencia en **ambas** tablas.

```sql
-- Forma larga
SELECT empleados.nombre, departamentos.nombre_departamento
FROM empleados
INNER JOIN departamentos
ON empleados.id_departamento = departamentos.id_departamento;

-- Con alias (forma abreviada equivalente)
SELECT e.nombre, d.nombre_departamento
FROM empleados e
JOIN departamentos d ON e.id_departamento = d.id_departamento;

-- Join de 3 tablas
SELECT p.nombre, c.nombre_categoria, s.nombre
FROM productos p
JOIN categorias c ON p.id_categoria = c.id_categoria
JOIN sucursales s ON c.id_sucursal = s.id_sucursal;

-- Nombre del modelo y versión (caso Toyota)
SELECT m.nombre AS modelo, v.nombre AS version
FROM modelos m
JOIN versiones v ON m.id_modelo = v.id_modelo;
```

#### LEFT JOIN

Devuelve **todas** las filas de la tabla izquierda y las coincidencias de la derecha. Si no hay coincidencia, pone NULL en los campos de la derecha.

```sql
-- Todos los productos, con o sin categoría
SELECT p.nombre, c.nombre_categoria
FROM productos p
LEFT JOIN categorias c ON p.id_categoria = c.id_categoria;

-- Directores con o sin películas
SELECT d.nombre, d.apellido, p.titulo, p.anio_estreno
FROM director d
LEFT JOIN pelicula p ON d.id = p.director;
```

#### RIGHT JOIN

Devuelve **todas** las filas de la tabla derecha y las coincidencias de la izquierda.

```sql
-- Todas las categorías, con o sin productos
SELECT p.nombre, c.nombre_categoria
FROM productos p
RIGHT JOIN categorias c ON p.id_categoria = c.id_categoria;
```

#### FULL OUTER JOIN

Devuelve **todas** las filas de ambas tablas, con NULL donde no hay coincidencia.

```sql
SELECT p.nombre, c.nombre_categoria
FROM productos p
FULL OUTER JOIN categorias c ON p.id_categoria = c.id_categoria;
```

#### Resumen visual de JOINs

| JOIN            | Filas devueltas                                                      |
| --------------- | -------------------------------------------------------------------- |
| INNER JOIN      | Solo registros con coincidencia en ambas tablas                      |
| LEFT JOIN       | Todos de la izquierda + coincidencias de la derecha (NULL si no hay) |
| RIGHT JOIN      | Todos de la derecha + coincidencias de la izquierda (NULL si no hay) |
| FULL OUTER JOIN | Todos de ambas tablas (NULL donde no hay coincidencia)               |

---

### UNION — Combinar resultados de múltiples SELECT

```sql
-- Actores y directores nacidos en 1970, indicando tipo
SELECT nombre, apellido, anio_nacimiento, 'Actor' AS tipo
FROM actor
WHERE anio_nacimiento = 1970
UNION
SELECT nombre, apellido, anio_nacimiento, 'Director' AS tipo
FROM director
WHERE anio_nacimiento = 1970;
```

> `UNION` elimina duplicados por defecto. Usar `UNION ALL` para conservarlos.

---

### Subconsultas (Subqueries)

Una subconsulta es un `SELECT` anidado dentro de otro.

```sql
-- Películas con recaudación superior al promedio de 2018
SELECT *
FROM pelicula
WHERE recaudacion > (
    SELECT AVG(recaudacion)
    FROM pelicula
    WHERE anio_estreno = 2018
);

-- Directores que no estrenaron ninguna película
SELECT nombre, apellido
FROM director
WHERE id NOT IN (
    SELECT DISTINCT director
    FROM pelicula
    WHERE director IS NOT NULL
);

-- Directores que no estrenaron en 2015 ni 2020
SELECT nombre, apellido
FROM director
WHERE id NOT IN (
    SELECT DISTINCT director
    FROM pelicula
    WHERE anio_estreno IN (2015, 2020)
);

-- Director + película más taquillera de cada director (correlacionada)
SELECT d.nombre, d.apellido, p.titulo, p.recaudacion
FROM director d
JOIN pelicula p ON d.id = p.director
WHERE p.recaudacion = (
    SELECT MAX(p2.recaudacion)
    FROM pelicula p2
    WHERE p2.director = d.id
);
```

---

## Ejemplo Integral — Caso Películas (clase 6)

### Creación de tablas con PK y FK

```sql
-- Limpieza previa
DROP TABLE IF EXISTS pais CASCADE;
DROP TABLE IF EXISTS director CASCADE;
DROP TABLE IF EXISTS actor CASCADE;
DROP TABLE IF EXISTS categoria CASCADE;
DROP TABLE IF EXISTS actores_x_pelicula CASCADE;
DROP TABLE IF EXISTS pelicula CASCADE;

CREATE TABLE pais (
    id      INT PRIMARY KEY,
    nombre  VARCHAR(30)
);

CREATE TABLE director (
    id               INT PRIMARY KEY,
    nombre           VARCHAR(50),
    apellido         VARCHAR(50),
    pais_nacimiento  INT,
    anio_nacimiento  INT,
    FOREIGN KEY (pais_nacimiento) REFERENCES pais(id)
);

CREATE TABLE actor (
    id               INT PRIMARY KEY,
    nombre           VARCHAR(50),
    apellido         VARCHAR(50),
    pais_nacimiento  INT,
    anio_nacimiento  INT,
    FOREIGN KEY (pais_nacimiento) REFERENCES pais(id)
);

CREATE TABLE categoria (
    id      INT PRIMARY KEY,
    nombre  VARCHAR(30)
);

CREATE TABLE pelicula (
    id           INT PRIMARY KEY,
    titulo       VARCHAR(50),
    sinopsis     VARCHAR,
    categoria    INT,
    director     INT,
    anio_estreno INT,
    recaudacion  FLOAT,
    FOREIGN KEY (categoria) REFERENCES categoria(id),
    FOREIGN KEY (director)  REFERENCES director(id)
);

CREATE TABLE actores_x_pelicula (
    id_actor    INT,
    id_pelicula INT,
    FOREIGN KEY (id_actor)    REFERENCES actor(id),
    FOREIGN KEY (id_pelicula) REFERENCES pelicula(id)
);
```

### Ejemplo Caso Toyota — Tablas con Relaciones

```sql
CREATE TABLE modelos (
    id_modelo INT PRIMARY KEY,
    nombre    VARCHAR(50),
    tipo      VARCHAR(30)
);

CREATE TABLE versiones (
    id_version INT PRIMARY KEY,
    id_modelo  INT,
    nombre     VARCHAR(50),
    motor      VARCHAR(30),
    precio     DECIMAL(12,2),
    FOREIGN KEY (id_modelo) REFERENCES modelos(id_modelo)
);

CREATE TABLE sucursales (
    id_sucursal INT PRIMARY KEY,
    nombre      VARCHAR(50),
    ciudad      VARCHAR(50),
    id_version  INT,
    stock       INT,
    FOREIGN KEY (id_version) REFERENCES versiones(id_version)
);
```

---

## Errores Comunes y sus Causas (Integridad Referencial)

```sql
-- ERROR: PK NULL → viola NOT NULL de la clave primaria
INSERT INTO modelos VALUES (NULL, 'Modelo X', 'sedan');

-- ERROR: PK duplicada → viola unicidad de la clave primaria
INSERT INTO modelos VALUES (1, 'Modelo duplicado', 'suv');

-- ERROR: FK inexistente → viola integridad referencial (id_modelo = 999 no existe)
INSERT INTO versiones VALUES (99, 999, 'Versión inválida', 'nafta', 1000000);

-- ERROR: FK inexistente en sucursales → id_version = 999 no existe en versiones
INSERT INTO sucursales VALUES (99, 'Sucursal Fantasma', 'CABA', 999, 10);

-- ERROR: Eliminar padre con hijos → id_modelo = 1 tiene versiones asociadas
DELETE FROM modelos WHERE id_modelo = 1;
```

---

## Consultas Avanzadas de Referencia (Caso Películas)

```sql
-- Nombre completo del elenco y nombre de películas, ordenado
SELECT CONCAT(a.nombre, ' ', a.apellido) AS nombre_completo, p.titulo AS pelicula
FROM actores_x_pelicula axp
JOIN actor a ON axp.id_actor = a.id
JOIN pelicula p ON axp.id_pelicula = p.id
ORDER BY p.titulo ASC, a.nombre ASC;

-- Nombre completo + nacionalidad + película del director con id 1
SELECT CONCAT(a.nombre, ' ', a.apellido) AS nombre_completo,
       pa.nombre AS pais,
       p.titulo AS pelicula
FROM actores_x_pelicula axp
JOIN actor a ON axp.id_actor = a.id
JOIN pelicula p ON axp.id_pelicula = p.id
JOIN director d ON p.director = d.id
JOIN pais pa ON a.pais_nacimiento = pa.id
WHERE d.id = 1
ORDER BY p.titulo ASC, a.nombre ASC;

-- Actores nacidos entre 1970-1990 con o sin película estrenada en 2020
SELECT DISTINCT CONCAT(a.nombre, ' ', a.apellido) AS nombre_completo,
       a.anio_nacimiento
FROM actor a
LEFT JOIN actores_x_pelicula axp ON a.id = axp.id_actor
LEFT JOIN pelicula p ON axp.id_pelicula = p.id AND p.anio_estreno = 2020
WHERE a.anio_nacimiento BETWEEN 1970 AND 1990
ORDER BY nombre_completo;

-- Ciudad, modelo, versión y stock (3 tablas)
SELECT s.ciudad, m.nombre AS modelo, v.nombre AS version, s.stock
FROM sucursales s
JOIN versiones v ON s.id_version = v.id_version
JOIN modelos m ON v.id_modelo = m.id_modelo;
```

---

_Fin del documento. Material cubierto: Clases 1 a 6 — Base de Datos I._
