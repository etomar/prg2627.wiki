```Java
import java.util.Scanner;

public class Ejercicio_9d

{
	public static void main (String args[]) 
	
	{

	// Variables

	float a, b;
	float suma;
	float resta;
	float multiplicacion;
	float division;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame un valor: ");
	a = tec.nextFloat();
	
	System.out.println("Dame otro valor: ");
	b = tec.nextFloat();
	
	suma = a + b;
	resta = a - b;
	multiplicacion = a * b;
	division = a / b;

	System.out.println("Suma de los valores: " + suma);
	System.out.println("Resta de los valores: " + resta);
	System.out.println("Multiplicación de los valores: " + multiplicacion);
	System.out.println("División de los valores: " + division);

	}

}
```