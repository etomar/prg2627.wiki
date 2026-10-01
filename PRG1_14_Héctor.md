``` java 
import java.util.Scanner;

public class DecOctHex {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        System.out.println("Introduce un carácter");
        int n = lector.nextInt();

        System.out.println("Decimal: " + n);
        System.out.println("Octal: " + Integer.toOctalString(n));
        System.out.println("Hexadecimal: " + Integer.toHexString(n));

        lector.close();
    }
}
```