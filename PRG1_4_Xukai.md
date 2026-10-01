```Java
import java.util.Scanner;
public class EjercicioCuatro {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n1, n2, sum, difference, product;
        double quotient;

        System.out.print("Introduce el primero valor: ");
        n1 = sc.nextInt();
        
        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextInt();
        
        sum = n1 + n2;
        difference = n1 - n2;
        product = n1 * n2;
        quotient = (double) n1 / n2;

        System.out.println("La suma del primer valor y el segundo es: " + sum);
        System.out.println("La resta del primer valor y el segundo es: " + difference);
        System.out.println("La multiplicación del primer valor y el segundo es: " + product);
        System.out.println("La división del primer valor y el segundo es: " + quotient);

        sc.close();

    }
}
```