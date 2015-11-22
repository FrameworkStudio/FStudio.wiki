Antes de empezar con **FStudio**, deberías conocer algunos conceptos básicos.

## PHP
**FStudio** está programado en [PHP] y está pensado para desarrollar aplicaciones web con ese mismo lenguaje de programación. Por tanto, es obligatorio disponer de unos buenos conocimientos de PHP y de programación orientada a objetos para sacar el máximo partido al framework. La versión mínima de PHP requerida para ejecutar **FStudio** es PHP 5.5.

[PHP]: <http://www.php.net/>

## Programación Orientada a Objetos (POO - OOP)
La programación orientada a objetos (OOP, por sus siglas en inglés Object-oriented programming) no va a ser explicada en este capítulo, de echo si usted está leyendo esto es porque ya viene haciendo un trabajo con POO. Como **FStudio** hace un uso continuo de los mecanismos orientados a objetos disponibles en PHP 5, es un requisito obligatorio el conocer la POO antes de aprender **FStudio**.

En la Wikipedia se explica la POO de la siguiente manera:

> La idea de la programación orientada a objetos es que una aplicación se puede considerar como una colección de unidades individuales, llamadas objetos, que interactúan entre sí. Los programas tradicionales pueden considerarse como una colección de funciones o como una lista de instrucciones de programación.

PHP 5 incluye los conceptos de clase, objeto, método, herencia y muchos otros propios de la programación orientada a objetos. Aquellos que no estén familiarizados con estos conceptos, deberían consultar la documentación oficial de PHP disponible en http://www.php.net/manual/es/language.oop5.basic.php.

## Métodos mágicos
Uno de los puntos fuertes de los objetos de PHP es la utilización de los "***métodos mágicos***". Este tipo de métodos permiten redefinir el comportamiento de las clases sin modificar el código externo. Con estos métodos es posible que la sintaxis de PHP sea más concisa y más fácil de extender. Además, estos métodos son fáciles de reconocer ya que sus nombres siempre empiezan con dos guiones bajos seguidos ( __ ).

Por ejemplo, al mostrar un objeto, PHP busca de forma implícita un método llamado ***__toString()*** en ese objeto y que permite comprobar si se ha creado una visualización personalizada para ese objeto:

```php
<?php

$miObjeto = new miClase();
echo $miObjeto;
 
// Se busca el método mágico __toString()
echo $miObjeto;
```

**FStudio** utiliza los métodos mágicos de PHP, por lo que deberías conocer su funcionamiento. La documentación oficial de PHP también explica los métodos mágicos (http://www.php.net/manual/es/language.oop5.magic.php).

## El espacio de nombre (namespace)
De igual manera que con los **métodos mágicos**, **FStudio** hace uso intensivo de los **namespace** para dar orden y claridad a las clases escritas en el **CORE** del framework.

```php
<?php

// Separación del espacio de nombre
namespace usuario;

// Declaración de clase en espacio de nombre
class dato {
  public $nombre = 'Juan Perez';
}

// Uso del espacio de nombre
use usuario\dato;

$datoUsuario = new dato();
echo $datoUsuario->nombre;
```
**FStudio** utiliza los **namespace** de PHP, por lo que deberías conocer su funcionamiento. La documentación oficial de PHP también explica los **namespace** (http://php.net/manual/es/language.namespaces.basics.php).

## Mapeo de Objetos a Bases de datos (ORM)
Las bases de datos siguen una estructura relacional, mientras que PHP y **FStudio** son orientados a objetos. Por este motivo, para acceder a la base de datos como si fuera orientada a objetos, es necesario una interfaz que traduzca la lógica de los objetos a la lógica relacional. Esta interfaz se denomina "mapeo de objetos a bases de datos" (**ORM**, de sus siglas en inglés "object-relational mapping").

Un **ORM** consiste en una serie de objetos que permiten acceder a los datos y que contienen en su interior cierta lógica de negocio.

Una de las ventajas de utilizar estas capas de abstracción de objetos/relacional es que evita utilizar una sintaxis específica de un sistema de bases de datos concreto. Esta capa transforma automáticamente las llamadas a los objetos en consultas SQL optimizadas para el sistema gestor de bases de datos que se está utilizando en cada momento.

> Lamentablemente **FStudio** solo usa y aplica el concepto básico de **ORM** ya que este destruye la capidad de nuestros aprendices de aplicar sentencias SQL creadas por ellos mismos y una de las ideas principales es que se pueda practicar SQL también en los proyectos formativos.

Este es un claro ejemplo de un método escrito en una clase que representa una tabla en **FStudio**

```php
<?php

use FStudio\model\base\bitacoraBaseTable;

class bitacoraTable extends bitacoraBaseTable {

  public function getAll() {
    $conn = $this->getConnection($this->config);
    $sql = 'SELECT id, accion, usuario_id, observacion, tabla, registro, created_at FROM bitacora ORDER BY created_at ASC';
    $answer = $conn->prepare($sql);
    $answer->execute();
    return ($answer->rowCount() > 0) ? $answer->fetchAll(PDO::FETCH_OBJ) : false;
  }
}
```

Como podrás notar es indispensable que nuestros aprendices escriban las sentencias SQL y luego estas ser devuelta en un objetos de PHP tipo stdClass ([¿Qué es stdClass?]).

Como podrás notar **FStudio** no tiene un **ORM** propiamente programado, pero eso no quiere decir que no pueda hacer uso de los ORM libres y más populares como pueden ser [Doctrine] o [Propel] por medio de librería directa o por medio de un plugin previamente desarrollado.

[¿Qué es stdClass?]: <http://stackoverflow.com/questions/931407/what-is-stdclass-in-php>
[Doctrine]: <http://www.doctrine-project.org/>
[Propel]: <http://www.propelorm.org/>