```java

import java.util.Scanner;

public class PRG2_13_David
{
    public static void main(String[] args)
    {
        // Variables
        
        float factura, gastos_fijos, iva, base_imponible, gastos_consumo = 0;
        int pasos, llamadas, lect_actual, lect_anterior;


        // Programa

        Scanner tec = new Scanner(System.in);

        System.out.println("Introduce la lectura anterior: ");
        lect_anterior = tec.nextInt();

        System.out.println("Introduce la lectura actual: ");
        lect_actual = tec.nextInt();
        
        System.out.println("Introduce el número de llamadas: ");
        llamadas = tec.nextInt();

        pasos = lect_actual - lect_anterior;
        gastos_fijos = llamadas * 0.04f; // Céntimos

        for (int contador = 1; contador <= pasos; contador++)
        {
            if (contador <= 100)
            {
                gastos_consumo += 0.07;
            }
            
            else if (contador <= 250)
            {
                gastos_consumo += 0.06;
            }
            
            else
            {
                gastos_consumo += 0.04;
            }
        }

        base_imponible = gastos_consumo + gastos_fijos;
        iva = base_imponible * 0.21f; // IVA predeterminado
        factura = base_imponible + iva;

        if (lect_actual >= lect_anterior)
        {
            System.out.println("Gastos fijos: " + gastos_fijos + "euros.");
            System.out.println("Gastos de consumo: " + gastos_consumo + "euros.");
            System.out.println("IVA: " + iva + "euros.");
            System.out.println("Total de la factura: " + factura + "euros.");
        }
        else
            System.out.println("No se puede calcular ningún dato.");


        tec.close();
    }
}