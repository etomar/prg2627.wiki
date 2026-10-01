```Java
import java.util.Scanner;
public class EjercicioCatorce {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n;

        System.out.print("Introduce un número: ");
        n = sc.nextInt();

        System.out.printf("Decimal: %d%n", n);
        System.out.printf("Octal: %o%n", n);
        System.out.printf("Hexadecimal: %X%n", n);

        sc.close();

    }
}
```