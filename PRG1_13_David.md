// Autor: David
// 13. Realiza un programa que evalúe el polinomio: 6x4-x2+3x-5 para un valor determinado de x. Visualizar el resultado como se indica a continuación: 6x^4-x^2+3x-5=resultado.


import java.util.Scanner;

public class Ejercicio_9m

{
	public static void main (String args[]) 
	
	{

	// Variables

	float x;
	double operacion;


	// Programa

	Scanner tec = new Scanner(System.in);
	
	System.out.println("Dame el valor de x: ");
	x = tec.nextFloat();
	

	operacion = 6 * Math.pow(x, 4) - Math.pow(x, 2) + 3 * x - 5;

	System.out.println("La solución de este polinomio \"6x^4-x^2+3x-5\" es: " + operacion);

	}

}