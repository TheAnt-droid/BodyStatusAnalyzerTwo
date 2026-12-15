# BodyStatusAnalyzerTwo
# Aurix TC275SB – Body Status Analyzer
## Hardware
Aurix TC275SB with Click Shield (CS), Environment 3 and Oximeter
5 click
## Goal
Use the given hardware to create a Body Status Analyzer
Function Description
Use the Project template where the UART (via USB) is already
implemented.
Use all three cores of the Aurix board. Core 1 communicates with the
Oximeter 5 click via I2C. Core 2 communicates with the Environment
3 click via SPI (use the CON 2 socket on the CS for SPI). Core 0 acts
as a supervisor. Core 0 and Core 1 can exchange data via a shared
memory (SM) as can Core 0 and Core 2. (There are two shared
memories, one for Core 0 and 1 and one for Core 0 and 2). When Core 0
has received a valid measurement form Core 1 and Core 2 it should
send the measured data to a PC via UART.
The shared memories must be protected. The core that uses the shared
memory must claim ownership before reading or writing the shared
memory and release it. Use a mutex to protect the memories.
## Relevant Files:
Custom UART files:
- UART.h
- UART.c

Use these files to expand UART functionality and add custom wrapper
function for function defined in IfxAsclin_Asc.h and IfxAsclin_Asc.c

Aurix UART files
- Asclin/Asc/IfxAsclin_Asc.h
- Asclin/Asc/IfxAsclin_Asc.c

UART functionality provided by Aurix. Used in the custom UART Files Aurix Interrupt files
- Cpu/Irq/IfxCpu_Irq.h
- Cpu/Irq/IfxCpu_Irq.c

Interrupt files (needed for UART communication)
Aurix Mutex files
- Cpu/Std/IfxCpu.h
- Cpu/Std/IfxCpu.c

Mutex functionality provided by the Aurix board

Aurix SPI Files are in the Folder
Libraries/ILLD/TC27D/QSPI

Aurix I2C Files are in the Folder
Libraries/ILLD/TC27D/I2C

Hint: You can find the Aurix files in the Project under
Libraries/iLLD/TC27D/Tricore/<PATH_TO_FILE>
i.e.: Libraries/iLLD/TC27D/Tricore/Asclin/Asc/IfxAsclin_Asc.h
## Hardware
Use CON 1 for I2C and CON 2 for SPI communication.
(CON 1 is not reliable for SPI communication.)
## Links
https://www.mikroe.com/environment-3-click
http://download.mikroe.com/documents/datasheets/BME688%20Datasheet.pdf
https://www.mikroe.com/oximeter-5-click
http://download.mikroe.com/documents/datasheets/MAX30102_datasheet.pdf

## Relevant Documents
- Aurix_Unleashed.pdf
- TC275SB_clickShield_PinLayout.pdf
- TC275SB_clickShield_Schematic.pdf
