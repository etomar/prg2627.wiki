```Java
import java.util.Scanner;
public class EjercicioDoce {
	public static void main(String[] args) {
		
		double a, b, c, discriminante, x1, x2, x;
		Scanner sc = new Scanner(System.in);
			 
		System.out.print("Introduce el valor de a: ");
		a = sc.nextDouble();
		 
		System.out.print("Introduce el valor de b: ");
		b = sc.nextDouble();
		
		System.out.print("Introduce el valor de c: ");
		c = sc.nextDouble();
	
		if (a == 0) {
			System.out.print("No es una ecuación de segundo grado.");
		} else {
			discriminante = b * b - 4 * a * c;

            if (discriminante > 0) {
                x1 = (-b + Math.sqrt(discriminante)) / (2 * a);
                x2 = (-b - Math.sqrt(discriminante)) / (2 * a);

                System.out.println("Hay dos soluciones reales:");
                System.out.println("x1 = " + x1);
                System.out.println("x2 = " + x2);
            } else if (discriminante == 0) {
                x = -b / (2 * a);

                System.out.println("Hay una solución real:");
                System.out.println("x = " + x);
            } else {
                System.out.println("No existen soluciones reales.");
            }
        }
        sc.close();
	}
}
```