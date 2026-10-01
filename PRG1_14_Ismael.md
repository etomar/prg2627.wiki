```java

import java.util.Scanner;

public class ConversorBases {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int n = sc.nextInt();

        // Decimal (ya lo tenemos en la variable n)
        System.out.println("Decimal:     " + n);

        // Octal
        String octal = Integer.toOctalString(n);
        System.out.println("Octal:       " + octal);

        // Hexadecimal
        String hexadecimal = Integer.toHexString(n).toUpperCase();
        System.out.println("Hexadecimal: " + hexadecimal);

        sc.close();
    }
}

```