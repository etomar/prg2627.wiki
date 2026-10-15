```Java
import java.util.Scanner;
public class Ejercicio9 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n;

        System.out.println("Introduce un valor: ");
        n = sc.nextInt();

        if (n < 0) {
            n *= -1; // n = -n
        }

        // n = (n < 0) ? -n : n;

        System.out.println("El valor absoluto es: " + n);

        sc.close();
    }
}
```