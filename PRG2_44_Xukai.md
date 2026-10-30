```Java
import java.util.Scanner;
public class Ejercicio44 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n1, n2, sum1 = 0, sum2 = 0;

        System.out.print("Introduce el primer valor: ");
        n1 = sc.nextInt();
        
        System.out.print("Introduce el segundo valor: ");
        n2 = sc.nextInt();

        for (int i = 1 ; i < n1 ; i++) {
            if (n1 % i == 0) {
                sum1 += i;
            }
        }

        for (int i = 1 ; i < n2 ; i++) {
            if (n2 % i == 0) {
                sum2 += i;
            }
        }
        
        if (sum1 == n2 && sum2 == n1) {
            System.out.println("Los números son amigos.");
        } else {
            System.out.println("Los números no son amigos.");
        }

        sc.close();
    }
}
```