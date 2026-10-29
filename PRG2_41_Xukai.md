```Java
import java.util.Scanner;
public class Ejercicio41 {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int n, divisor, counter = 0;
        int num = 2;
        boolean isPrime;

        System.out.print("Introduce un número: ");
        n = sc.nextInt();

        while (counter < n) {

            isPrime = true;
            divisor = 2;

            while (divisor < num && isPrime) {
                if (num % divisor == 0) {
                    isPrime = false;
                } else {
                    divisor++;
                }
            }

            if (isPrime) {
                System.out.println(num);
                counter++;
            }

            num++;
        }

        sc.close();
    }
}
```