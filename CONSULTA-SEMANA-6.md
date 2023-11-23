# Nombre: *Steveen Alexander Cuenca Guaman*
***
1. Crear una función con nombre (integración) que use el método de Simpson para
calcular el valor aproximado de cualquier función _f(x)_.
![image](https://github.com/SteveenCuenca/PFyRTrabajoDeConsultaB1/assets/115649560/088ec147-dbaa-4cca-aeca-0d494d1bdf9d) 

![image](https://github.com/SteveenCuenca/PFyRTrabajoDeConsultaB1/assets/115649560/a576e82d-2bb7-4f00-b729-d862bc85f93e)

* Funcion de integración.
```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val x: Double = (a + b)/2
  (b - a ) * (f(a) + 4 * f(x) + f(b))/6
}
```
* Ejemplo de aproximación.
![image](https://github.com/SteveenCuenca/PFyRTrabajoDeConsultaB1/assets/115649560/2600dd23-53dc-4f05-8ebe-dd0f2f0b4bc7)

```scala
val p = (x: Double) => -Math.pow(x, 2) + (8 * x) -12
integracion(p, 3, 5)
```
* Resolución de los ejercicios planteados
```scala
val p1 = (x: Double) => -Math.pow(x,2) + (8 * x) -12
integracion(p1, 3, 5)
// val res1: Double = 7.333333333333333

val p2 = (x: Double) => 3 * (Math.pow(x, 2))
integracion(p2, 0, 2)
// val res2: Double = 8.0

val p3 = (x: Double) => (x + 2 * (Math.pow(x, 2)) -Math.pow(x, 3) + 5 * (Math.pow(x, 4)))
integracion(p3, -1, 1)
// val res3: Double = 4.666666666666667

val p4 = (x: Double) => (2 * x + 1) / (math.pow(x, 2) + x)
integracion(p4, 1, 2)
// val res4: Double = 1.0999999999999999

val p5 = (x: Double) => math.exp(x)
integracion(p5, 0, 1)
// val res5: Double = 1.7188611518765928

val p6 = (x: Double) => 1 / math.sqrt(x - 1)
integracion(p6, 2, 3)
// val res6: Double = 0.8288488508162422

val p7 = (x: Double) => 1 / (1 + math.pow(x, 2))
integracion(p7, 0, 1)
// val res7: Double = 0.7833333333333333
```
* Funcion para calcular el error
```scala
def calcularError(vE: Double, Vo: Double): Double = {
  Math.abs(vE - Vo)
}
```
2. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/SteveenCuenca/PFyRTrabajoDeConsultaB1/assets/115649560/38c546d2-080b-424d-8a22-88b610753566)
* Aquí se ejecuta la funcion _calcularError_
```scala
calcularError(7.33, integracion(p1, 3, 5))
// val res8: Double = 0.0033333333333329662

calcularError(8, integracion(p2, 0, 2))
// val res9: Double = 0.0

calcularError(3.333, integracion(p3, -1, 1))
// val res10: Double = 1.3336666666666668

calcularError(1.09861, integracion(p4, 1, 2))
// val res11: Double = 0.0013899999999997803

calcularError(1.71828, integracion(p5, 0, 1))
// val res12: Double = 5.811518765928003E-4

calcularError(0.828427, integracion(p6, 2, 3))
// val res13: Double = 4.2185081624213083E-4

calcularError(0.785398, integracion(p7, 0, 1))
// val res14: Double = 0.0020646666666667146
```

