```java
import java.util.Scanner;
public class Factorial {
    public static int factorial (int n){ 
        int fact = 1;

        if (n < 0){
            n = -n;
            if (n % 2 == 1){
                fact = -fact;
            }
        }

        for (int i = n; i > 0; i--){
            fact *= n;
        }
        
        return fact; //para el "int" de este static hay que usar "return"
    }
    
        public static void main (String[] Args){
        Scanner dato = new Scanner(System.in);
        
        int x, f;

        System.out.println("Dame un numero: ");
        x = dato.nextInt();
        f = factorial(x);
        System.out.println(x + " ! = " + f);
    }

}
```