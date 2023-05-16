**Clases**

* Python es un lenguaje [orientado a objetos], de modo que tiene soporte de primer nivel para la creación de clases. No obstante, no es condición necesaria hacer uso de ellas para poder crear un programa.

* Para crear una clase vamos a emplear la palabra reservada class seguido de un nombre escrito en minúscula, a excepción de la primera letra de cada palabra, que se escribe en mayúscula, y sin guiones bajos:

```
class Computadora:
```

* Luego de crear la clase debemos agregarle n numero de atributos:

```
class Computadora:

    marca: "ASUS"
    memoriaRam: 16
    almacenamientoGb: 518
```
**Métodos**

* Sabemos que las clases pueden contener funciones, a las que llamamos métodos. Para ello vamos a usar lo siguiente:

```
class Computadora:

    marca: "ASUS"
    memoriaRam: 16
    almacenamientoGb: 518

    def computadora(self):     # usamos el def como una palabra reservada 
                               # que indica a Python que una nueva función
                               # esta siendo definida y el self se usa como
                               # un argumento que es una referencia a la 
                               # instancia clase  

```

Citas Bibliográficas:

https://tutorial.recursospython.com/clases/

https://www.freecodecamp.org/espanol/news/ejemplos-de-funciones-de-python-como-declarar-y-llamar-con-parametros/#:~:text=def%20es%20una%20palabra%20reservada,y%20separadas%20por%20guiones%20bajos.
