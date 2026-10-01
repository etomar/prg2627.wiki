``` java
import java.util.Scanner;

public class DecHex {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);
        System.out.println("Introduce un carácter");
        char character = lector.next().charAt(0);

        int valDec = (int)character;

        System.out.println("Valor decimal: " + valDec);
        System.out.printf("Valor hexadecimal: %X\n", valDec);

        lector.close();
    }
}

```