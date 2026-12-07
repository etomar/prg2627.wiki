```java
package UNIDAD_4;

import java.util.*;
/*El número de combinaciones de m elementos tomados de n
 en n es: donde m!=m*(m-1)*…*1 Realice un programa que
  lea desde el teclado los valores de m y n. comprobar
   que m es mayor que n y calcular el número de
    combinaciones. */

public class Factorial {
    public static Scanner tec = new Scanner(System.in);

    public static void main(String[] args) {
        int m=0,n=0;
        do {
            System.out.println("Introduzca un numero:(m)");
             m= tec.nextInt();
             System.out.println("Introduzca un numero:(n)");
             n = tec.nextInt();
            if (m <= n || n < 0) {
                System.out.println("Datos incorrectos: m debe ser mayor que n y ninguno negativo.");
            }
        } while (m <= n || n < 0);
       long combinaciones = factorial(m) / (factorial(n) * factorial(m - n));
       System.out.println("Combinaciones de " + m + " elementos tomados de " + n + " en " + n + ": " + combinaciones); 
    tec.close();
    }

    public static long factorial(int x) {
        long resultado = 1;
        for (int i = 1; i <= x; i++) {
            resultado *= i;
        }
        return resultado;
    }
}
