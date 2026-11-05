````Java
import java.util.Scanner;

public class PRG2_10_Javi {

    public static void main(String[] args) {

        double num1, num2, num3, num4, max;
        
        Scanner tec = new Scanner(System.in);

        System.out.println("Dame un número");
        num1 = tec.nextInt();
        max = num1;

        System.out.println("Dame otro");
        num2 = tec.nextInt();
        if (num2>num1)
            max = num2;

        System.out.println("Otro");
        num3 = tec.nextInt();
        if (num3>max)
            max = num3;

        System.out.println("Otro más");
        num4 = tec.nextInt();
        if (num4>max)
            max = num4;

        System.out.println(max);
              
        tec.close();
    }
        
        
}