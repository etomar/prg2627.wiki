```Java
import java.util.Scanner;

public class Ejercicio2 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n1,n2,n3;

         System.out.print("Introduce el primer número: ");
         n1 = sc.nextInt();

         System.out.print("Introduce el segundo número: ");
         n2 = sc.nextInt();

         System.out.print("Introduce el tercer número: ");
         n3 = sc.nextInt();

        if (n1 > n2 && n1 > n3) {
            System.out.print("El número mayor es: " + n1);
        } else if (n2 > n1 && n2 > n3) {
            System.out.print("El número mayor es: " + n2);
        } else {
            System.out.print("El número mayor es: " + n3);
        }
    }
}
```