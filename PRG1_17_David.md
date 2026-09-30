```java

import java.util.Scanner;

public class Ejercicio_9p

{
	public static void main (String args[]) 
	
	{

	// Variables

	int a;
	int b;
	int c;
	int d;
	int suma;
	int media;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el valor de a: ");
	a = tec.nextInt();
	
	System.out.println("Dame el valor de b: ");
	b = tec.nextInt();
	
	System.out.println("Dame el valor de c: ");
	c = tec.nextInt();
	
	System.out.println("Dame el valor de d: ");
	d = tec.nextInt();

	suma = a + b + c + d;
	media = suma / 4;

	System.out.println("La suma de los cuatro números es: " + suma);
	System.out.println("La media de los cuatro números es: " + media);

	}

}