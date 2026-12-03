```mermaid
graph TD
    room["room"]
    equip["equipment"]

    r_num(("room_number"))
    r_floor(("floor"))
    r_area(("area"))
    r_cap(("capacity"))

    e_name(("name"))
    e_type(("type"))
    e_cond(("condition"))

    room --> r_num
    room --> r_floor
    room --> r_area
    room --> r_cap
    room --> equip

    equip --> e_name
    equip --> e_type
    equip --> e_cond
