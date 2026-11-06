```java
public static void eje6()
    {
        final int HORAS = 24;
        final int MINUTOS = 60;
        final int SEGUNDOS = 60;

        System.out.println("ingrese las horas");
        int horas = tec.nextInt();

        System.out.println("ingrese los minutos");
        int minutos = tec.nextInt();

        System.out.println("ingrese los segundos");
        int segundos = tec.nextInt();

        segundos++;

        if(segundos == SEGUNDOS)
        {
            segundos = 0;
            minutos ++;
        }

        if (minutos == MINUTOS)
        {
            minutos = 0;
            horas ++;
        }

        if (horas == HORAS)
        {
            horas = 0;
        }

        System.out.printf("Un segundo después serán las %02d:%02d:%02d%n", horas, minutos, segundos);

    }
```