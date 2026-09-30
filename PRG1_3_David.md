```java

import java.util.Scanner;

public class Ejercicio_9c

{
	public static void main (String args[]) 
	
	{

	// Variables

	float a, b, c;
	float notaMedia;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame la primera nota: ");
	a = tec.nextFloat();
	
	System.out.println("Dame la segunda nota: ");
	b = tec.nextFloat();
	
	System.out.println("Dame la tercera nota: ");
	c = tec.nextFloat();
	
	notaMedia = (a + b + c) / 3;
	
	System.out.println("Nota media: " + notaMedia);

	}

}