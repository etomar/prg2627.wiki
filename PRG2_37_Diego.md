```java
import java.util.Scanner;
public class Ejercicio37{
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        int dia_nacimiento, mes_nacimiento, año_nacimiento, dia_actual, mes_actual, año_actual, edad;

        System.out.println("Dime tu fecha de nacimiento");
        System.out.println("Dia: ");
        dia_nacimiento = dato.nextInt();
        System.out.println("Mes: ");
        mes_nacimiento = dato.nextInt();
        System.out.println("Año: ");
        año_nacimiento = dato.nextInt();
        
        System.out.println("Dime la fecha de hoy");
        System.out.println("Dia: ");
        dia_actual = dato.nextInt();
        System.out.println("Mes: ");
        mes_actual = dato.nextInt();
        System.out.println("Año: ");
        año_actual = dato.nextInt();

        if (dia_actual > 31 || dia_nacimiento > 31){
            System.out.println("Error. El numero del dia es inexistente");
        }
        else{
            if (mes_actual > 12 || mes_nacimiento > 12){
                System.out.println("Error. El numero del mes es inexistente");
            }
            else{
                edad = año_actual - año_nacimiento;
                System.out.println("La edad del usuario es: " + edad);
                System.out.println("habiendo nacido el " + dia_nacimiento + " / " + mes_nacimiento + " / " + año_nacimiento);
            }
        }
    }
}
```