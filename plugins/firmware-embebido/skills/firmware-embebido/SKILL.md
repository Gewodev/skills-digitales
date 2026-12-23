---
name: firmware-embebido
description: Desarrolla, depura y revisa firmware para microcontroladores y placas como ESP32, Arduino, STM32, RP2040 y nRF, con Arduino, PlatformIO, ESP-IDF, Zephyr o FreeRTOS. Usar para drivers, sensores, pines, I2C, SPI, UART, bajo consumo, OTA, reinicios, watchdog, particiones o memoria.
---

# Firmware embebido

## Antes de escribir código

Averigua en el proyecto (`platformio.ini`, `sdkconfig`, `CMakeLists.txt`, `prj.conf`, `.ino`) o pregunta en un solo mensaje:

- Placa y chip exactos, con variante y memoria (un ESP32-S3 no es un ESP32-C3).
- Framework y versión; las API cambian entre versiones mayores.
- Pines usados, alimentación, voltaje lógico y componentes conectados.

Los pines, registros y límites eléctricos salen de la hoja de datos o del código existente, no de la memoria. Si no puedes comprobar uno, dilo.

## Al diseñar

- Revisa conflictos: pines de arranque, los que usa la flash o PSRAM, buses compartidos y direcciones I2C repetidas.
- Interrupciones cortas: marca o encola, y procesa fuera. Protege los datos compartidos entre ISR, tareas y núcleos.
- Tiempos sin bloqueo (temporizadores o tareas) en vez de esperas largas. Dimensiona la pila y mide lo que queda.
- Evita reservar memoria dinámica de forma repetida en equipos que no se reinician.
- Toda espera de hardware o de red tiene tiempo límite y una salida segura. Define el estado de los actuadores al arrancar, al fallar y al reiniciarse por watchdog.
- Separa la lógica del acceso al hardware para probarla en el PC.
- Credenciales fuera del repositorio. OTA con verificación de firma o hash y vuelta a la versión anterior.

## Al depurar

1. Clasifica: no compila, no graba, no arranca, se reinicia o funciona a ratos.
2. Lee el motivo del reinicio y decodifica el volcado con el `.elf` de esa misma compilación.
3. Descarta alimentación, masa común, niveles de 3,3 y 5 V y resistencias pull-up antes de reescribir código.
4. Reduce a un programa mínimo por periférico y cambia una sola cosa cada vez.

| Síntoma | Sospechosos habituales |
|---|---|
| Se reinicia al activar la radio o un motor | Caída de tensión, falta de condensador, fuente débil |
| I2C no responde | Dirección, pull-ups, pines invertidos, voltaje |
| Falla tras horas | Fuga o fragmentación de memoria, desbordamiento de contador, reconexión |
| Texto ilegible en serie | Velocidad distinta, reloj mal configurado |

## Comprobar

Compila siempre para la placa real y revisa avisos y uso de flash y RAM. Prueba la lógica en el PC o en simulador si el proyecto lo permite.

Pide confirmación antes de grabar una placa, borrar la flash o cambiar particiones. Los eFuses, el arranque seguro y el cifrado de flash pueden ser irreversibles: explícalo antes. Con red eléctrica, baterías de litio, calor o motores, señala el riesgo físico y no dependas solo del software para la seguridad.

Que compile no demuestra que funcione en el hardware. Entrega los pasos para probarlo en la placa y el resultado esperado.
