 ´´´java

import java.util.Scanner;

public class PRG2_03Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        double num1, num2, num3;

        System.out.println("Dame un número");
        num1 = tec.nextDouble(); 

        System.out.println("Dame otro distinto");
        num2 = tec.nextDouble();

        System.out.println("Dame otro distinto");
        num3 = tec.nextDouble();
                
        if (num1==num2||num2==num3||num1==num3) 
            System.out.println("Los tres números deben ser distintos.");
        
        if (num1 > num2 && num2 > num3)
            System.out.println(num3+" "+num2+" "+num1);

        if (num3 > num2 && num2 > num1) 
            System.out.println(num1+" "+num2+" "+num3);

        if (num1 > num3 && num3 > num2) 
        
            System.out.println(num2+" "+num3+" "+num1);
        
        if (num2 > num3 && num3 > num1) 
        
            System.out.println(num1+" "+num3+" "+num2);
        
        if (num2 > num1 && num1 > num3) 
        
            System.out.println(num3+" "+num1+" "+num2);
        
        if (num3 > num1 && num1 > num2) 
        
            System.out.println(num2+" "+num1+" "+num3);

        tec.close();
    }
}