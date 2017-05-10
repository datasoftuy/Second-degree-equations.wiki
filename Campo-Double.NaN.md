
Este artículo se tradujo automáticamente. Para ver el artículo en inglés, active la casilla Inglés. Además, puede mostrar el texto en inglés en una ventana emergente si mueve el puntero del mouse sobre el texto.
Traducción Inglés
Campo Double.NaN

.NET Framework (current version) Otras versiones 
 
Publicado: octubre de 2016
Representa un valor no numérico (NaN). Este campo es constante.
Espacio de nombres:   System
Ensamblado:  mscorlib (en mscorlib.dll)

Sintaxis
C#C++F#VB
public const double NaN
Valor de campo
Type: System.Double
Comentarios
Devuelve un método u operador NaN cuando el resultado de una operación es indefinido. Por ejemplo, es el resultado de dividir cero por cero NaN, como se muestra en el ejemplo siguiente. (Pero tenga en cuenta que al dividir un número distinto de cero por cero devuelve PositiveInfinity o NegativeInfinity, según el inicio de sesión del divisor.)
C#VB
double zero = 0.0;
Console.WriteLine("{0} / {1} = {2}", zero, zero, zero/zero);
// The example displays the following output:
//         0 / 0 = NaN      
Además, llamar un método con un NaN valor o una operación en un NaN valor devuelve NaN, como se muestra en el ejemplo siguiente.
C#VB
double nan1 = Double.NaN;

Console.WriteLine("{0} + {1} = {2}", 3, nan1, 3 + nan1);
Console.WriteLine("Abs({0}) = {1}", nan1, Math.Abs(nan1));
// The example displays the following output:
//       3 + NaN = NaN
//       Abs(NaN) = NaN
Use la IsNaN método para determinar si un valor no es un número. El Equality operador considera que dos NaN valores sean iguales entre sí. En general, Double operadores no se puede usar para comparar Double.NaN Sí Double valores, aunque los métodos de comparación (como Equals y CompareTo) can. En el ejemplo siguiente se muestra la diferencia de comportamiento entre Double métodos y operadores de comparación.
C#VB
using System;

public class Example
{
   public static void Main()
   {
      Console.WriteLine("NaN == NaN: {0}", Double.NaN == Double.NaN); 
      Console.WriteLine("NaN != NaN: {0}", Double.NaN != Double.NaN); 
      Console.WriteLine("NaN.Equals(NaN): {0}", Double.NaN.Equals(Double.NaN)); 
      Console.WriteLine("! NaN.Equals(NaN): {0}", ! Double.NaN.Equals(Double.NaN)); 
      Console.WriteLine("IsNaN: {0}", Double.IsNaN(Double.NaN));

      Console.WriteLine("\nNaN > NaN: {0}", Double.NaN > Double.NaN); 
      Console.WriteLine("NaN >= NaN: {0}", Double.NaN >= Double.NaN); 
      Console.WriteLine("NaN < NaN: {0}", Double.NaN < Double.NaN);
      Console.WriteLine("NaN < 100.0: {0}", Double.NaN < 100.0); 
      Console.WriteLine("NaN <= 100.0: {0}", Double.NaN <= 100.0); 
      Console.WriteLine("NaN >= 100.0: {0}", Double.NaN > 100.0);
      Console.WriteLine("NaN.CompareTo(NaN): {0}", Double.NaN.CompareTo(Double.NaN)); 
      Console.WriteLine("NaN.CompareTo(100.0): {0}", Double.NaN.CompareTo(100.0)); 
      Console.WriteLine("(100.0).CompareTo(Double.NaN): {0}", (100.0).CompareTo(Double.NaN)); 
   }
}
// The example displays the following output:
//       NaN == NaN: False
//       NaN != NaN: True
//       NaN.Equals(NaN): True
//       ! NaN.Equals(NaN): False
//       IsNaN: True
//       
//       NaN > NaN: False
//       NaN >= NaN: False
//       NaN < NaN: False
//       NaN < 100.0: False
//       NaN <= 100.0: False
//       NaN >= 100.0: False
//       NaN.CompareTo(NaN): 0
//       NaN.CompareTo(100.0): -1
//       (100.0).CompareTo(Double.NaN): 1
Ejemplos
En el siguiente ejemplo se describe el uso de NaN.
C#C++VB
Double zero = 0;

// This condition will return false.
if ((0 / zero) == Double.NaN) 
   Console.WriteLine("0 / 0 can be tested with Double.NaN.");
else 
   Console.WriteLine("0 / 0 cannot be tested with Double.NaN; use Double.IsNan() instead.");