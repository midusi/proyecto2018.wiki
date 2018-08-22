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
Tiempo Total promedio para 1 imagen: 13.624 segundos
### Preprocesamiento de imagenes
```
    image = utils.to_grayscale(image)
    image = utils.normalize_image_max(image)
```
Promedio de tiempo: 0.10937 segundos  
Veces que se ejecuta este codigo: 1

### Calculo de Hog de una ventana deslizante
```
     cropped_image = utils.resize(window, [96, 48])  # Escalo
     cropped_image_hog = utils.get_hog_from_image(cropped_image, normalize=False)  # Obtengo el HOG
```
Tiempo maximo: 0.04687 segundos  
Tiempo minimo: 0.03125 segundos  
Promedio de tiempo: 0.034538 segundos  
  
Veces que se ejecuta este codigo: 400  
Tiempo estimado total: 13.8152 segundos  

### Prediccion de la ventana deslizante
```
     prediction = svm.predict([cropped_image_hog])[0]
```
Promedio de tiempo: 0.000254 segundos  
Veces que se ejecuta este codigo: 400  
Tiempo estimado total: 0.10175 segundos