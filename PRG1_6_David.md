```java

import java.util.Scanner;

public class Ejercicio_9f

{
	public static void main (String args[]) 
	
	{

	// Variables

	float radio;
	double volumen;
	double area;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el radio: ");
	radio = tec.nextFloat();
	
	volumen = (radio > 0) ? (4/3) * Math.PI * Math.pow(radio, 3) : Double.NaN;
	area = (radio > 0) ? 4 * Math.PI * Math.pow(radio, 2) : Double.NaN;

	System.out.println("El volumen de la esfera es: " + volumen);
	System.out.println("El área de la esfera es: " + area);

	}

}