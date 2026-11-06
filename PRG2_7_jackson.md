```java
public static void eje7()
    {
        char letra;

        System.out.println("Ingrese su nota (I,s,B,N,S): ");
        letra = tec.nextLine().charAt(0);

        switch (letra)
        {
            case 'I':
                System.out.println("Insufciente");
                break;

            case 's':
                System.out.println("suficiente");
                break;

            case 'B':
                System.out.println("Bueno");
                break;

            case 'N':
                System.out.println("Notable");
                break;

            case 'S':
                System.out.println("Superior");
                break;

            default:
                System.out.println("ERROR: valor invalido");
                break;
        }

    }
```