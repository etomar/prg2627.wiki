```Java
import java.util.Scanner;

public class PRG2_01_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        double num1, num2;

        System.out.println("Dame dos números");
        num1 = tec.nextInt();
        num2 = tec.nextInt();

        if (num1==num2) 
          System.out.println("Los números son iguales");  
        
        if (num1<num2) 
           System.out.println(num2+" es mayor que "+num1); 

        if (num2<num1) 
           System.out.println(num1+" es mayor que "+num2); 
        
        tec.close();

    }
}