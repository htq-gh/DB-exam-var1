CREATE OR REPLACE FUNCTION check_equip_type_id()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM equip_type WHERE equip_type_id = NEW.equip_type_id) THEN
        RAISE EXCEPTION 'Помилка: тип оснащення з id = % вже існує!', NEW.equip_type_id;
    END IF;
    RETURN NEW;
END;
$$;
