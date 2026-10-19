```java
import java.util.Scanner;

public class Ejercicio_9h

{
	public static void main (String args[])
	
	{

	// Variables

	int numero, a, b, c, d;
	int numeroInvertido;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame un número de 4 cifras: ");
	numero = tec.nextInt();

	a = numero / 1000;
	b = (numero % 1000) / 100;
	c = (numero % 100) / 10;
	d = numero % 10;

	numeroInvertido = d * 1000 + c * 100 + b * 10 + a;
	System.out.println("El número invertido es: " + numeroInvertido);

	}

}

```