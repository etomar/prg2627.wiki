```java

import java.util.Scanner;

public class CodigoASCII {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Introduce un caracter: ");
        char caracter = sc.next().charAt(0);

        int codigoDecimal = (int) caracter;

        System.out.println("Codigo ASCII en decimal: " + codigoDecimal);
        System.out.println("Codigo ASCII en hexadecimal: " + Integer.toHexString(codigoDecimal).toUpperCase());

        sc.close();
    }
}

```