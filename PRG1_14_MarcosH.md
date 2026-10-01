```Java

import java.util.Scanner;


public class Conversion {
    public static void main(String[] args) {
      
        Scanner teclado = new Scanner(System.in);
        
        System.out.print("Introduce un número: ");
        int n = teclado.nextInt();


        System.out.println("Decimal: " + n);
        System.out.println("Octal: " + Integer.toOctalString(n));
        System.out.println("Hexadecimal: " + Integer.toHexString(n));

        teclado.close();

    }
}
```