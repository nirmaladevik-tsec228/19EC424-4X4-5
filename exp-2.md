# EXP No. 02  *Flashing of LEDs with LPC1768*

*DATE :*  
*REG NO.:*  

---

## AIM  
To interface and toggle the LED with ARM LPC1768 microprocessor.           

---

## COMPONENTS REQUIRED  

*Hardware*  
- ARM LPC1768  
- LED  

*Software*  
- Keil MicroVision 4.0 IDE  

---

## PROCEDURE  
1. Open the Keil software and select *New µVision Project* from Project Menu.  
2. Browse to your project folder, provide the project name, and click on *Save*.  
3. A new pop-up *Select Device for Target* opens. Select the controller *(NXP: LPC1768)* from NXP and click *OK*.  
4. Since LPC1768 needs the startup code, click *Yes* to include the *LPC17xx Startup file*.  
5. Create a new file: *File → New* and write the program.  
6. Save the file as *main.c* (example: abc.c).  
7. Right-click *Target* → Add suitable files to Source Group 1 and Header.  
   - Add: main.c, system_LPC17xx.c  
8. Build the project and fix any compiler errors/warnings.  
9. To generate a .bin file:  
   - Right-click *Target Options* → select option for generating .bin file.  
   - Set *IROM1 start address = 0x2000*. (Bootloader stored from 0x0000 – 0x2000, so application should start from 0x2000).  
10. Generate .bin file from .axf file:  
    
    fromelf --bin projectname.axf --output filename.bin
    
11. Go to *C/C++ → Include Paths → Desktop (00-libfiles)*.  
12. Rebuild → .bin file is generated in the project folder.  

---

## ADD FILES  

*Target1 → Source Group 1*  
- Startuplpc17xx.s  
- delay.c  
- gpio.c  
- system_lpc17xx.c  
- main.c  

*Header Files*  
- delay.h  
- gpio.h  
- stdutils.h  

---

## PIN DIAGRAM  

*Pin Used:* P1[23] / MCFB1 / PWM1[4] / MISO0  

- *I/O P1[23]* — General purpose digital input/output  
- *I MCFB1* — Motor control PWM channel 1, Encoder Interface PHB input  
- *O PWM1[4]* — Pulse Width Modulator 1, channel 4 output  
- *I/O MISO0* — Master In Slave Out for SSP0  
![EXP2](https://github.com/user-attachments/assets/e92cf758-9eca-4170-a429-545f081c4132)

---

## CIRCUIT DIAGRAM  
![EXP2M](https://github.com/user-attachments/assets/9207797d-9ede-4015-8080-47ef85a5c4a4)


---

## PROGRAM  

```c
#include <lpc17xx.h>
#include "delay.h"   // User defined library containing delay routines
#include "gpio.h"

#define LED P1_29    // LED is connected to P1.29

/* start the main program */
int main() {
    SystemInit();    // Clock and PLL configuration

    GPIO_PinFunction(LED, PINSEL_FUNC_0);   // Configure Pin for GPIO
    GPIO_PinDirection(LED, OUTPUT);         // Configure pin as OUTPUT
    GPIO_PinWrite(LED, LOW);

    while (1) {
        // Turn On LED and wait for 100ms
        GPIO_PinWrite(LED, HIGH);
        DELAY_ms(100);

        // Turn Off LED and wait for 100ms
        GPIO_PinWrite(LED, LOW);
        DELAY_ms(100);
    }
}

---

## RESULT:
Thus a LED is interfaced with ARM LPC1768 microprocessor and its blinking was verified successfully.
