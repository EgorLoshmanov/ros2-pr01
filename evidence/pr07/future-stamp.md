# Исправление: команда со штампом из будущего

Коммит реализации `18dc2c1ba504659b7c532d67692640444fb6e738`.

До исправления `drive_adapter` отклонял только команды старше 0,25 с. Штамп
позже часов адаптера давал отрицательный возраст и проходил проверку. Например,
нода без `use_sim_time:=true` ставит в `/drive/safe` настенное время, и защита
от запоздавших команд для неё фактически отключалась. Теперь штамп, который
опережает часы адаптера больше чем на 0,25 с, даёт нулевой `Twist` и причину
`future_stamp`. Небольшое опережение из-за рассинхронизации часов разных нод
допускается.

## Прямой вызов `convert_drive` при времени адаптера 100 с

| Штамп команды | До (`48f2d99`) | После (`18dc2c1`) |
|---|---|---|
| возраст 0,10 с | принята, `linear.x=0.50` | принята, `linear.x=0.50` |
| возраст 0,30 с | `stale` | `stale` |
| 160 с, из будущего | принята, `linear.x=0.50` | `future_stamp` |
| 1 796 932 000 с, настенное время | принята, `linear.x=0.50` | `future_stamp` |

Тесты `test_rejected_command_is_zero` (два новых случая `future_stamp`) и
`test_small_clock_lead_is_accepted` закрепляют это поведение; результаты в
[tests.txt](tests.txt).

## Живая проверка в Gazebo

Чистый клон ветки `pr07` на `18dc2c1`, ROS 2 Lyrical, `ROS_DOMAIN_ID=107`,
`ros2 launch course_simulation simulation.launch.py headless:=true namespace:=robot_a`.
Время симуляции в момент первой команды — меньше 1 с.

```text
$ ros2 topic pub --once /drive/safe ... stamp.sec=1796932000 (wall clock), speed=0.5
/vehicle/drive_reject_reason:
  data: future_stamp
/vehicle/gz_cmd_vel linear:
  x: 0.0
  y: 0.0
  z: 0.0
log:       1 Rejected safe drive command: future_stamp
$ ros2 run course_simulation test_drive_source --ros-args -p use_sim_time:=true -p speed:=0.5 -p steering_angle:=0.0 -p duration:=3.0
/vehicle/gz_cmd_vel linear during fresh commands:
  x: 0.5
  y: 0.0
  z: 0.0
odom before: -0.0000 0.0000  after: 1.3307 0.0000
odom displacement: 1.331 m
log after fresh run:       1 Rejected safe drive command: future_stamp
```

Команда с настенным временем отклонена, в Gazebo ушла нулевая скорость. Свежие
команды по-прежнему проходят: машина проехала 1,331 м, других отказов не было.
