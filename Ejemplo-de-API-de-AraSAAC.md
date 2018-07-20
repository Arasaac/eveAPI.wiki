La web de AraSAAC está usando una API de la que no se tiene mucha documentación.

Ejemplo de la búsqueda de la palabra `castillo`:

```json
[{
	"symbols": [{
		"imagePNGURL": "http://arasaac.org/repositorio/originales/25411.png",
		"name": "castillo",
		"wordTYPE": "2",
		"CreationDate": "2011-08-16 12:36:01",
		"ModificationDate": "2011-08-16 12:36:01",
		"soundMP3URL": "http://arasaac.org/repositorio/locuciones/0/3621.mp3",
		"thumbnailURL": "http://arasaac.org/classes/img/thumbnail.php?i=c2l6ZT01MCZydXRhPS4uLy4uL3JlcG9zaXRvcmlvL29yaWdpbmFsZXMvMjU0MTEucG5n" 
		}, {
		"imagePNGURL": "http://arasaac.org/repositorio/originales/5950.png",
		"name": "castillo",
		"wordTYPE": "2",
		"CreationDate": "2008-10-27 12:42:40",
		"ModificationDate": "2008-10-27 12:42:40",
		"soundMP3URL": "http://arasaac.org/repositorio/locuciones/0/3621.mp3",
		"thumbnailURL": "http://arasaac.org/classes/img/thumbnail.php?i=c2l6ZT01MCZydXRhPS4uLy4uL3JlcG9zaXRvcmlvL29yaWdpbmFsZXMvNTk1MC5wbmc=" 
		}, {
		"imagePNGURL": "http://arasaac.org/repositorio/originales/5422.png",
		"name": "castillo",
		"wordTYPE": "2",
		"CreationDate": "2008-09-04 11:34:56", 
		"ModificationDate": "2008-09-26 10:21:30",
		"soundMP3URL": "http://arasaac.org/repositorio/locuciones/0/3621.mp3",
		"thumbnailURL": "http://arasaac.org/classes/img/thumbnail.php?i=c2l6ZT01MCZydXRhPS4uLy4uL3JlcG9zaXRvcmlvL29yaWdpbmFsZXMvNTQyMi5wbmc="
		}, {
		"imagePNGURL": "http://arasaac.org/repositorio/originales/5421.png",
		"name": "castillo",
		"wordTYPE": "2",
		"CreationDate": "2008-09-04 11:33:53",
		"ModificationDate": "2008-09-26 10:19:55",
		"soundMP3URL": "http://arasaac.org/repositorio/locuciones/0/3621.mp3",
		"thumbnailURL": "http://arasaac.org/classes/img/thumbnail.php?i=c2l6ZT01MCZydXRhPS4uLy4uL3JlcG9zaXRvcmlvL29yaWdpbmFsZXMvNTQyMS5wbmc="
	} ],
	"itemCount": 10,
	"page": 0, 
	"totalItemCount": 4,
	"pageCount": 0
}
```

##Observaciones
- Todos los elementos encontrados usan la misma *locución*
- Tres elementos comparten el mismo *thumbnail*
- No devuelve ninguna información sobre los derechos de uso (comparar con el ejemplo de API de OpenSymbols)