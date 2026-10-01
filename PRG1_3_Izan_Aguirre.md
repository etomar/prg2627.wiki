```java
import java.util.Scanner;

public class Media {

    public static void main(String[] args) {
        
        int i = 1;
        double num1, num2, num3, media;

    Scanner n = new Scanner(System.in);

    System.out.println("Introducir numero "+i);
        num1 = n.nextDouble();
        i++;       
    System.out.println("Introducir numero "+i);
        num2 = n.nextDouble();
        i++;    
    System.out.println("Introducir numero "+i);
        num3 = n.nextDouble();   
    
        media = (num1 + num2 + num3) / 3;

    System.out.println("la media de "+num1+", "+num2+ " y " +num3+ " = " +media);
        n.close();        
    }
}
```