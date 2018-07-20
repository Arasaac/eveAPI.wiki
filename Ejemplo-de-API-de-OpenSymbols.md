Si se va a la web de [OpenSymbols][1] se puede encontrar un comentario donde habla de una **API no-documentada**. En el [enlace a la API][2] se muestra el resultado devuelto por la búsqueda de la palabra `mask`, cuyo primer item sería éste:

```json
[{
	"id": 6056,
	"name": "mask",
	"license": "CC BY-NC-SA",
	"license_url": "http://creativecommons.org/licenses/by-nc-sa/3.0/",
	"author": "Sergio Palao",
	"author_url": "http://www.catedu.es/arasaac/condiciones_uso.php",
	"source_url": null,
	"repo_key": "arasaac",
	"extension": "png",
	"image_url": "https://s3.amazonaws.com/opensymbols/libraries/arasaac/mask.png",
	"search_string": "mask -",
	"_href": "/api/v1/symbols/arasaac/mask?id=6056",
	"details_url": "/symbols/arasaac/mask?id=6056",
	"relevance": 4.3174906,
	"repo_index": 2
},
```

Es un buen esquema para empezar.

[1]: https://www.opensymbols.org/ "OpenSymbols"
[2]: https://www.opensymbols.org/api/v1/symbols/search?q=mask