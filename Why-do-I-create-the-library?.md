The major reason to create this library was that I needed to do something before I got mad for doing nothing (Just joking).

Then I realised that students or professors would find the library a good tool for their projects.

Take for instance the following matlab's code:

matrix1 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]; % doubles by default
matrix2 = [[1, 0, 0], [0, 1, 0], [0, 0, 1]];
display(matrix1 + matrix2); % Imagine any matrices operation like this
The above is just an example of what kind of things one can do using 'fancy' features from languajes like python, using numpy, or the matlabs scripting language.

So, why not to create something of this level of abstraction in C++ using the great features from the C++ 11 standard.

After some hours coding my idea, now you can do the following (this is the same that the previous code but in C++):

#include <iostream>
#include "matrices.h"

using namespace std;

int main() {
  Matrix<int> matrix1 = {{1,2,3}, {4,5,6}, {7,8,9}};
  Matrix<double> matrix2 = {{1,0,0}, {0,1,0}, {0,0,1}};
  cout << matrix1 + matrix2 << endl; // Matrix<int> + matrix<double> = matrix<double> 
  return 0;
}
Maybe you would be saying : "That is not too awesome"; but since the Matrix class is a parameterized type, the possibilities are wonderful, and that is because allows you to do operations with Matrices of different types.

Imagine you have created a model of polynomials:

// ... polynomials.h

struct Monomial {
  Monomial() : base(0), exp(0) {} // Empty constructor is required by the Matrix class
  Monomial(double base, double exp) : base(base), exp(exp) {}
  double base, exp;
};

class Polynomial {
public:
  Polynomial(const Monomial& mon) { data.push_back(mon); }
  // More Constructors (default, move)
  // assign operators (copy, move)
  // arithmetic operators
  // etc
private:
  std::vector<Monomial> data;
};

// for an operation like this : auto pol = 4 - Monomial(1, 5) -> the result is a polynomial
Polynomial operator-(double val, const Monomial) {
  // Blablabla
}

Polynomial operator+(const Polynomial&, const Polynomial&) {
  // Blablabla
}
// More bynary arithmetic operators, including Polynomials with scalar types

std::ostream& operator<<(ostream& out, const Polynomial&) {
  // Code to perform the standard character output
  return out;
}
Now, suppose you want to obtain the "Eigen values" from a squared Matrix, so maybe you will be creating a fancy implementation like this:

#include <iostream>
#include "matrices.h"
#include "polynomials.h"

using namespace std;

Polynomial getDeterminant(const Matrix<Polynimial>&); // Imagine you already have the implementation
vector<double> getSolutions(const Polynomial&); // Also you have the implementation

int main() {
  Matrix<double> myMatrix = {{3, 1.54, 90}, {-20, 20, 0}, {0, 0, 10}}; // The values are not important
  auto identity = Matrix<Monomial>::identity(3, Monomial(1, 1)); // Identity matrix of 
                                                                   // monomials 
  auto remainder = myMatrix - identity; // remainder is a matrix of polynomials   
  Polynomial characteristic_equation = getDeterminant(remainder);    
  vector<double> eigenvalues = getSolutions(characteristic_equation); // You have done!  

  // Now just do whatever you want with those eigen values

  return 0;
}
To finish with, I hope the library will be useful for you.

... I almost forget it, in order to acces to the individual elements of a Matrix (the cells):

int main() {
  Matrix<int> ones(4, 10, 1); // 4 by 10 matrix of ones
  for (int i = 0; i < ones.getRows(); i++) {
    for (int j = 0; j < ones.getColumns(); j++) {
       ones(i, j) = 0; // Yes, they are parenthesis, not brackets
       // You can use brackets but only for reading
       // maybe: sum += ones[i][j]; -> just reading
    }
  }
  // Now ones is zeros
}
Christian González - Computer engineering student - Passionate programmer