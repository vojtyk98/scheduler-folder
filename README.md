# scheduler-folder

Fronta naplánovaných příspěvků pro Instagram stránky HERNÉ FAKTY. Data, ne kód.

Lokální plánovač sem do složky `NotPlaned/` nahrává obrázek a k němu JSON s časem publikace:

```json
{ "filename": "obrazek.jpg", "publish_time": 1797008400, "caption": "Text příspěvku" }
```

Repozitář [ig-publisher](https://github.com/vojtyk98/ig-publisher) frontu každých 10 minut kontroluje, publikuje příspěvky, kterým nastal čas, a po publikaci je odtud smaže. Repozitář je veřejný, protože Instagram si obrázek stahuje z jeho `raw` URL.
