
# Crear la máquina virtual usando google cloud 

Siguiendo el tutorial proporcionado accedemos a la página, ingresamos con la cuenta institucional y elegimos la locación y caacterísticas de nuestra máquina virtual en la que vamos a cargar los códigos de las tareas pasadas para comparar los tiempsos con los de nuestros propios equipos. Siendo estos los specs de la máquin virtual que conseguí 

![Screenshot_20221124_121132](https://user-images.githubusercontent.com/100874942/203846427-1c7fc399-5929-45a2-92a5-f23fec6b0279.png)

Contra los de mi máquina personal:

* Operating System: Debian GNU/Linux 11
* KDE Plasma Version: 5.20.5
* KDE Frameworks Version: 5.78.0
* Qt Version: 5.15.2
* Kernel Version: 5.10.0-19-amd64
* OS Type: 64-bit
* Processors: 12 × Intel® Core™ i7-8750H CPU @ 2.20GHz
* Memory: 7.6 GiB of RAM
* Graphics Processor: Mesa Intel® UHD Graphics 630


# Subir códigos 

Después de obtener la máquina virtual configuramos la terminal ssh que opera dentro del navegador, instalamos la librería necesaria para ejecutar los códigos usando openmp, una vez realizado este paso podemos subir los archivos, ejecuarlos y realizar la comparación de los tiempos contra nuestro propio equipo. Usamos los códigos generados para las actividades anteriores con la modificación de que muestre el tiempo de ejecución en cada uno que no lo tenía integrado.

# Diferencia de ejecución del tiempo

En esta sección se puede ver la diferencia en el tiempo de ejecución de los programas utilizados. (cookie = mi laptop monster = máquina virtual)

Act 1.1 pi
* cookie 6.047177 
* monster 3.632418 

![Screenshot_20221124_020026-1](https://user-images.githubusercontent.com/100874942/203847119-ec21a97e-e1df-4366-8329-d9d7be5bff56.png)

Act 1.2 act1.2
* cookie .132093 
* monster .067747

![Screenshot_20221124_024056](https://user-images.githubusercontent.com/100874942/203847159-1d372f06-2796-488f-8d9d-a0936031e6fa.png)

Act 2.1
* cookie 1.823549
* monster 1.88438

![image](https://user-images.githubusercontent.com/100874942/203848195-db10167b-3c72-401b-888b-d86c4d43f1d9.png)

Act 2.2
* cookie 7.522935
* monster 9.147307

![Screenshot_20221124_035700-1](https://user-images.githubusercontent.com/100874942/203848269-65bd4a01-cba7-4de5-aa44-09e70eddd2a5.png)
