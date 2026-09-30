```java

import java.util.Scanner;

public class Ejercicio_9e

{
	public static void main (String args[]) 
	
	{

	// Variables

	int a;
	int parCercano;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame un valor: ");
	a = tec.nextInt();
	
	parCercano = (a % 2 == 0) ? a + 2 : a + 1;

	System.out.println("El número par más cercano es: " + parCercano);

	}

}