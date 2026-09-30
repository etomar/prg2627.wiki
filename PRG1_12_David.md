```
import java.util.Scanner;

public class Ejercicio_9l

{
	public static void main (String args[]) 
	
	{

	// Variables

	float a;
	float b;
	float c;
	double solucion1;
	double solucion2;
	double discriminante;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el valor de a: ");
	a = tec.nextFloat();
	
	System.out.println("Dame el valor de b: ");
	b = tec.nextFloat();
	
	System.out.println("Dame el valor de c: ");
	c = tec.nextFloat();

    discriminante = b * b - 4 * a * c;

	solucion1 = (a != 0 && discriminante >=0) ? (-b + Math.sqrt(discriminante)) / (2 * a) : 0;
	solucion2 = (a != 0 && discriminante >=0) ? (-b - Math.sqrt(discriminante)) / (2 * a) : 0;

	System.out.println("Las soluciones reales de la ecuación de segundo grado son: " + solucion1 + " y " + solucion2);

	}

}
```