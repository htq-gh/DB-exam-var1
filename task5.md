```mermaid
graph TD

    classDef operation stroke-dasharray:5 5,stroke-width:0.5px,fill:none

    node1(("Кімната<br/>(root)")) --> node2(("Кімната-оснащення"))
    node1 -.- com1["ідКімнати, номерКімнати, поверх, площа, місткість"]:::operation

    node2 --> node3(("Оснащення"))
    node2 -.- com2["ідКімнати, ідОснащення"]:::operation

    node3 --> node4(("Тип"))
    node3 -.- com3["ідОснащення, ідТипу, назва"]:::operation

    node4 -.- com4["ідТипу, назва"]:::operation
