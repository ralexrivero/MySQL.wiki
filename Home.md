# SQL

## introducción

En este curso aprenderemos a utilizar SQL para poder realizar consultas a bases de datos relacionales.
El material del curso está divido en 3 partes: El material teórico desarrollado en la wiki, el material práctico junto con los laboratorios y proyectos prácticos y las clases en vivo.

## Objetivos

El objetivo del curso es conocer los fundamentos de las bases de datos relacionales y aprender a utilizar SQl para realizar consultas a bases de datos relacionales. Familiarizarse con el uso de herramientas de administración de bases de datos como MySQL y PostgreSQL mediante la linea de comandos y el uso de interfaces gráficas.

## Docker container

💡 El curso se desarrollará en un contenedor de `docker`, para ello se debe instalar `docker` en el equipo y ejecutar los siguientes comandos para crear un contenedor con la imagen de `MySQL`.

- `docker pull mysql:latest`
- `docker run -d -it --rm -v /path/to/files:/code --name mysql -e MYSQL_ROOT_PASSWORD=secret mysql:latest`
- `docker exec -it mysql bash`

- acceder a `mysql`

```bash
mysql -u root -p
```

- ingresar contraseña

- ejecutar archivo `sql` desde la linea de comandos

```bash
mysql -u root -p < /code/MySQL/mysql/01-create_college.sql
```

- ejecutar archivo `sql` desde `mysql`

```sql
source /code/MySQL/mysql/01-create_college.sql;
```

## Contenido

### SQL básico

[[SQL básico | basico-intro]]

### SQL avanzado

[[SQL avanzado | avanzado-intro]]


<!--
SQL - Structured Query Language

## REFERENCES

- W3Schools - SQL Tutorial - https://www.w3schools.com/sql/default.asp
- Javatpoint - SQL Tutorial - https://www.javatpoint.com/sql-tutorial
- Tutorialspoint - SQL Tutorial - https://www.tutorialspoint.com/sql/index.htm
- SQLZoo - SQL Tutorial - https://sqlzoo.net/wiki/SQL_Tutorial
- SQLBolt - SQL Tutorial - https://sqlbolt.com/
- SQLCourse - SQL Tutorial - https://www.sqlcourse.com/
- SQLShack - SQL Tutorial - https://www.sqlshack.com/
- SQLCourse - SQL Tutorial - https://www.sqlcourse.com/

- Pl/sql Tutorial - https://www.tutorialspoint.com/plsql/index.htm
- Oracle PL/SQL Tutorial - https://www.tutorialspoint.com/oracle/oracle_plsql.htm
- JavaPoint - PL/SQL Tutorial - https://www.javatpoint.com/plsql-tutorial
- W3Schools - PL/SQL Tutorial - https://www.w3schools.com/sql/sql_plsql.asp

### SCHEMAS

- [Prisma](https://www.prisma.io/dataguide/intro/intro-to-schemas)
- [Lucidchart](https://www.lucidchart.com/pages/database-diagram/database-schema)
- [Educative](https://www.educative.io/blog/what-are-database-schemas-examples)
- [IBM](https://www.ibm.com/topics/database-schema)

### ER-D

- [Opentextbc1](https://opentextbc.ca/dbdesign01/chapter/chapter-8-entity-relationship-model/)
- [IBM](https://www.ibm.com/docs/en/ida/9.1.1?topic=entities-primary-foreign-keys)
- [Scaler](https://www.scaler.com/topics/dbms/relational-model-in-dbms/)
- [Oracle](https://www.oracle.com/database/what-is-a-relational-database/)

### Normalization and anomalies

- [Database Design – 2nd Edition](https://opentextbc.ca/dbdesign01/chapter/chapter-12-normalization/)
- [Database Normalization](https://www.databasestar.com/database-normalization/)
- [Anomalies](https://www.bbc.co.uk/bitesize/guides/zc93tv4/revision/2)
-->