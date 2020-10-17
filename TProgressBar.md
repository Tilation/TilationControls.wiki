# TProgressBar : UserControl
Es una barra de progreso personalizable.

![](https://github.com/Tilation/ImagenesPublicas/blob/main/TProgressBar2.gif)
#### Velocidades de actualización del valor porcentual:
* Velocidad constante
* Simil Lerp (Pasos de largo decrementales)
* Actualización instantanea
#### Personalización:
* Color de la barra de progreso (ForeColor)
* Color de fondo (BackColor)
* Color de los bordes internos
* Ancho de los bordes internos (Se puede combinar con los bordes de control nativos)

## **Propiedades**
```CSharp
// Propiedades Públicas
float Value;
float MaxValue;
int BorderThickness;
ProgressChange ProgressType;
Color BorderColor;
float ConstantSpeed;
float LerpSpeed;
```
#### float **.Value**
El valor de la barra de progreso, va entre 0 y MaxValue (por defecto MaxValue es 100)
#### float **.MaxValue**
El valor máximo que la barra de progreso podrá tomar.
#### int **.BorderThickness**
El ancho de los bordes internos en píxeles, no puede ser negativo.
#### ProgressChange **.ProgressType**
El tipo de progresión de la barra de progreso.
#### enum **ProgressChange**
Un enumerable conteniendo los tipos de progresión, sus valores son:
* Constant
* Lerp
* Instant

Demostración de los diferentes modos, en orden:

![](https://github.com/Tilation/ImagenesPublicas/blob/main/TProgressBar2.gif)

#### Color .BorderColor
Define el color del borde interno
#### float .LerpSpeed
El valor de velocidad a ser usado por el modo Lerp, valores validos (0; 100]
#### float .ConstantSpeed
El valor de velocidad a ser usado por el modo Constant, valores validos value!=0