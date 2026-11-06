```Java
import java.util.Scanner;

public class PRG2_16_Javi {
    public static void main(String[] args) {

        Scanner tec = new Scanner(System.in);

        int num, suma;

        System.out.println("Dame 10 números.");
        num = tec.nextInt();
        suma = num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;
        num = tec.nextInt();
        suma+= num;

        System.out.println("La suma de los 10 vale: "+suma);
        
        tec.close();
    }
}