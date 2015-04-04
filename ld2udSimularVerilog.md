**Proyecto ld2ud:** [Inicio](ld2ud) | [Propuesta](ld2udPropuestaProyecto) | [Código](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/code)
---

Para saber rápidamente si los módulos o primitivas de hardware que hemos descrito funcionan es necesaria una simulación en el tiempo, el proceso para obtener dicha simulación es el siguiente:

  1. Escribir en Verilog un laboratorio de  prueba para el o los módulos o primitivas
  1. Compilar el laboratorio
  1. Ejecutar la simulación (no se ve nada, genera un archivo .vcd)
  1. Visualizar el archivo con los resultados de la simulación

## Ejemplo1 - Laboratorio primitivas nativas AND y OR ##
El lenguaje Verilog entre sus primitivas nativas incluye las compuertas, este ejemplo ilustra la creación de un Laboratorio de pruebas (Test Bench) para las primitivas AND y OR.

  * Este esquema ilustra lo que haremos: [.png](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/doc/CompuertasAndOr_Lab.png) - [.sch](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/code/CompuertasAndOr_Lab.sch)(hecho con [gEDA/gschem](http://www.gpleda.org/tools/gschem/index.html))

  1. [Usando Emacs escribimos en Verilog](ld2udEscribirVerilog) el Laboratorio de Pruebas: [CompuertasAndOr\_Lab.v](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/code/CompuertasAndOr_Lab.v) (Los comentarios al código explican detalles)
  1. [Compilamos](ld2udCompilarVerilog) el Laboratorio de Prueba para obtener el [.vvp](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/code/CompuertasAndOr_Lab.vvp):
```
$ iverilog -o CompuertasAndOr_Lab.vvp CompuertasAndOr_Lab.v
```
  1. Ejecutamos la simulación para obtener el [.vcd](https://github.com/digitalfredy/altaimpedancia/tree/master/ld2ud/code/CompuertasAndOr_Lab.vcd):
```
$ ./CompuertasAndOr_Lab.vvp
VCD info: dumpfile CompuertasAndOr_Lab.vcd opened for output.
```
  1. Usando [GTKWave](http://gtkwave.sourceforge.net/) visualizamos el resultado:
```
$ gtkwave CompuertasAndOr_Lab.vcd&
```
