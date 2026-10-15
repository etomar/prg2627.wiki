```Java
import java.util.Scanner;

public class LeerAscendente {
    public static void main(String[] args) {
        Scanner tec = new Scanner(System.in);
        int num1, num2, num3;

        System.out.println("Dame el primer número");
        num1 = tec.nextInt();

         System.out.println("Dame el segundo número");
        num2 = tec.nextInt();

         System.out.println("Dame el tercer número");
        num3 = tec.nextInt();

        if (num1 > num2 && num1 > num2) {
            if (num2 > num3) {
                System.out.println("Ordenados de forma ascendente " + num1 + ", " + num2 + ", " + num3);
            }else {
                System.out.println("Ordenados de forma ascendente " + num1 + ", " + num3 + ", " + num2);
            }
        }else if (num2 > num1 && num2 > num3) {
            if (num1 > num3) {
                System.out.println("Ordenados de forma ascendete " + num2 + ", " + num1 + ", " + num3);
            }else {
                System.out.println("Ordenados de forma ascendete " + num2 + ", " + num3 + ", " + num1);
            }
        } else {
            if (num1 > num2) {
                System.out.println(" Ordenados de forma ascendente " + num3 + ", " + num1 + ", " + num2);
            }else {
                System.out.println(" Ordenados de forma ascendente " + num3 + ", " + num2 + ", " + num1);
            }
        }
    
        tec.close();
    }
}
```