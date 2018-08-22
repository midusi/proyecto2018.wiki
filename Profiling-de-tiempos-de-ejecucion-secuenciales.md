Para correr estas pruebas utilicé la libreria time usando el codigo que se especifica a continuacion:
```
    print("Time started ...")
    start = time.time()
    
    ""Codigo a evaluar""
    
    end = time.time()
    print("Time Finished ...")
    print(end - start)
```

## Tiempos Calculados con I3-3120M 4GB RAM
### Preprocesamiento de imagenes
```
    image = utils.to_grayscale(image)
    image = utils.normalize_image_max(image)
```
Promedio de tiempo: 0.10937 segundos