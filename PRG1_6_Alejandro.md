```java
import java.util.Scanner;

public class Ejercicio_9f

{
	public static void main (String args[]) 
	
	{


	float radio;
	double volumen;
	double area;



	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el radio: ");
	radio = tec.nextFloat();
	
	volumen = (4/3) * Math.PI * Math.pow(radio, 3);
	area = 4 * Math.PI * Math.pow(radio, 2);

	System.out.println("El volumen de la esfera es: " + volumen);
	System.out.println("El área de la esfera es: " + area);

	}

}
```