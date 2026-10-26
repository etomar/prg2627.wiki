```Java
import java.util.Scanner;
public class Ejercicio30 {
    public static void main(String[] args) {
        
        Scanner sc = new Scanner(System.in);
        int n, divisor;
        boolean isPrime = true;

        System.out.print("Introduce un número entero: ");
        n = sc.nextInt();

        if (n < 2) {
            isPrime = false;
        } else {
            divisor = 2;
            
            while (divisor < n && isPrime) {
                if (n % divisor == 0) {
                    isPrime = false;
                } else {
                    divisor++;
                }
            }
        }

        if (isPrime) {
            System.out.println("El número introducido es primo.");
        } else {
            System.out.println("El número introducido no es primo.");
        }

        sc.close();
    }
}
```