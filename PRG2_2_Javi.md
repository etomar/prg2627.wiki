```Java
import java.util.Scanner;

public class PRG2_02_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        double num1, num2, num3, max=Integer.MIN_VALUE;

        System.out.println("Dame tres números");
        num1 = tec.nextInt();
            if (num1>max) 
                max=num1; 
        num2 = tec.nextInt();
            if (num2>max) 
                max=num2; 
        num3 = tec.nextInt();
            if (num3>max) 
                max=num3;      

        if (num1==num2&&num2==num3&&num1==num3) 
            System.out.println("Los tres números son iguales.");
        else
            System.out.println("El número mayor es "+max);
        
        tec.close();
    }
}