# New API for http://arasaac.org

Site for testing: http://178.32.253.90:5000/


```bash
$ curl  http://178.32.253.90:5000

{"_links": {"child": [{"title": "images", "href": "images"}]}}
```

Exact search 

```bash
$ curl  http://178.32.253.90:5000/images?where={"names.keyword": "to eat"}

```

Search using the Text Index

```bash
$ curl  http://178.32.253.90:5000/images?where={"$text": {"$search": "foie gras"}}

```

Swagger json
```
$ curl  http://178.32.253.90:5000/api-docs
```
