```Java
import java.util.Scanner;
public class Ejercicio47 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n, sum = 0;

        System.out.print("Introduce un número positivo: ");
        n = sc.nextInt();

        if (n <= 0) {
            System.out.println("Introduce un número positivo.");
        } else {
            
            for (int i = 1 ; i <= n ; i++) {
                if (n % i == 0) {
                    sum += i;
                }
            }

            System.out.println("La suma de sus divisores es: " + sum);
        }

        

        sc.close();
    }
}
```