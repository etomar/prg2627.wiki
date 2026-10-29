```Java
import java.util.Scanner;

public class Ejercicio33 {
    public static void main(String[] args) {
        int num1, num2, num3;
        Scanner sc = new Scanner(System.in);

        System.out.println("Dame 3 números");
        
        num1 = sc.nextInt();
        num2 = sc.nextInt();
        num3 = sc.nextInt();

        if (num1 > num2) {
            if (num1 > num3) {
                if (num2 > num3) {
                    System.out.println(num1 + "" + num2 + "" + num3 + " y los números fueron intrucidos en orden.");
                } else System.out.println(num1 + "" + num3 + "" + num2);
            } else System.out.println(num3 + "" + "" + num1 + "" + num2);
        }else
            if (num2 > num3) {
                if (num1 > num3) System.out.println(num2 + "" + num1 + "" + num3);
                else System.out.println(num2 + "" + num3 + "" + num1);
            }
            else System.out.println(num3 + "" + num2 + "" + num1); 
            
        sc.close();
    }
}
```