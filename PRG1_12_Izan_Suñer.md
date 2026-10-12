```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
      double A;  
      double B; 
      double C; 
      double Solucion ;
      double x_1 ;
      double x_2 ;
      System.out.println("Ingrese el valor de A: ");
      A = scanner.nextDouble();
      System.out.println("Ingrese el valor de B: ");
      B = scanner.nextDouble();
      System.out.println("Ingrese el valor de C: ");
      C = scanner.nextDouble();
      Solucion = (B * B) - (4 * A * C);
      X_1 = (-B + Math.sqrt(Solucion)) / (2 * A);
      X_2 = (-B - Math.sqrt(Solucion)) / (2 * A);
      System.out.println("El valor de X1 es: " + X_1);
        System.out.println("El valor de X2 es: " + X_2);
    }
}
```