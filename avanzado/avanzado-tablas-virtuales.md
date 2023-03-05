# Tablas virtuales

Las tablas virtuales en SQL son objetos que no existen físicamente en la base de datos, sino que se generan temporalmente como resultado de una consulta SQL. En otras palabras, una tabla virtual es una vista lógica de los datos almacenados en una o más tablas físicas.

Estas tablas virtuales se crean utilizando una sentencia SELECT en SQL. En lugar de almacenar los resultados de la consulta en una tabla física, se genera una tabla virtual en tiempo real basada en los resultados de la consulta. Aunque no existen físicamente en la base de datos, las tablas virtuales se comportan como cualquier otra tabla en términos de su uso en consultas SQL.

Una de las ventajas de las tablas virtuales es que permiten a los usuarios crear vistas personalizadas de los datos que se ajusten a sus necesidades específicas sin tener que crear tablas físicas adicionales. Además, las tablas virtuales también pueden utilizarse para simplificar consultas complejas que involucren múltiples tablas físicas.

Es importante tener en cuenta que las tablas virtuales no se pueden modificar directamente. Si se necesita realizar una modificación en la tabla, es necesario modificar la tabla física subyacente y actualizar la consulta que genera la tabla virtual.

En resumen, las tablas virtuales en SQL son vistas lógicas de los datos almacenados en una o más tablas físicas que se crean temporalmente como resultado de una consulta SQL. Son una herramienta útil para simplificar consultas complejas y permitir a los usuarios crear vistas personalizadas de los datos sin la necesidad de crear tablas físicas adicionales.

## vistas en SQL

Las vistas son tablas virtuales que se crean a partir de una consulta y son muy útiles para simplificar las consultas y para restringir el acceso a los datos. Las vistas utilizan datos almacenados en otras tablas, pero no almacenan datos por sí mismas.

> 💡 *Las vistas actúan como una interfaz que provee acceso a los datos existentes en una tabla.*

## Crear tablas virtuales

### Ventajas

**Simplifican el acceso a los datos.** Las vistas permiten a los usuarios acceder a los datos de una tabla sin tener que conocer la estructura de la tabla. Pueden usarse tablas virtuales para simplificar como los usuarios consultan y acceden a la base de datos.

**Simplificar consultas complejas** que involucren múltiples tablas físicas. En lugar de tener que escribir una consulta larga y compleja que involucre varias tablas, se puede crear una tabla virtual que incluya sólo los datos necesarios para la consulta. Esto hace que sea más fácil de entender y mantener las consultas.

Las tablas virtuales permiten a los usuarios crear **vistas personalizadas** de los datos que se ajusten a sus necesidades específicas sin tener que crear tablas físicas adicionales. Esto puede ser útil cuando se necesita acceder a datos específicos de una tabla pero no se necesita toda la tabla en sí.

Las tablas virtuales **no ocupan espacio en disco** porque no existen físicamente en la base de datos. En lugar de almacenar los resultados de una consulta en una tabla física, se genera una tabla virtual en tiempo real basada en los resultados de la consulta.

**Mejoran el rendimiento** de las consultas al permitir al motor de la base de datos optimizar la consulta para recuperar sólo los datos necesarios. En lugar de tener que acceder a múltiples tablas físicas para obtener los datos necesarios para la consulta, el motor de la base de datos puede utilizar la tabla virtual para acceder sólo a los datos necesarios.

> Las tablas virtuales son una herramienta útil para simplificar consultas complejas, permitir vistas personalizadas de los datos, ahorrar espacio en disco y mejorar el rendimiento de las consultas en una base de datos SQL.

## Manipulación de datos en la tabla base

Las tablas virtuales se pueden utilizar para manipular, filtrar y actualizar datos en la tabla base.

