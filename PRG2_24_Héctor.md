``` java
import java.util.Scanner;

public class DigitosNumero {
    public static void main(String[] args) {
        Scanner lector = new Scanner(System.in);

        int num = lector.nextInt();

        if (num < 0) {
            System.out.println("El número debe de ser positivo");
        } else {
            String lengthNum = Integer.toString(num);
            System.out.println(lengthNum.length());
        }

        lector.close();
    }
}

``