```Java
import java.util.Scanner;

public class PRG2_9_Javi {
    public static void main(String[] args) {

        int num;
        
        Scanner tec = new Scanner(System.in);

        System.out.println("Escribe un número entero");
        num = tec.nextInt();

        if (num>=0) 
            System.out.println(num);
        if (num<0) {
            num = num*-1;
            System.out.println(num);
        }
              
        tec.close();
    }
        
        
}
