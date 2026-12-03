```java
/*
 * Autora: Itzel
 * Fecha: 02/12/2026
 * Unidad 4 - Programa 1
 *
 * Enunciado: Cree un paquete Utilidades.mates con dos clases, sumar y potenciar.
 * La clase sumar tendrá un método int suma(int, int) que devolverá la suma de
 * los dos parámetros introducidos, y la clase potenciar tendrá un método
 * int potencia(int, int) que devolverá el resultado de elevar el primer
 * parámetro al segundo. Realice un programa que haga uso de este paquete.
 */
package UNIDAD_4.UTILIDADES.MATES;

public class Sumar {

    // Devuelve la suma de los dos números
    public int suma(int a, int b) {
        return a + b;
    }
}
///---------------
package UNIDAD_4.UTILIDADES.MATES;

public class Potenciar {

    // Devuelve la base elevada al exponente.
    // Math.pow devuelve un double, por eso se convierte a int.
    public int potencia(int base, int exponente) {
        double resultado = Math.pow(base, exponente);
        return (int) resultado;
    }
}

/--------------
 
package UNIDAD_4.UTILIDADES;

import UNIDAD_4.UTILIDADES.MATES.Potenciar;
import UNIDAD_4.UTILIDADES.MATES.Sumar;

public class TestUtilidades {
    public static void main(String[] args) {
        Sumar s = new Sumar();
        Potenciar p = new Potenciar();

        System.out.println("Suma de 3 y 4: " + s.suma(3, 4));              // 7
        System.out.println("2 elevado a 5: " + p.potencia(2, 5));          // 32
    }
}

