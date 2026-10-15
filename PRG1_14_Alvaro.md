```java
import java.util.Scanner;
    public class DecimalOctalHexa{
        public static void main (String[] args){
            Scanner tec = new Scanner(System.in);

            System.out.println("Dime un número para covertir");
            int num = tec.nextInt();

            System.out.printf("Decimal: %d", num);
            System.out.printf("Octal: %o", num);
            System.out.printf("Hexadecimal: %X", num);
        }
    }    
```