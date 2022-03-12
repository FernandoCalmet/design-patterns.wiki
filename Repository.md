[![Github][github-shield]][github-url]
[![Kofi][kofi-shield]][kofi-url]
[![LinkedIn][linkedin-shield]][linkedin-url]
[![Khanakat][khanakat-shield]][khanakat-url]

En medio entre el dominio y las capas de mapeo de datos utilizando una interfaz similar a una colección para acceder a los objetos del dominio.

Para una descripción completa ver P de [EAA](https://martinfowler.com/books/eaa.html) página 322.

![imagen01](https://github.com/FernandoCalmet/Design-Patterns/blob/master/.github/img/repository/img01.gif)

Un sistema con un modelo de dominio complejo a menudo se beneficia de una capa, como la proporcionada por Data Mapper (165), que aísla los objetos de dominio de los detalles del código de acceso a la base de datos. En tales sistemas, puede valer la pena construir otra capa de abstracción sobre la capa de mapeo donde se concentra el código de construcción de consultas. Esto se vuelve más importante cuando hay una gran cantidad de clases de dominio o muchas consultas. En estos casos en particular, agregar esta capa ayuda a minimizar la lógica de consulta duplicada.

Un Repositorio media entre el dominio y las capas de mapeo de datos, actuando como una colección de objetos de dominio en memoria. Los objetos del cliente construyen especificaciones de consulta de forma declarativa y las envían al Repositorio para su satisfacción. Los objetos se pueden agregar y eliminar del Repositorio, como se puede hacer con una simple colección de objetos, y el código de mapeo encapsulado por el Repositorio llevará a cabo las operaciones apropiadas entre bastidores. Conceptualmente, un Repositorio encapsula el conjunto de objetos persistentes en un almacén de datos y las operaciones realizadas sobre ellos, proporcionando una vista más orientada a objetos de la capa de persistencia. El repositorio también respalda el objetivo de lograr una separación clara y una dependencia unidireccional entre el dominio y las capas de mapeo de datos.

También puede encontrar una buena descripción de este patrón en Diseño impulsado por dominio .

<!--- reference style links --->
[github-shield]: https://img.shields.io/badge/-@fernandocalmet-%23181717?style=flat-square&logo=github
[github-url]: https://github.com/fernandocalmet
[kofi-shield]: https://img.shields.io/badge/-@fernandocalmet-%231DA1F2?style=flat-square&logo=kofi&logoColor=ff5f5f
[kofi-url]: https://ko-fi.com/fernandocalmet
[linkedin-shield]: https://img.shields.io/badge/-fernandocalmet-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/fernandocalmet
[linkedin-url]: https://www.linkedin.com/in/fernandocalmet
[khanakat-shield]: https://img.shields.io/badge/khanakat.com-brightgreen?style=flat-square
[khanakat-url]: https://khanakat.com