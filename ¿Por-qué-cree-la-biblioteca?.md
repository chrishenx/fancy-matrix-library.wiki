La razón mas importante por la cuál cree esta librería, es porque tenia que hacer algo antes de volverme loco (broma).

Pero en realidad me he dado cuenta que podría ser de gran ayuda para estudiantes y profesores, especialmente si necesitan realizar sus proyectos usando matrices.

Toma por ejemplo el siguiente código en matlab:

```c++
matriz1 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]; // valores double por default
matriz2 = [[1, 0, 0], [0, 1, 0], [0, 0, 1]];
display(matrix1 + matrix2); // Imagina cualquier operación matricial como ésta
```

El código de arriba es solo un ejemplo del tipo de cosas que se pueden hacer usando características 'elegantes' de lenguajes como python (con numpy) o el lenguaje 'm' de scripting the matlab.

Entonces, por qué no crear algo de ese nivel de abstracción en C++ usando las grandes caracteristicas del C++ 11 standard.

Después de algunas horas codificando mi idea, ahora puedes hacer lo siguiente (lo mismo que el código de mas arriba pero en C++):

```c++
#include <iostream>
#include "matrices.h"

using namespace std;

int main() {
  Matrix<int> matriz1 = {{1,2,3}, {4,5,6}, {7,8,9}};
  Matrix<double> matriz2 = {{1,0,0}, {0,1,0}, {0,0,1}};
  cout << matriz1 + matriz2 << endl; // Matrix<int> + matrix<double> = matrix<double> 
  return 0;
}
```

En éste momento tal ves estés diciendo: "Eso no es tan impresionante"; pero como la clase "Matrix" es un tipo parametrizado, las posibilidades son geniales, y esto es porque te permite hacer operaciones con matrices, aún si son de diferentes tipos.

Imagina que has creado un modelo para representar polinomios y hacer operaciones con ellos:

```c++
// ... Polinomios.h

struct Monomio {
  Monomial() : base(0), exp(0) {} // Constructor vació es requerido por la clase Matrix
  Monomial(double base, double exp) : base(base), exp(exp) {}
  double base, exp;
};

class Polinomio {
public:
  Polinomio(const Monomio& mon) { datos.push_back(mon); }
  // Más constructores (default, move)
  // Operadores de asignación (copy, move)
  // Operadores aritméticos (*=, -=, etc)
  // etc
private:
  std::vector<Monomio> datos;
};

// Para operaciones como: auto pol = 4 - Monomio(1, 5) -> El resultado es un polinomio
Polinomio operator-(double val, const Monomio&) {
  // Blablabla
}
// Mas operadores binarios entre monomios y monomios con datos escalares

Polinomio operator+(const Polinomio&, const Polinomio&) {
  // Blablabla
}
// Mas operadores binarios entre polinomios y polinomios con monomios y polinomios con datos escalares

std::ostream& operator<<(ostream& salida, const Polinomio&) {
  // Code to perform the standard character output
  return out;
}
```

Ahora supón que necesitas o quieres obtener los "eigen valores" de una matriz cuadrada, probablemente estarás creado una elegante implementación como ésta:

```c++
#include <iostream>
#include "matrices.h"
#include "polinomios.h"

using namespace std;

Polinomio determinante(const Matrix<Polinimio>&); // Imagina que ya tienes la implementación
vector<double> soluciones(const Polinomio&); // También ya tienes la implementación

int main() {
  Matrix<double> miMatriz = {{3, 1.54, 90}, {-20, 20, 0}, {0, 0, 10}}; // Valores no son importantes
  auto identidad = Matrix<Monomial>::identity(3, Monomial(1, 1)); // Matriz identidad de 
                                                                   // monomios (1x^1)
  auto residuo = myMatrix - identity; // El residuo es una matriz de polinomios   
  Polinomio ecuacion_caracteristica = determinante(residuo);    
  vector<double> eigenvalores = soluciones(ecuacion_caracteristica); // Ya acabste  

  // Ahora has lo que quieras con esos eigen valores

  return 0;
}
```

Para terminar, espero que la librería pueda serte de utilidad.

... Casi lo olvido, para accesar a los elementos individuales de la matriz (celdas):

```
int main() {
  Matrix<int> unos(4, 10, 1); // Matriz de unos de 4 X 10
  for (int i = 0; i < unos.getRows(); i++) {
    for (int j = 0; j < unos.getColumns(); j++) {
       unos(i, j) = 0; // Así es, son paréntesis, no corchetes
       // Puedes usar corchetes, pero solo para lectura
       // tal ves: sum += unos[i][j]; -> solo leyendo
    }
  }
  // Ahora 'unos' es 'ceros'
}
```

Christian González - Estudiante de ing. en computación - Programador apasionado.