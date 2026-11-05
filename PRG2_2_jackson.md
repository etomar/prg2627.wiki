```java
import java.util.Scanner;

public class notas
{
    public static Scanner tec = new Scanner(System.in);
    public static void main(String[] args)
    {
        int num1, num2, num3;

        System.out.print("ingrese el numero 1: ");
        num1 = tec.nextInt();
        
        System.out.print("ingrese el numero 2: ");
        num2 = tec.nextInt();
        
        System.out.print("ingrese el numero 3: ");
        num3 = tec.nextInt();

        if(num1 == num2 && num1 == num3)
        {
            System.out.println("todos son iguales");
        }
        else if(num1 >= num2 && num1 >= num3)
        {
            System.out.println("el numero 1: " + num1 + " es mayor que el numero 2: " + num2 + " y que el numero 3: " + num3);
        }
        else if(num2 >= num1 && num2 >= num3)
        {
            System.out.println("el numero 2: " + num2 + " es mayor que el numero 1: " + num1 + " y que el numero 3: " + num3);
        }
        else if(num3 >= num1 && num3 >= num1)
        {
            System.out.println("el numero 3: " + num3 + " es mayor que el numero 1: " + num1 + " y que el numero 2: " + num2);
        }
    }
}

```