Experimento #1
* Fecha:1/5/18, 12:00
* Autor: Genaro
* Código: https://github.com/midusi/proyecto2018/blob/master/pedestrian/SVM/svmSample.py
* Dataset(s):  Daimler e INRIA, 96x48,
    * Daimler:
        * Negativas: 3000.
        * Positivas: 3000.
    * INRIAR:
        * Negativas: 3000.
        * Positivas: 614.
    * Total: 
        * Positivas 3614.
        * Negativas: 6000.
* Preprocesamiento: Resize de las imagenes del dataset de test.
* Características: HOGs, {orientations=9,pixels_per_cell:(8,8),cells_per_block:(3,3),block_norm='L2-Hys',transform_sqrt=True}
* Clasificador: LinearSVC(C=200, class_weight=None, dual=True, fit_intercept=True,
     intercept_scaling=1, loss='squared_hinge', max_iter=1000,
     multi_class='ovr', penalty='l2', random_state=None, tol=0.0001,
     verbose=0)
* Dataset(s) para detección: Daimler Pedestrian Segmentation Benchmark Dataset (solo peatones/ positivos)
* Resultados de clasificación:
    * Training: 
        * Precision: 3614 / 3621 = 0.9980668323667495.
        * Recall: 3614 / 3614 = 1.0.
        * Falsos positivos: 7.
        * Falsos negativos: 0.
    * Test: 
        * Precision: 297 / 297 = 1.0.
        * Recall: 297 / 300 = 0.99.
        * Falsos positivos: 0.
        * Falsos negativos: 3.
* Método de detección:
* Resultados de detección:
