```java
import java.util.Scanner;
public class Ejercicio36{
    public static void main(String[]args){
        Scanner tec = new Scanner(System.in);

        System.out.println("Dime dos números");
        int num1 = tec.nextInt();
        int num2 = tec.nextInt();

        int multiplo1 = num1 % num2;
        int multiplo2 = num2 % num1;

        if(multiplo1 == 0){

            System.out.println(num1 + " es múltiplo de " + num2 + ", y " + num2 + " es divisor de " + num1);
           
        }
        else if(multiplo2 == 0){

            System.out.println(num2 + " es múltiplo de " + num1 + ", y " + num1 + " es divisor de " + num2);

        }
        else{

            System.out.println("No hay múltiplos ni divisores");

        }
    }
}
```