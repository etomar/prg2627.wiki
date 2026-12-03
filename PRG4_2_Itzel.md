```java
/*
 * Autora: Itzel
 * Fecha: 02/12/2026
 * Unidad 4 - Programa 2
 *
 * Enunciado: Realice la clase Pez, la cual tendrá un miembro nombre de tipo
 * String el cual podrá ser heredado por sus subclases. Realice un método
 * getNombre y otro setNombre. Utilice el objeto this en estos métodos.
 * Implemente en esta clase el método clone() así como el método equals() para
 * poder hacer una comparación en profundidad. Realice un programa que haga un
 * testeo en profundidad de las características de la clase.
 */
package UNIDAD_4.ej2;

public class Pez implements Cloneable {
    // protected: lo pueden usar las subclases
    protected String nombre;

    public Pez(String nombre) {
        this.nombre = nombre;
    }

    public String getNombre() {
        return this.nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    // Crea una copia independiente del pez
    @Override
    public Object clone() {
        Object objeto = null;
        try {
            objeto = super.clone();
        } catch (CloneNotSupportedException ex) {
            System.out.println("Error al duplicar");
        }
        return objeto;
    }

    // Dos peces son iguales si tienen el mismo nombre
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

        Pez copia = (Pez) p.clone();
        System.out.println("Nombre de la copia: " + copia.getNombre());        // Nemo
        System.out.println("p.equals(copia): " + p.equals(copia));             // true
        System.out.println("p == copia: " + (p == copia));                     // false

        copia.setNombre("Dory");
        System.out.println("Tras cambiar la copia:");
        System.out.println("Nombre de p: " + p.getNombre());                   // Nemo
        System.out.println("p.equals(copia): " + p.equals(copia));             // false

        Pez otro = new Pez("Nemo");
        System.out.println("Otro pez llamado Nemo, equals: " + p.equals(otro)); // true
        System.out.println("Otro pez llamado Nemo, ==: " + (p == otro));       // false
    }
}