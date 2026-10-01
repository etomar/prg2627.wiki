```java
import java.util.Scanner;

public class suma {

    public static void main(String[] args) {
        int i;
        double num1, num2, num3, suma;

        i =1;
    Scanner n = new Scanner(System.in);

    System.out.println("Introducir numero "+i);
        num1 = n.nextDouble();
        i++;       
    System.out.println("Introducir numero "+i);
        num2 = n.nextDouble();
        i++;    
    System.out.println("Introducir numero "+i);
        num3 = n.nextDouble();
        i++;    
    
        suma = num1 + num2 + num3;

    System.out.println("la suma de "+num1+", "+num2+ " y " +num3+ " = " +suma);
        n.close();
    }
    
}

```