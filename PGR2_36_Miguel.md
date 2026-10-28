```Java
import java.util.Scanner;

public class Ejercicio36 {
    public static void main(String[] args) {
        int num1, num2, div1, div2;
        Scanner sc = new Scanner(System.in);

        System.out.println("Dime dos números distintos y positivos");
        num1 = sc.nextInt();
        num2 = sc.nextInt();

        div1 = num1 % num2;
        div2 = num2 % num1;

        if (div1 == 0) 
            System.out.println(num1 + " es multiplo de " + num2 + ", por ende " + num2 + " es divisor de " + num1);
        
        else if (div2 == 0) 
            System.out.println(num2 + " es multiplo de " + num1 + ", por ende " + num1 + " es divisor de " + num2);
        else 
            System.out.println("Ninguno es multiplo ni divisor");

        sc.close();
    }
}
```