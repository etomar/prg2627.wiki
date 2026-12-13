# PROGRAMAS PROPUESTOS
1.	Cree un paquete Utilicades.mates con dos clases sumar y potenciar. La clase sumar tendrá un método int suma(int,int) el cual devolverá la suma de dos parámetros introducidos y la clase potenciar tendrá un método int potencia(int, int) el cual devolverá el resultado de elevar el primer parámetro al segundo parámetro. Realice un programa que haga uso de este paquete.| [[PRG4_1_Itzel]] | [[PRG4_1_Diego]] | [[PRG4_1_Jashan]] | [[PRG4_1_Miguel]]
2.	Realice la clae Pez, la cual tendrá un miembro nombre de tipo String el cual podrá ser heredado por su susbclases. Realice un método getNombre y otro setNombre. Utilice el objeto this en estos métodos. Implemente en esta clase el método clone() así como el método equals() para poder hacer una comparación en profundidad. Realice un programa que haga un testeo en profundidad de las características de la clase.| [[PRG4_2_Itzel]] |
3.	Para la clase anterior Pez, cree un miembro privado entero numpeces común a todos los objetos pez el cual cuente el número de peces creados. Crea un programa que compruebe que esta variable se incrementa cada vez que se crea un objeto pez.| [[PRG4_3_Itzel]] |
4.	Para el objeto pez anterior cree un constructor copia. Compruebe este constructor mediante un programa.| [[PRG4_4_Itzel]] |
5.	Cree una clase prueba que tenga dos métodos (primero y segundo). El método segundo llamará al método primero dos veces, de forma normal y tilizando this. Verifica que ambas llamadas son equivalentes.| [[PRG4_5_Itzel]] |
6.	El número de combinaciones de m elementos tomados de n en n es:
 		donde m!=m*(m-1)*…*1
Realice un programa que lea desde el teclado los valores de m y n. comprobar que m es mayor que n y calcular el número de combinaciones.| [[PRG4_6_Itzel]] |
7.	Escriba un programa que lea varias líneas de texto y determine la media de caracteres (incluyendo signos de puntuación y espacios en blanco) en cada línea. Estructure el programa de modo que se continúen leyendo líneas hasta encontrar una línea en blanco(es decir, el primer carácter es \n).
8.	Diseñe un programa que dada una cantidad a pagar y el dinero con el que se paga, devuelva desglosado en billetes y monedas el dinero que sobre.
# PROGRAMAS RECURSIVOS
9.	Implemente un subprograma que realice la serie de Fibonacci, que es:
	Fibonacci (1)= Fibonacci (2)=1
	N > 2 Fibonacci (n)= Fibonacci (n-1) + Fibonacci (n-2)
10.	Realice mediante funciones recursivas un programa que traslade un número entero en base diez a cualquier otra base.
11.	Escriba una función llamada potencia que tenga de argumentos de entrada x y n, devuelva x elevado a n. El argumento x es de tipo double y el argumento n es de tipo int.
12.	El máximo común divisor(m.c.d.) entre dos números enteros mayores que cero viene dado por la siguiente forma:
 
Escriba un programa que calcule el máximo común divisor entre dos números.

13.	Para obtener el número de tarot de una persona, hay que sumar los números de su fecha de nacimiento y reducirlos a un solo dígito. Realice un programa que lea una fecha de teclado y escriba el número del tarot a partir de la fecha leída. La fecha estará formada por tres números enteros, el día, el mes y el año(4 dígitos). Ejemplo: Supóngase que una persona nace el día 1 de julio de 1966. La suma 1+7+1996=1974. El resultado obtenido no está formado por un solo dígito, por lo que habrá que sumar las cuatro cifras que componen el número: 1+9+7+4=21. Al igual que antes, el resultado no está formado por un dígito por lo que repetir el proceso, 2+1=3, El resultado obtenido es el número del tarot 3.

14.	Implemente un subprograma que halle cual es la primera potencia en base 2 mayor que un número que pasamos como parámetro, devolviendo el valor de dicha potencia y el exponente al que está elevado.

15.	Implemente un subprograma que calcule recursivamente en cuanto  se convierte un capital C al final de N años y a un interés I.

16.	Calcule el primer término de la siguiente serie que sea mayor o igual a un valor V que se le pasa como parámetro y devuelva el lugar que ocupa en la serie y el valor.
A1=0
An=n+(An-1)!

17.	Calcule el valor de la serie donde n es un valor que se pasa como parámetro al subprograma que hace el cálculo.  
