Welcome to the Modulo_4 wiki!

Actividad 4 
La actividad realizada consiste en crear aplicación que permita interactuar con objetos gráficos.

![diseño](https://user-images.githubusercontent.com/100945720/169845311-0803f7ef-90e1-46f0-a7c2-92bef9fc7290.png)


El usuario deberá llenar el espacio, con el nombre del archivo que se va a crear, el texto que se va a escribir en el archivo y el número de veces que se van a escribir el texto indicado en el archivo.

Después de llenar los espacios, el usuario podrá dar click en el botón analizar y el programa entregará como resultado el número de vocales y consonantes que contiene el archivo creado.

Para comenzar a crear la aplicación se creó el diseño de la interfaz gráfica con QTDesigner, añadiendo los objetos necesarios que se especifican para la aplicación, nombrando cada objeto para tener mayor control en el código del diseño que se generará después.

Una vez generado el archivo del diseño .ui es necesario convertirlo a un archivo .py que servirá para hacer el enlace con el programa que le dará la funcionalidad. Para ello se ejecuta el siguiente comando en la consola ```pyuic5.exe -x n1.ui -o n2.py``` donde n1.ui es el nombre archivo del diseño y n2.py es el nombre del archivo que se generará.

![QT](https://user-images.githubusercontent.com/100945720/169844538-4c660d16-17e4-4f5a-8329-a5ea9ccf0b85.png)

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

La palabra reservada ```self``` significa que tomará los atributos y variables necesarias del mismo archivo de la clase.

Al pulsar el botón de analizar se manda a llamar a la función ```Create_file``` la cual genera el archivo ```.txt``` con los datos ingresados por el usuario a través de la interfaz.

La función toma la información escrita por el usuario en los cuadros de texto, para definir el nombre del archivo que se creará, así como el contenido, para generar las líneas que se ingresaron se implementa un ciclo  ```for``` el cuál agrega un salto de línea entre cada mensaje que se escribe.

```Py
def Create_file(self):
    
        line="\n"
        texto =  self.t_texto.text() + line
        f=open(self.t_name.text(), 'w')
        for i in range(int(self.t_line.text())):
            x = texto
            f.write(x)
        f.close()
```

Del mismo modo se llama a la función ```Analyze``` la cuál con el archivo generado previamente identifica cuantas vocales y cuantas consonantes existen en el archivo para finalmente mostrar los resultados en la ventana.
En la función Analyze se definen dos arreglos donde contienen las vocales y las consonantes respectivamente, así como dos variables que sirven como contador para cada uno. Con un ciclo  ```for``` se lee carácter por  carácter del archivo y a su vez con  ```if``` y ```elif``` identifica si es una vocal o una consonante y suma uno al contador para obtener el total de cada una.
```Py
def Analyze(self):
        fileHandle = open(self.t_name.text(), "r")
        tot = 0
        cant=0
        vocales = ['a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U']
        consonantes =[ 'B', 'C', 'D', 'F', 'G', 'H', 'J', 'K', 'L', 'M', 'N', 'Ñ', 'P', 'Q', 'R', 'S', 'T', 'V', 'W', 'X', 'Y','Z', 'b','c', 'd', 'f', 'g' ,'h' ,'j' ,'k' ,'l' ,'m' ,'n' ,'ñ','p' ,'q' ,'r' ,'s' ,'t' ,'v' ,'w' ,'x' ,'y' ,'z' ]
        
        for char in fileHandle.read():
            if char in vocales:
                tot = tot+1
            elif char in consonantes:
                cant=cant+1
    
        fileHandle.close()
 
        self.t_nvocales.setText(str(tot))
        self.t_nconsonantes.setText(str(cant))
```
Por último se finaliza el programa principal

```Py
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_act_4()
    window.show()
    app.exec_()
```