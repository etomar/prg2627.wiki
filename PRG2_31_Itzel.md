```java
//Itzel
//04/11/26
  /*
     * En un determinado comercio se realiza un descuento dependiendo del precio de
     * cada producto. Si el precio es inferior a 6 euros, no se hace descuento; si
     * es mayor o igual a 6 euros y menos que 60 euros, se hace un 5 por 100 de
     * descuento, y si es mayor o igual a 60 euros, se hace un 10 por 100 de
     * descuento. Hacer el algoritmo que lee el precio de un producto y nos calcula
     * y escribe su precio final
     */
    private static void Ejercicio31() {
        double precioFinal = 0;
        double precio;
        
        
        do {
            System.out.println("Introduzca el precio del producto: ");
             precio = tec.nextDouble();

        } while (precio <= 0);
        if (precio < 6) {
            precioFinal = precio;

        } else if (precio >= 6 && precio < 60) {
            precioFinal = precio - precio * 0.05;

        } else {
            precioFinal = precio - precio * 0.10;

        }
        System.out.printf("Precio final %.2f%n", precioFinal);
    }