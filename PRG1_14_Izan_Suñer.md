```java
import java.util.Scanner;
public class programacion {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
      float mun_1;
      float decimal;
      float octal;
      float hexadecimal;
       system.out.println("Ingrese el primer numero : ");
        mun_1 = scanner.nextFloat();
        decimal = mun_1 / 1;
        octal = mun_1 / 8;
        hexadecimal = mun_1 / 16;
        System.out.println("Decimal: " + decimal);
        System.out.println("Octal: " + octal);
        System.out.println("Hexadecimal: " + hexadecimal);
    }
}

```