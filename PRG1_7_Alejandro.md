```java
import java.util.Scanner;

public class Ejercicio_9g

{
	public static void main (String args[])
	
	{

	// Variables

	float radio;
	double volumen;
	double area;
	double longitud;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el radio de la longitud de la circunferencia: ");
	radio = tec.nextFloat();
	
	volumen = (radio > 0) ? (4/3) * Math.PI * Math.pow(radio, 3) : Double.NaN;
	area = (radio > 0) ? Math.PI * Math.pow(radio, 2) : Double.NaN;
	longitud = (radio > 0) ? 2 * Math.PI * radio : Double.NaN;


	System.out.println("El volumen de la esfera es: " + volumen);
	System.out.println("El área de la circunferencia es: " + area);
	System.out.println("La longitud de la circunferencia es: " + longitud);

	}

}
```