O projeto é um monolito separado por módulos, sendo um misto de Hexagonal architecture com clean architecture.

## Stack

A stack utilizada possui kotlin, spring framework, postgresql e docker.

## Módulos

Cada módulo é independente um do outro e se comunicam através de eventos ou por interfaces. Os módulos existentes são:

![image](https://github.com/user-attachments/assets/07027f42-e3d3-4c0a-9a59-c6fc8c1b3e78)

## Camadas

Os módulos foram separados em camadas e cada camada deve respeitar a hierarquia de dentro para fora, ou seja, o domain não deve conhecer nada além dele mesmo, o application deve conhecer ele mesmo e o domain e assim por diante. Caso seja necessário utilizar algo de uma camada superior, deve ser feito através de interfaces e adaptadores.

![image](https://github.com/user-attachments/assets/0c9d731d-9a06-45f5-8b29-33093405e256)

