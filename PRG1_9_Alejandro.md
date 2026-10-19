```java
import java.util.Scanner;

public class Ejercicio_9i

{
	public static void main (String args[])
	
	{

	// Variables

	float centigrados;
	double reaumur;
	double farenheit;
	double kelvin;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame la temperatura en grados centígrados: ");
	centigrados = tec.nextFloat();

	reaumur = centigrados * 0.8;
	farenheit = centigrados * 1.8 + 32;
	kelvin = centigrados + 273.15;

	System.out.println("La temperatura en grados Reaumur es: " + reaumur);
	System.out.println("La temperatura en grados Farenheit es: " + farenheit);
	System.out.println("La temperatura en grados Kelvin es: " + kelvin);

	}

}
```