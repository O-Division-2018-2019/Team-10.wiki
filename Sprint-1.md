# Sprint 1
## Building phase
## Subsystem name: cleaning and polishing
## Fabrication Plan
 |Part |Off-the shelf part |Type of material|Fabrication process needed|approximate time required for fabrication|
  |-----|-------------------|----------------|--------------------------|------------------------------------------|
 |1    |Rack            | Plastic Fibre|     ---        |       ---                 |
 |2    |Penion     | Plastic Fibre |    ---             |      ---                  |
 |3    |Shoe Brush | Soft Bristles |       ---           |       ---                |
|4   |Dummy shaft |                 |       ---          |       ---                 |
|5   |Relay Module |               |                     |                          |
|6  |DC Geared Motor|              |                     |                          |
|7  |Micro servo Motor|            |                    |                         |
|8  |Housing         |Acrylic Sheet   | Laser Cutting |10 minutes           |
### Interaction aspects details after building
    Subsystem 1
|          | Subsystem 2  |  Subsystem 3  |
|----------|--------------|---------------|
|Energy interaction|       no       |    no           |
|Data interaction  |       yes         |    yes             |
|Material interaction|       yes       |    no              |
|Spatial interaction |      no          |   no              |

Explanation: There is a data interaction between subsystem 1 and 2 since after the shoe is sensed by the ultrasonic sensor the cleaning and polishing process should start automatically and hence there is a data interaction.there is a material interaction because the shoe that is sensed in the subsystem 2  should be handed over to subsystem 1 so that the cleaning and polishing process can start.there is a data interaction between subsystem 1 and 3 because after the cleaning and polishing process is completed  the notifier subsystem should notify the user  that the process is completed and when the polishing process is going on there is a data interaction between subsystem 1 and 3 because
                    