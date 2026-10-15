```Java
import java.util.Scanner;

public class Absoluto {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int num1;

        System.out.println("Dame un número entero");
        num1 = tec.nextInt();

        if (num1 < 0) {
            num1 = num1 * -1;
        }

        System.out.println("El valor absoluto es " + num1);

        tec.close();
    }
}
```