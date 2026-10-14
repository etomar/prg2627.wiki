```Java
import java.util.Scanner;

public class Ejercicio2 {
    public static void main(String[] args) {
    
        Scanner sc = new Scanner(System.in);
        int n1, n2, n3, max;

        System.out.print("Introduce el primero valor: ");
        n1 = sc.nextInt();

        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextInt();

        System.out.print("Introduce el tercer valor: ");
        n3 = sc.nextInt();

        max = n1;

        if (n2 > max) {
            max = n2;
        }
        
        if (n3 > max) {
            max = n3;
        }

        System.out.println("El valor más grande es: " + max);

        sc.close();
    }
}
```