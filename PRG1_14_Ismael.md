```java

import java.util.Scanner;

public class ConversorBases {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un número entero: ");
        int n = sc.nextInt();

        System.out.println("Decimal:     " + n);

        
        String octal = Integer.toOctalString(n);
        System.out.println("Octal:       " + octal);

        String hexadecimal = Integer.toHexString(n).toUpperCase();
        System.out.println("Hexadecimal: " + hexadecimal);

        sc.close();
    }
}

```