```java
import java.util.Scanner;
public class Ejercicio52 {
    public static void main(String[] args) {
        Scanner dato = new Scanner(System.in);

        final int max_datos = 100;
        char inicial_nombre, inicial_max, inicial_min;
        double sueldo, sueldo_max, sueldo_min;
        sueldo_max = 0;
        sueldo_min = 0;
        inicial_max = ' ';
        inicial_min = ' ';

        for(int i = 1; i <= max_datos; i++){
            System.out.println("Dame la inicial de un nombre: ");
            inicial_nombre = dato.next().charAt(0);
            System.out.println("Dime cuanto cobras: ");
            sueldo = dato.nextDouble();

            System.out.println("Persona " + i + " : " + inicial_nombre);

             if(sueldo_max < sueldo){ //Guarda el sueldo mayor
                sueldo_max = sueldo;
                inicial_max = inicial_nombre;
            }
            else if (sueldo_max > sueldo){ //Guarda el sueldo menor
                sueldo_min = sueldo;
                inicial_min = inicial_nombre;
            }
        }

        System.out.println("El que tienes el mejor salario es: " + inicial_max + " con " + sueldo_max);
        System.out.println("El que tienes el peor salario es: " + inicial_min + " con " + sueldo_min);
    }
}
```