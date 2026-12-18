
START
SET computers = ["Available", "Occupied", "Available", "Available"]
SET available_count = 0

FOR each computer IN computers
    IF computer = "Available" THEN
        DISPLAY "Computer is Available"
        available_count = available_count + 1
    ELSE
        DISPLAY "Computer is Occupied"
    END IF
END FOR

DISPLAY available_count
STOP
