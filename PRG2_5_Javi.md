```Java
import java.util.Scanner;

public class PRG2_05_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        double num1, num2, num3;

        System.out.println("Dame un número");
        num1 = tec.nextDouble(); 

        System.out.println("Dame otro");
        num2 = tec.nextDouble();

        System.out.println("Otro más");
        num3 = tec.nextDouble();
                
        if (num1==num2 && num2==num3) 
            System.out.println("Los tres números son iguales.");
        else
            if (num1==num2)
                System.out.println(num1+" y "+num2+" son iguales.");
            else
                if (num1==num3) 
                    System.out.println(num1+" y "+num3+" son iguales.");
                else
                    if (num2==num3) 
                        System.out.println(num2+" y "+num3+" son iguales.");
                    else
                        System.out.println("No hay relaciones de igualdad.");
        
        tec.close();
    }
}