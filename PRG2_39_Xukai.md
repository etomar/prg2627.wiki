```Java
import java.util.Scanner;
public class Ejercicio39 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n, factorial = 1;

        System.out.print("Introduce un valor: ");
        n = sc.nextInt();

        if (n > 0) {
            for (; n >= 1 ; n--) {
                factorial *= n;
                System.out.print(n);

                if (n > 1) {
                    System.out.print(" x ");
                }
            }

            System.out.println(" = " + factorial);

        } else {
            System.out.println("Introduce un valor positivo.");
        }

        sc.close();
    }
}
```