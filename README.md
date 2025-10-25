```mermaid
flowchart TB
  %% Nodes
  DT[Desired Temperature] -->|set point| CMP[Comparator]
  CMP -->|error| CTRL[Controller]
  CTRL -->|control signal| ACT[Actuator]
  ACT -->|power| HEA[Heater]
  HEA -->|heat| ROOM[Room]

  %% Feedback loop (sensor)
  ROOM --> TS[Temperature Sensor]
  TS -->|measured temp| CMP

  %% Cosmetic
  classDef main fill:#f8f9fa,stroke:#333,stroke-width:1px;
  class DT,CMP,CTRL,ACT,HEA,ROOM,TS main;

