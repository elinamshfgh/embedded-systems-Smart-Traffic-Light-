| State Name             |                       | Inputs                          | Outputs                                      | Next State                |
|------------------------|--------------------------|----------------------------------|----------------------------------------------|---------------------------|
| Normal_Green           | سبز عادی                | timer                            | Car: Green ON, Yellow OFF, Red OFF           | Normal_Yellow             |
| Normal_Yellow          | زرد هشدار               | timer                            | Car: Green OFF, Yellow ON, Red OFF           | Normal_Red                |
| Normal_Red             | قرمز توقف               | timer                            | Car: Green OFF, Yellow OFF, Red ON           | Normal_Green              |
| Flashing_Yellow        | زرد چشمک‌زن             | control_flag                     | Car: Yellow Blinking                         | Normal_Green              |
| Flashing_Red           | قرمز چشمک‌زن            | control_flag                     | Car: Red Blinking                            | Normal_Red                |
| Pedestrian_Off         | عابر خاموش              | no_button                        | Pedestrian: Red ON                           | Normal_Green              |
| Pedestrian_On          | عابر روشن               | pedestrian_button                | Pedestrian: Green ON, Car: Red ON            | Normal_Red                |
| Manual_Override        | کنترل دستی              | manual_switch                    | As Set by Operator                           | Normal_Green              |


این جدول شامل حالت‌های اصلی سیستم چراغ راهنمایی هوشمند است که برای کنترل وضعیت چراغ خودرو و عابر در شرایط مختلف طراحی شده‌اند. ساختار حالت‌ها به‌گونه‌ای تنظیم شده که رفتار سیستم در حالت‌های عادی، چشمک‌زن و عبور عابر به‌صورت دقیق و قابل‌پیاده‌سازی مشخص باشد.



    ///stateDiagram-v2
    [*] --> Normal_Green

    Normal_Green --> Normal_Yellow: timer
    Normal_Yellow --> Normal_Red: timer
    Normal_Red --> Normal_Green: timer

    Normal_Green --> Flashing_Yellow: control_flag
    Flashing_Yellow --> Normal_Green: reset

    Normal_Red --> Flashing_Red: control_flag
    Flashing_Red --> Normal_Red: reset

    Normal_Green --> Pedestrian_On: pedestrian_button
    Pedestrian_On --> Normal_Red: timer

    Normal_Red --> Pedestrian_Off: no_button
    Pedestrian_Off --> Normal_Green: timer

    Normal_Green --> Manual_Override: manual_switch
    Normal_Yellow --> Manual_Override: manual_switch
    Normal_Red --> Manual_Override: manual_switch
    Flashing_Yellow --> Manual_Override: manual_switch
    Flashing_Red --> Manual_Override: manual_switch
    Pedestrian_On --> Manual_Override: manual_switch
    Pedestrian_Off --> Manual_Override: manual_switch///

    Manual_Override --> Normal_Green: reset

    

   <img width="5294" height="4295" alt="Mermaid Flow Flow-2026-10-20-223627" src="https://github.com/user-attachments/assets/dad8307f-ee2f-41d2-95ac-64b2a3b9ef5c" />
