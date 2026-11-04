´´´´Java
import java.util.Scanner;

public class PRG2_6_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        int hora, min, sec;

        System.out.println("Dame una hora exacta, usando el sistema de 24 h, primero hora, luego minutos y después segundos");
        hora = tec.nextInt();
            if (hora>24 || hora<1) 
                System.out.println("Dame un valor válido");
        min = tec.nextInt();
            if (min>59 || min<0) 
                System.out.println("Dame un valor válido");
        sec = tec.nextInt();
            if (sec>59 || sec<0) 
                System.out.println("Dame un valor válido");
        
        sec++;
            if (sec==60) {
                 min++;
                 sec = 0;
            }
                    if (min==60) {
                         hora++;
                         min = 0;
                    } 
                            if (hora==25)
                                hora = 1;

        System.out.println("La hora un segundo después es: "+hora+":"+min+":"+sec+".");

        tec.close();
    }
}
