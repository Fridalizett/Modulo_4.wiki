Welcome to the Modulo_4 wiki!

Actividad 4 
La actividad realizada consiste en crear aplicación que permita interactuar con objetos gráficos.


El usuario deberá llenar el espacio, con el nombre del archivo que se va a crear, el texto que se va a escribir en el archivo y el número de veces que se van a escribir el texto indicado en el archivo.

Después de llenar los espacios, el usuario podrá dar click en el botón analizar y el programa entregará como resultado el número de vocales y consonantes que contiene el archivo creado.

Para comenzar a crear la aplicación se creó el diseño de la interfaz gráfica con QTDesigner, añadiendo los objetos necesarios que se especifican para la aplicación, nombrando cada objeto para tener mayor control en el código del diseño que se generará después.

Una vez generado el archivo del diseño .ui es necesario convertirlo a un archivo .py que servirá para hacer el enlace con el programa que le dará la funcionalidad. Para ello se ejecuta el siguiente comando en la consola ```pyuic5.exe -x n1.ui -o n2.py```. Donde n1.ui es el nombre archivo del diseño y n2.py es el nombre del archivo que se generará.


Con el archivo de diseño en Python crearemos el programa que le dará la funcionalidad a la ventana, donde también se especificarán las conexiones requeridas entre ambos archivos.
Primeramente se importa el archivo que generamos anteriormente, se crea una clase para trabajar las funciones de la ventana. La primera función inicializa las conexiones entre ambos archivos y las acciones que se recibirán para llamar a las funciones que analizarán la información y devolverán los resultados.

```Py
from act_4 import *

class Ui_act_4(QtWidgets.QMainWindow,Ui_act_4):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        #-------------------------
        self.analizar.clicked.connect(self.Create_file)
        self.analizar.clicked.connect(self.Analyze)
```

La palabra reservada ```self``` significa que tomará los atributos y variables necesarias del mismo archivo de la clase 

```Py


```

```Py
```

```Py
```