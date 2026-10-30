```Java
import java.util.Scanner;

public class Fibonacci {
    public static void main(String[] args) {
        int n, actual;
        int ant2 = 0, ant1= 1;

        Scanner sc = new Scanner(System.in);

        System.out.print("Dime cuantos numeros de la secuencia de Fibonacci quieres ");
        n = sc.nextInt();

        System.out.println(ant2);
        
        sc.close();
        if (n == 1){
            System.out.println(0);
        }
        else {
            System.out.println(ant1);
            
            for (int i = 3; i <= n; i++) {
                actual = ant1 + ant2;
                System.out.println(actual);
                ant2 = ant1;
                ant1 = actual;
            }
        }
    }
}
```