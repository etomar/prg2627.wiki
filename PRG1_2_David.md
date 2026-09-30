```java

import java.util.Scanner;

public class Ejercicio_9b

{
	public static void main (String args[]) 
	
	{

	// Variables

	float a, b, c;
	float sumaNumeros;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el primer valor real: ");
	a = tec.nextFloat();
	
	System.out.println("Dame el segundo valor real: ");
	b = tec.nextFloat();
	
	System.out.println("Dame el tercer valor real: ");
	c = tec.nextFloat();
	
	sumaNumeros = a + b + c;
	
	System.out.println("Suma de los números: " + sumaNumeros);

	}

}