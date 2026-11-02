```Java
import java.util.Scanner;
public class Ejercicio50 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        double p, e = 0, sum;
        int i = 0;

        System.out.print("Introduce la precisión (P): ");
        p = sc.nextDouble();

        sum = 1.0 / factorial(i);

        for (; sum >= p ; i++) {

            e += sum;
            sum = 1.0 / factorial(i);
        }

        e += sum;

        System.out.println("El valor aproximado de e es: " + e);

        sc.close();
    }

    public static int factorial(int n) {

        int factorial = 1;

        for (int i = 1; i <= n; i++) {
            factorial *= i;
        }

        return factorial;
    }
}
```