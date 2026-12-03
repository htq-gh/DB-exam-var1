```mermaid
graph TD

    classDef operation stroke-dasharray:5 5,stroke-width:0.5px,fill:none

    node1((equip_type)) --> node2(("▷◁"))
    node3((equip)) --> node2
    node2 -.- com1["equip_type.equip_type_id = equip.equip_type_id"]:::operation
    node2 --> node4((t1))

    node4 --> node5((σ))
    node5 -.- com2["equip.equip_type_id IS NULL"]:::operation
    node5 --> node6((t2))

    node6 --> node7((π))
    node7 -.- com3["equip_type_id, type_name"]:::operation
    node7 --> node8((t3))
