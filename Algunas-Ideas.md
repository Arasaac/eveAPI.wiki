#Nueva API para ARASAAC

El objeto de esta API es buscar un mecanismo propio para realizar las búsquedas en el repositorio de contenidos de ARASAAC compuesto de pictogramas, locuciones y vídeos *LSE* (*Lenguaje de Signos en Español*).

Algunos apuntes a tener en cuenta para la nueva API

- Elegir el **tipo de licencia** *Open Source* que va a tener el código de este repositorio
- La nueva API debería tener **compatibilidad** con [otras APIs][1] en busca de una estandarización común. Las mismas aplicaciones podrían usar distintos repositorios.
- La vieja API es usada por aplicaciones de todo el mundo. Al principio, se debe mantener la **compatibilidad**; más adelante se debería contactar con estos *usuarios registrados* para que actualicen sus aplicativos.
- Hay clientes que **no usan API** alguna. No existe un control sobre qué uso se está dando a estos contenidos. Se pueden clasificar como:
  - Los que tienen **copiada una parte** del repositorio en otro sitio: por ejemplo, [OpenSymbols][1] tiene copiado parte de los pictogramas de AraSAAC en inglés.
  - Las aplicaciones que **descargan todas o parte** de las [colecciones de pictogramas][2] disponibles.

Debido a que el contenido del repositorio está sujeto a distintos **derechos de autor**, el uso de parte de los contenidos podría estar restringido únicamente a **usuarios autorizados**.

En la [[barra lateral|_Sidebar]] he añadido algunas **URLs útiles**.

Añadidos:
- [[Aplicaciones registradas en la vieja API|Aplicaciones-registradas]]
- [[Ejemplo de la API de AraSAAC|Ejemplo-de-API-de-AraSAAC]]
- [[Ejemplo de la API de Opensymbols|Ejemplo-de-API-de-OpenSymbols]]

[1]: https://www.opensymbols.org "OpenSymbols"
[2]: http://arasaac.org/descargas.php "Página de descargas en AraSAAC"