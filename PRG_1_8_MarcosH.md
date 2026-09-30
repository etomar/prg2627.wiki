```Java
//Autor MarcosH

import java.util.Scanner;

public class Invertido {
    public static void main(String[] args) {
         Scanner sc = new Scanner(System.in);

         int u, d, c, m, numero;

        System.out.print("Introduce un número entero de 4 cifras: ");
        numero = sc.nextInt();

        u = numero % 10;
        numero /=10;
        d = numero % 10;
        numero /=10;
        c = numero % 10;
        numero /=10;
        m = numero % 10;

        System.out.println("Num = " + (u * 1000 + d * 100 + c * 10 + numero));
    }
}
```