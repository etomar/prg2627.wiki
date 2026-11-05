````Java
import java.util.Scanner;

public class PRG2_8_Javi {

    public static void main(String[] args) {

        int num;
        
        Scanner tec = new Scanner(System.in);

        System.out.println("Escribe un número entero");
        num = tec.nextInt();

        if (num>0) 
            System.out.println("El número es positivo");
        else
            if (num<0) 
                System.out.println("El número es negativo");
            else        
                if (num==0) 
                    System.out.println("El número es nulo");  

        tec.close();
    }
        
        
}