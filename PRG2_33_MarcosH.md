```Java
import java.util.Scanner;

public class Ejercicio33 {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        int num1, num2, num3;

        System.out.println("Dame el primer número");
        num1 = tec.nextInt();

        System.out.println("Dame el segundo número");
        num2 = tec.nextInt();

        System.out.println("Dame el tercer número");
        num3 = tec.nextInt();


        if (num1>num2) 
            if (num1>num3)
                if (num2>num3) 
                    
                    System.out.println(num1 + " " + num2 + " " + num3);
                    
                    else System.out.println(num1 + " " + num3 + " " + num2);

                else System.out.println(num3 + " " + num1 + " " + num2);

            else
                if (num2 > num3)
                    if (num1>num3)
                        System.out.println(num2 + " " + num1 + " " + num3);
                        
                    else System.out.println(num2 + " " + num3 + " " + num1);

                else System.out.println(num3 + " " + num2 + " " + num1);

        tec.close();
            
        
    }
}
```