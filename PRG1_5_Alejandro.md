```java
import java.util.Scanner;

public class Ejercicio_9e

{
	public static void main (String args[]) 
	
	{

	int a;
	int parCercano;


	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame un valor: ");
	a = tec.nextInt();
	
	parCercano = (a % 2 == 0) ? a : a + 1;

	System.out.println("El número par más cercano es: " + parCercano);

	}

}
```