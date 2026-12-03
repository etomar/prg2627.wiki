```java
/*
 * Autora: Itzel
 * Fecha: 02/12/2026
 * Unidad 4 - Programa 4
 *
 * Enunciado: Para el objeto pez anterior cree un constructor copia. Compruebe
 * este constructor mediante un programa.
 */
package UNIDAD_4.ej4;

public class Pez implements Cloneable {
    protected String nombre;
    private static int numPeces = 0;

    public Pez() {
        this.nombre = "desconocido";
        numPeces++;
    }

    public Pez(String nombre) {
        this.nombre = nombre;
        numPeces++;
    }

    // Constructor copia: crea un pez NUEVO con el mismo nombre que otro
    public Pez(Pez otro) {
        this.nombre = otro.getNombre();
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
        Pez p = new Pez("Nemo");
        Pez.muestraPeces();                                              // 1

        Pez copia = new Pez(p);                                          // constructor copia
        System.out.println("Nombre de la copia: " + copia.getNombre());  // Nemo
        System.out.println("p.equals(copia): " + p.equals(copia));       // true
        System.out.println("p == copia: " + (p == copia));               // false

        copia.setNombre("Dory");
        System.out.println("Tras cambiar la copia, nombre de p: " + p.getNombre()); // Nemo

        Pez.muestraPeces();                                              // 2
    }
}