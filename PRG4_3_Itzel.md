```java
/*
 * Autora: Itzel
 * Fecha: 02/12/2026
 * Unidad 4 - Programa 3
 *
 * Enunciado: Para la clase anterior Pez, cree un miembro privado entero
 * numpeces común a todos los objetos pez el cual cuente el número de peces
 * creados. Crea un programa que compruebe que esta variable se incrementa cada
 * vez que se crea un objeto pez.
 */
package UNIDAD_4.ej3;

public class Pez implements Cloneable {
    protected String nombre;
    // static: una sola copia compartida por todos los peces
    private static int numPeces = 0;

    // Los dos constructores cuentan el pez creado
    public Pez() {
        this.nombre = "desconocido";
        numPeces++;
    }

    public Pez(String nombre) {
        this.nombre = nombre;
        numPeces++;
    }

    public static int getNumPeces() {
        return numPeces;
    }

    public static void muestraPeces() {
        System.out.println("Peces creados: " + numPeces);
    }

    public String getNombre() {
        return this.nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    // El clon también es un pez nuevo, así que se cuenta
    @Override
    public Object clone() {
        Object objeto = null;
        try {
            objeto = super.clone();
            numPeces++;
        } catch (CloneNotSupportedException ex) {
            System.out.println("Error al duplicar");
        }
        return objeto;
    }

    @Override
    public boolean equals(Object obj) {
        boolean iguales = false;
        if (obj instanceof Pez) {
            Pez otro = (Pez) obj;
            iguales = this.nombre.equals(otro.getNombre());
        }
        return iguales;
    }
}

class TestPez {
    public static void main(String[] args) {
        Pez.muestraPeces();                                          // 0

        Pez p = new Pez("Nemo");
        System.out.println("Tras crear p: " + Pez.getNumPeces());    // 1

        Pez sinNombre = new Pez();
        System.out.println("Tras crear sinNombre: " + Pez.getNumPeces()); // 2

        Pez copia = (Pez) p.clone();
        System.out.println("Tras clonar p: " + Pez.getNumPeces());   // 3

        Pez.muestraPeces();                                          // 3
    }
}