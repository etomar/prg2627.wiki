```Java
import java.util.Scanner;

public class PRG2_25_Javi {
    public static void main(String[] args) {
    
        int num, par_max=Integer.MIN_VALUE, impar_min=Integer.MAX_VALUE;

        Scanner tec = new Scanner(System.in);


        for (int cont=0; cont<10; cont++) {

            
            System.out.println("Escribe un número entero");
                num= tec.nextInt();

                if (num%2==0) {
                    if (num>par_max)
                        par_max=num; 
                }  
                
                else 
                    if (num<impar_min)
                        impar_min=num;
                    
        }
        System.out.println("El mayor par es "+par_max+" y  el menor impar es "+impar_min);
        
        tec.close();
    }
    
        
}

