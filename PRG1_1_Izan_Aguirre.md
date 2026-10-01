```java
import java.util.Scanner;
public class suma {
    
    public static void main(String[] args){

        int i, num1, num2, num3, suma;

        i =1;
    Scanner n = new Scanner(System.in);

    System.out.println("Introducir numero "+i);
        num1 = n.nextInt();
        i++;       
    System.out.println("Introducir numero "+i);
        num2 = n.nextInt();
        i++;    
    System.out.println("Introducir numero "+i);
        num3 = n.nextInt();
        i++;    
    
        suma = num1 + num2 + num3;

    System.out.println("la suma de "+num1+", "+num2+ " y " +num3+ " = " +suma);
        n.close();

    };
}
```