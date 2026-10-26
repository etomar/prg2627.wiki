```Java
import java.util.Scanner;
public class Ejercicio45 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n, result, i;

        System.out.print("Introduce un número: ");
        n = sc.nextInt();

        for (i = 1 ; i <= 10 ; i++) {
            result = n * i;
            System.out.println(n + " * " + i + " = " + result);
        }

        /* 
        for (n = 1 ; n <= 10 ; n++) {
            System.out.println("-------------- TABLA DEL " + n + " ---------------");
            for (i = 1 ; i <= 10 ; i++) {
                result = n * i;
                System.out.println(n + " * " + i + " = " + result);
            }
        }
        */

        sc.close();
    }
}
```