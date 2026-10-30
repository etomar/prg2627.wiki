```Java
import java.util.Scanner;
public class Ejercicio43 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int a, b, r, mcd;

        System.out.print("Introduce el valor a: ");
        a = sc.nextInt();

        System.out.print("Introduce el valor b: ");
        b = sc.nextInt();

        if (a > 0 && b > 0) {
            r = a % b;

            while (r != 0) {
                a = b;
                b = r;
                r = a % b;
            }

            mcd = b;

            System.out.println("El MCD es: " + mcd);
        } else {
            System.out.println("Introduce valores positivos.");
        }

        sc.close();
    }
}
```