# Proyecto Tragamonedas

## Descripción del Proyecto
Tragamonedas v2.0 es un simulador interactivo de un juego de tragamonedas  desarrollado en Java y ejecutalbe por consola. El jugador inicia con un saldo base y puede realizar apuestas mientras tenga fondos disponibles. En cada jugada, el sistema genera y muestra aleatoriamente los valores de las ruedas simulando una máquina real. Si el jugador obtiene una combinación ganadora, obtiene un premio que se suma a su saldo; de lo contrario, pierde la apuesta. El juego finaliza cuando el saldo llega a $0 o cuando el jugador decide retirarse ingresando una apuesta de $0.

El proyecto incluye un directorio `/docs` con diagramas de clases PlantUML que documentan el diseño y la arquitectura del sistema, incluyendo una versión original y una versión corregida con la lógica de negocio refactorizada.

## Autor
- Vicente Figueroa.

## Instrucciones de Ejecución

Para compilar y ejecutar este proyecto desde una terminal o consola de comandos, sigue estos pasos:

1. **Abrir la terminal** y navegar a la carpeta raíz del proyecto (`tragamonedas/`).

2. **Compilar el código fuente**:
   Ejecuta el siguiente comando para compilar todas las clases dentro de un directorio de salida llamado `out`:
   ```bash
   javac -d out -sourcepath src src/cl/ucn/disc/ads/tragamonedas/TheMain.java
   ```

3. **Ejecutar el programa**:
   Una vez compilado, puedes iniciar el juego ejecutando la clase principal:
   ```bash
   java -cp out cl.ucn.disc.ads.tragamonedas.TheMain
   ```

4. **Interacción**:
   El sistema te dará la bienvenida y te solicitará tu saldo inicial. A partir de ahí, solo tienes que ingresar cuánto deseas apostar en cada ronda o ingresar `0` para salir y retirar tu saldo.

