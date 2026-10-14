```Java
import java.util.Scanner;

public class Ejercicio2 {
    public static void main(String[] args) {
    
        Scanner sc = new Scanner(System.in);
        int n1, n2, n3;

        System.out.print("Introduce el primero valor: ");
        n1 = sc.nextInt();

        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextInt();

        System.out.print("Introduce el tercer valor: ");
        n3 = sc.nextInt();

        if (n1 > n2 && n1 > n3) {
            System.out.println("El primero valor es el mayor. " + n1);
        } else if (n2 > n1 && n2 > n3) {
            System.out.println("El segundo valor es el mayor. " + n2);
        } else {
            System.out.println("El tercer valor es el mayor. " + n3);
        }

    }
}
```