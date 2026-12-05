# PlantUML Code für das Sequenzdiagramm

```
@startuml
!pragma teoz true
skinparam sequence {
LifeLineBackgroundColor #cccccc
}
actor Benutzer as b
participant keyboard_teleop as key
participant motor_controller as mo
participant turtlebot3_bringup as tur

activate b
activate key
activate mo
activate tur

loop Mit 10Hz \nbis Stopptaste gedrückt wird
opt Bewegungstaste gedrückt
b->key: Bewegungstasten (Keyboard Input)
key->key: Geschwindigkeiten anhand der Tasteneingaben ändern
end
key->key: Geschwindigkeiten zu Twist Nachricht
key->mo: /cmd_vel_key: Twist
tur->mo: /scan: LaserScan

alt kein Hindernis innerhalb von ±30°,\nwelches näher als eingestellter Abstand ist
mo->mo: Geschwindigkeiten überprüfen (max parameter)\nund zu TwistStamped Nachricht
mo->tur: /cmd_vel: TwistStamped

else Hindernis innerhalb von ±30°,\nwelches näher als eingestellter Abstand ist\n und lin.x > 0
mo->mo: Geschwindigkeiten überprüfen (max parameter)\nLineare Geschwindigkeit auf 0 setzen,\nAngulare Geschwindigkeit bleibt\nund zu TwistStamped Nachricht
mo->tur: /cmd_vel: TwistStamped

else Hindernis innerhalb von ±30°,\nwelches näher als eingestellter Abstand ist\n und lin.x <= 0
mo->mo: Geschwindigkeiten überprüfen (max parameter)\nund zu TwistStamped Nachricht
mo->tur: /cmd_vel: TwistStamped
end
end

b->key: Stopptasten (Strg+C oder q) (Keyboard Input)
deactivate b
key->mo: /cmd_vel_key: Twist (lin.x = 0, ang.z = 0)
deactivate key
destroy key
mo->mo: Geschwindigkeit überprüfen (max parameter)\nund zu TwistStamped Nachricht
mo->tur: /cmd_vel: TwistStamped (lin.x = 0, ang.z = 0)

... keine Twist Nachricht auf /cmd_vel_key länger als Timeout...

mo->mo: Watchdog Stopp

mo->tur: /cmd_vel: TwistStamped (lin.x = 0, ang.z = 0)

deactivate mo
deactivate tur
@enduml
```