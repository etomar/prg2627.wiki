```java
package Itzel;
/*Crea una clase con un método millasAMetros() que toma 
como parámetro de entrada un valor en millas marinas y las 
convierte a metros. Una vez tengas este método escribe otro
 millasAKilometros() que realice la misma conversión,
  pero esta vez exprese el resultado en kilómetros. 
Nota: 1 milla marina equivale a 1852 metros. */
// Convierte millas marinas a metros y a kilómetros.
public class Conversor {
    private static final double METROS_MILLA = 1852;

    public double millasAMetros(double millas) {
        return millas * METROS_MILLA;
    }

    public double millasAKilometros(double millas) {
        return millasAMetros(millas) / 1000;
    }
}

// Clase de prueba
class TestConversor {
    public static void main(String[] args) {
        Conversor c = new Conversor();

        System.out.println("1 milla   = " + c.millasAMetros(1) + " m = " + c.millasAKilometros(1) + " km");
        System.out.println("10 millas = " + c.millasAMetros(10) + " m = " + c.millasAKilometros(10) + " km");
    }
}