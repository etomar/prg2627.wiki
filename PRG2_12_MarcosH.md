```Java
import java.util.Scanner;

public class Bisiesto {
    public static void main(String[] args) {
        
        Scanner tec = new Scanner(System.in);

        int dia, mes, anyo;

        System.out.println("Introduce el día");
        dia = tec.nextInt();

        System.out.println("Introduce el mes");
        mes = tec.nextInt();

        System.out.println("Introduce el año");
        anyo = tec.nextInt();
            
        if (dia <1 || dia >31) {
            System.out.println("Día no válido");
        }else if (mes <1 || mes >12) {
            System.out.println("Mes no válido");
        }else
            switch (mes) {
                case 4:
                case 6:
                case 9:
                case 11:
                        if (dia>30) {
                            System.out.println("Error el día máximo es el 30");
                        }else
                            System.out.println("Fecha correcta");
                    break;
                case 2:
                    if (anyo% 4==0 && anyo%100!=0 || anyo%400==0)    
                    
                
                        if (dia>29) {
                            System.out.println("Error el día máximo en bisiesto es 29");
                        }else 
                            System.out.println("Fecha correcta");

                    else if (dia>28) {
                                 System.out.println("Error: Máximo día de Febrero es 28");
                        }else
                            System.out.println("Fecha correcta");
                     break;
                 default: 
                    System.out.println("Fecha correcta");
                
                    tec.close();
            }
        

    }
}
```