```java
import java.util.Scanner;
    
    public class prg2_ej5 {

        public static void main(String[] args) {

        
        
        int a, b, c;


    
    Scanner tec = new Scanner(System.in);

    System.out.println("Dame el primer número: ");
    a = tec.nextInt();

    System.out.println("Dame el segundo número: ");
    b = tec.nextInt();

    System.out.println("Dame el tercer número: ");
    c = tec.nextInt();


    if (a == b && b == c)
    System.out.println("Los tres números son iguales");

    else if (a == b && b != c)
    System.out.println("El primer y segundo número son iguales");

    else if (a != b && b == c)
    System.out.println("El segundo y tercer número son iguales");

    else if (a == c && b != c)
    System.out.println("El primer y tercer número son iguales");

    else
    System.out.println("Los tres números son diferentes");

    tec.close();
    
    }
    
}
```