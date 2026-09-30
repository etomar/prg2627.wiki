```java

import java.util.Scanner;

public class Ejercicio_9a

{
	public static void main (String args[]) 
	
	{

	// Variables

	int a, b, c;
	int sumaNumeros;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el primer valor entero: ");
	a = tec.nextInt();
	
	System.out.println("Dame el segundo valor entero: ");
	b = tec.nextInt();
	
	System.out.println("Dame el tercer valor entero: ");
	c = tec.nextInt();
	
	sumaNumeros = a + b + c;
	
	System.out.println("Suma de los números: " + sumaNumeros);

	}

}