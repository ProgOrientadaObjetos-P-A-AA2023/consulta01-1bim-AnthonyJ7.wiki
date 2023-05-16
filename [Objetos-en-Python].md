**Objetos**

* Como vimos anteriormente, una clase es una entidad que define una serie de elementos que determinan un estado (datos) y un comportamiento (operaciones sobre los datos que modifican su estado).

* Ahora, un objeto es una concreción o instancia de una clase.

* Usaremos el ejemplo anterior:
```
class Computadora:

    marca = "ASUS"
    memoriaRam = 16
    almacenamientoGb = 518

    def computadora(self):

    print(f"Computadora {self.marca} de {self.memoriaRam} Gb de RAM y {self.almacenamientoGb} Gb de almacenamiento") 

# creación del objeto

pc = Computadora()     # Creamos un objeto de la clase "Computador"
                       # en este caso se llamará "pc"
                       
pc.computadora()       # Llamaremos al método "computadora()"

# Lo que se imprimirá en pantalla es:
# Computadora ASUS de 16 Gb de RAM y0 518 Gb de almacenamiento            

```
* Además, los métodos pueden recibir mas parámetros además de "self", que pueden ser utilizados dentro del método para realizar operaciones de la siguiente manera:
```
class Computadora:

    marca = "ASUS"
    memoriaRam = 16
    almacenamientoGb = 518

    def computadora(self, precio):

       print(f"Computadora {self.marca} de {self.memoriaRam} de RAM, 
            {self.almacenamientoGb} Gb de almacenamiento y su 
             precio es de {precio}") 

pc = Computadora()     
                       
pc.computadora(1400)      

# Lo que se imprimirá en pantalla es:
# Computadora ASUS de 16 Gb de RAM y0 518 Gb de almacenamiento y su precio es de 1400

```

Citas Bibliograficas:

https://kinsta.com/es/blog/programacion-orientada-objetos-python/

https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/
