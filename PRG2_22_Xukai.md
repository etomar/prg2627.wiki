```Java
import java.util.Scanner;
public class Ejercicio22 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n, a = 1, b = 1, next;

        System.out.print("Introduce un valor: ");
        n = sc.nextInt();

        if (n >= 1) {
            System.out.print(a);
        }

        if (n >= 2) {
            System.out.print(", " + b);
        }

        for (int i = 2; i < n; i++) {

            next = a + b;
            a = b;
            b = next;

            if (i < n - 1) {
                System.out.print(", " + next);
            } else {
                System.out.print(", " + next + "...");
            }
        }

        sc.close();
    }
}
```