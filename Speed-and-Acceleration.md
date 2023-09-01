# Speed and Acceleration

# Movement speed

Movement **speed** is stored in the `speed` variable. When moving as a normal cube, it starts at 4505 (`0x1199` in hex) and increases to a maximum of 8192 (**fullspeed**). The speed increase per tick (i.e. **acceleration**) depends on the number of steps taken since the last prism was collected. The variable `steps_since_last_prism` is set to 22 at the beginning of every level and is increased by one for every step taken. 
When collecting a prism, this variable is set to 0. Additionally, another variable called `prism_boost_timer` counts 100 ticks during which `steps_since_last_prism` is not increased. This timespan is called the **prism boost**.
Acceleration is calculated with the formula `floor(1023 - min(steps_since_last_prism, 22) * 45.36)`. It is currently unknown where the used constants come from.
Depending on whether the prism boost is active or not, the time required to reach fullspeed varies slightly:

| Steps since last prism | Acceleration | Ticks until fullspeed (with prism boost) | Seconds (real time) (called acceleration time) | Ticks until fullspeed (without prism boost) | Seconds (real time) (called acceleration time) |
|------------------------|--------------|------------------------------------------|------------------------------------------------|---------------------------------------------|------------------------------------------------|
| 0                      | 1023         | 4                                        | 0.13                                           | 4                                           | 0.13                                           |
| 1                      | 977          | 4                                        | 0.13                                           | 4                                           | 0.13                                           |
| 2                      | 932          | 4                                        | 0.13                                           | 4                                           | 0.13                                           |
| 3                      | 886          | 5                                        | 0.17                                           | 5                                           | 0.17                                           |
| 4                      | 841          | 5                                        | 0.17                                           | 5                                           | 0.17                                           |
| 5                      | 796          | 5                                        | 0.17                                           | 5                                           | 0.17                                           |
| 6                      | 750          | 5                                        | 0.17                                           | 5                                           | 0.17                                           |
| 7                      | 705          | 6                                        | 0.2                                            | 6                                           | 0.2                                            |
| 8                      | 660          | 6                                        | 0.2                                            | 6                                           | 0.2                                            |
| 9                      | 614          | 7                                        | 0.23                                           | 7                                           | 0.23                                           |
| 10                     | 569          | 7                                        | 0.23                                           | 7                                           | 0.23                                           |
| 11                     | 524          | 8                                        | 0.27                                           | 8                                           | 0.27                                           |
| 12                     | 478          | 8                                        | 0.27                                           | 8                                           | 0.27                                           |
| 13                     | 433          | 9                                        | 0.3                                            | 9                                           | 0.3                                            |
| 14                     | 387          | 10                                       | 0.33                                           | 10                                          | 0.33                                           |
| 15                     | 342          | 11                                       | 0.37                                           | 12                                          | 0.4                                            |
| 16                     | 297          | 13                                       | 0.43                                           | 14                                          | 0.47                                           |
| 17                     | 251          | 15                                       | 0.5                                            | 17                                          | 0.57                                           |
| 18                     | 206          | 18                                       | 0.6                                            | 24                                          | 0.8                                            |
| 19                     | 161          | 23                                       | 0.77                                           | 63                                          | 2.1                                            |
| 20                     | 115          | 33                                       | 1.1                                            | 103                                         | 3.43                                           |
| 21                     | 70           | 53                                       | 1.77                                           | 130                                         | 4.33                                           |
| 22 and higher          | 25           | 148                                      | 4.93                                           | 148                                         | 4.93                                           |

[[/images/SpeedAndAcceleration/fullspeed.png|]]

Notice the significant increase of acceleration time around 20 steps after the last prism has been collected. This leads to the noticeable slow-down of the cube after moving some time without collecting a prism.

# Cube angle

(*Some of the constants mentioned here are guessed through experimenting and have not yet been found in the game’s code. The only value that has been found so far is the number 61440 (`0xF000` in hex) which is not directly used anywhere, but lead to the assumption that multiples of 4096 (`0x1000`) are used for all constants.)

The cube moves by rolling from one side to another. How fast the cube rolls depends on its `speed`. The `angle` variable controls the angle between the cube and the ground, ranging from 0 (0°) to 126976* **(`0x1F000`) (~90°). When movement is started, `angle` is set to 4096 and another variable `angle_speed` is set to 0. To simulate a gravity force that pulls the cube downwards, the constant `GRAVITY` is used, which is always set to 2457 (`0x999`).
The following instructions are then performed on every tick:

1. Increase `angle_speed` by the current value of `speed`.
2. Apply gravity by
    - subtracting `GRAVITY` from `angle_speed` if `angle` is smaller than 57344* (`0xE000`) (~45°). This is the case when the cube inclines (i.e. has to work against gravity).
    - adding `GRAVITY` to `angle_speed` if `angle` is greater than 57344* (`0xE000`) (~45°). This is the case when the cube declines (i.e. has gravity supporting its motion).
    
    This Instruction leads to a slow incline and a fast decline of the cube.
3. Increase `angle` by `angle_speed`.
4. If `angle` is greater than 126976 (~90°): The cube has moved one step. Reset its variables for its next step by
    1. dividing `angle_speed` by 10.
    2. setting `angle` to 0.

Note: Instruction 1 shows that `speed` does not directly correspond to the number of steps per seconds.

# Climbing

When climbing, the cube moves one block upwards and one block in its moving direction. Therefore, its movement is split into two parts:

1. During the upwards movement, no acceleration is added to `speed`. Additionally, `GRAVITY` is always subtracted from `angle_speed` since the cube has to work against gravity the entire time. When `angle` is greater than 126976, `angle` is set to 4096 for the second movement. `angle_speed` is not changed.
2. The other movement proceeds the same as a normal movement, the only difference being that `angle_speed` does not start at 0.

# Minicube

When moving as a minicube, `speed` is instantly set to 16384 with no acceleration. With such a high speed, it is possible that `angle_speed` becomes greater than 45056* (`0xB000`), in which case it is not increased by `speed` anymore.

Minicube movement also shows that `speed` is not proportional to the amount of steps per seconds: Normal cube movement at 8192 speed takes 6 ticks per step, while minicube movement at 16384 speed takes 4 ticks per step.
Since the minicube has to complete three steps per block, moving as a normal cube with fullspeed is twice as fast as moving as a minicube:

|                 | Normal Cube | Minicube |
|-----------------|-------------|----------|
| Speed           | 8192        | 16384    |
| Ticks per step  | 6           | 4        |
| Steps per block | 1           | 3        |
| Ticks per block | 6           | 12       |

# Simulation

Using all this information, we can write a program that simulates movement in EDGE:

```python
GRAVITY = 2457 # 0x999
START_SPEED = 4505 # 0x1199
MINICUBE_SPEED = 16384
START_ANGLE = 4096
SPEED_LIMIT = 8192
ANGLE_SPEED_LIMIT = 45056 # 0xB000, guessed, higher values are only possible with minicube
UNKNOWN_INT = 61440 # 0xF000, found in game's code
ANGLE_THRESHOLD_GRAVITY = 57344 # 0xE000
ANGLE_THRESHOLD_RESET = 126976 # 0x1F000, guessed through experimenting

columns = 'Tick Steps Accel Speed ASpeed  Angle'

def simulate(ticks, steps_since_last_prism, const_speed=None, climbing=False, minicube=False):
	speed = START_SPEED
	angle_speed = 0
	angle = START_ANGLE
	
	print(columns)
	for i in range(ticks):
		acceleration = int(1023 - min(22, steps_since_last_prism) * 45.36) if not climbing else 0

		if const_speed is None:
			speed = min(speed + acceleration, SPEED_LIMIT) if not minicube else MINICUBE_SPEED
		else:
			speed = const_speed
		
		if angle_speed < ANGLE_SPEED_LIMIT:
			angle_speed += speed

		if angle > ANGLE_THRESHOLD_GRAVITY and not climbing:
			angle_speed += GRAVITY
		else:
			angle_speed -= GRAVITY

		angle += angle_speed
		
		if angle > ANGLE_THRESHOLD_RESET:
			if not climbing:
				angle_speed //= 10
				angle = 0
			else:
				angle = 4096
				climbing = False
			
			steps_since_last_prism += 1
		print(f'{i:4d} {steps_since_last_prism:5d} {acceleration:5d} {speed:5d} {angle_speed:6d} {angle:6d}')
```

Using the `const_speed` parameter, we can fix `speed` to a set value, avoid any acceleration and thereby measure the ticks per step depending on `speed`, which can then be used to calculate the steps per second. Shown here is a condensed version of the full data which can be found [here](https://github.com/robin-mu/EDGE/blob/main/Documents/speed.csv). 

| Speed (without acceleration) | Angle speed | Ticks per Step | Steps per Second |
|------------------------------|-------------|----------------|------------------|
| 2458-2467                    | 1-10        | 26             | 1.15             |
| 2468-2479                    | 11-22       | 25             | 1.2              |
| 2480-2494                    | 23-37       | 24             | 1.25             |
| 2495-2512                    | 38-55       | 23             | 1.3              |
| 2513                         | 56          | 22.5           | 1.33             |
| 2514-2529                    | 57-72       | 22             | 1.36             |
| 2530-2532                    | 73-75       | 22.33          | 1.34             |
| 2533-2536                    | 76-79       | 22.5           | 1.33             |
| 2537-2547                    | 80-90       | 21             | 1.43             |
| 2548-2550                    | 91-93       | 21.33          | 1.41             |
| 2551                         | 94          | 21.5           | 1.4              |
| 2552-2553                    | 95-96       | 21.66          | 1.39             |
| 2554                         | 97          | 21.75          | 1.38             |
| 2555-2559                    | 98-102      | 22             | 1.36             |
| 2560-2566                    | 103-109     | 21             | 1.43             |
| 2567-2568                    | 110-111     | 20             | 1.5              |
| 2569                         | 112         | 20.4           | 1.47             |
| 2570                         | 113         | 20.5           | 1.46             |
| 2571                         | 114         | 20.6           | 1.46             |
| 2572-2584                    | 115-127     | 21             | 1.43             |
| 2585-2617                    | 128-160     | 20             | 1.5              |
| 2618                         | 161         | 19.5           | 1.54             |
| 2619                         | 162         | 19.33          | 1.55             |
| 2620-2655                    | 163-198     | 19             | 1.58             |
| 2656                         | 199         | 18.75          | 1.6              |
| 2657-2658                    | 200-201     | 18.5           | 1.62             |
| 2659-2704                    | 202-247     | 18             | 1.67             |
| 2705-2707                    | 248-250     | 17.5           | 1.71             |
| 2708-2766                    | 251-309     | 17             | 1.76             |
| 2767-2770                    | 310-313     | 16.5           | 1.82             |
| 2771-2846                    | 314-389     | 16             | 1.88             |
| 2847                         | 390         | 15.67          | 1.91             |
| 2848-2851                    | 391-394     | 15.5           | 1.94             |
| 2852                         | 395         | 15.33          | 1.96             |
| 2853-2952                    | 396-495     | 15             | 2                |
| 2953                         | 496         | 14.67          | 2.04             |
| 2954-2959                    | 497-502     | 14.5           | 2.07             |
| 2960                         | 503         | 14.33          | 2.09             |
| 2961-3078                    | 504-621     | 14             | 2.14             |
| 3079-3084                    | 622-627     | 13.67          | 2.19             |
| 3085-3104                    | 628-647     | 13.5           | 2.22             |
| 3105-3106                    | 648-649     | 13.33          | 2.25             |
| 3107-3204                    | 650-747     | 13             | 2.31             |
| 3205                         | 748         | 12.75          | 2.35             |
| 3206-3211                    | 749-754     | 12.67          | 2.37             |
| 3212-3277                    | 755-820     | 12.5           | 2.4              |
| 3278-3284                    | 821-827     | 12.33          | 2.43             |
| 3285                         | 828         | 12.25          | 2.45             |
| 3286-3405                    | 829-948     | 12             | 2.5              |
| 3406-3413                    | 949-956     | 11.67          | 2.57             |
| 3414-3449                    | 957-992     | 11.5           | 2.61             |
| 3450-3456                    | 993-999     | 11.33          | 2.65             |
| 3457                         | 1000        | 11.25          | 2.67             |
| 3458-3712                    | 1001-1255   | 11             | 2.73             |
| 3713-3714                    | 1256-1257   | 10.67          | 2.81             |
| 3715-3736                    | 1258-1279   | 10.5           | 2.86             |
| 3737                         | 1280        | 10.34          | 2.9              |
| 3738-3739                    | 1281-1282   | 10.33          | 2.9              |
| 3740-4174                    | 1283-1717   | 10             | 3                |
| 4175-4178                    | 1718-1721   | 9.67           | 3.1              |
| 4179-4213                    | 1722-1756   | 9.5            | 3.16             |
| 4214-4216                    | 1757-1759   | 9.33           | 3.22             |
| 4217-4710                    | 1760-2253   | 9              | 3.33             |
| 4711                         | 2254        | 8.75           | 3.43             |
| 4712-4723                    | 2255-2266   | 8.67           | 3.46             |
| 4724-4844                    | 2267-2387   | 8.5            | 3.53             |
| 4845-4856                    | 2388-2399   | 8.33           | 3.6              |
| 4857                         | 2400        | 8.25           | 3.64             |
| 4858-5401                    | 2401-2944   | 8              | 3.75             |
| 5402-5403                    | 2945-2946   | 7.75           | 3.87             |
| 5404-5417                    | 2947-2960   | 7.67           | 3.91             |
| 5418-5567                    | 2961-3110   | 7.5            | 4                |
| 5568-5582                    | 3111-3125   | 7.33           | 4.09             |
| 5583-5584                    | 3126-3127   | 7.25           | 4.14             |
| 5585-6497                    | 3128-4040   | 7              | 4.29             |
| 6498                         | 4041        | 6.8            | 4.41             |
| 6499-6508                    | 4042-4051   | 6.75           | 4.44             |
| 6509-6583                    | 4052-4126   | 6.67           | 4.5              |
| 6584                         | 4127        | 6.6            | 4.55             |
| 6585-6662                    | 4128-4205   | 6.5            | 4.62             |
| 6663-6682                    | 4206-4225   | 6.33           | 4.74             |
| 6683-6684                    | 4226-4227   | 6.25           | 4.8              |
| 6685-8191                    | 4228-5734   | 6              | 5                |

[[/images/SpeedAndAcceleration/ticks_per_step.png]]

[[/images/SpeedAndAcceleration/steps_per_second.png]]

Some interesting observations with this data:

- Although movement always starts with a speed of 4505, the lowest possible speed that still results in any movement is 2458 since for all lower values `angle_speed` would become negative after `GRAVITY` is subtracted.
- Without any acceleration, movement with the starting speed of 4505 leads to an `angle_speed` of 2048, which could be a reason why the respective values for the starting speed and `GRAVITY` have been chosen.
- Since the first step of any movement starts with an `angle_speed` of 0, but every other step starts with a higher value (1/10 of the value before the previous step was finished), the first step can take significantly longer than all other steps for small speeds. E.g. with a speed of 2458, the first step takes 330 ticks, the second step 28, the third 27, and all other steps 26 ticks. These higher values are excluded when calculating the average ticks per step, but are mentioned in the "First ticks per step" column in the full table.
- Sometimes, the ticks per step oscillate between two or more values. In this case, only the average is mentioned.
- For some speeds between 2510 and 2580, a higher speed leads to a higher ticks per step, even though it should be lower:

[[/images/SpeedAndAcceleration/ticks_per_step_higher.png]]

[[/images/SpeedAndAcceleration/max_angle_gravity.png]]

[[/images/SpeedAndAcceleration/max_angle_reset.png]]

# Memory Pointers and Offsets

| Variable                 | Type    | Pointer and Offsets        |
|--------------------------|---------|----------------------------|
| `speed`                  | 4 Bytes | `edge.exe+1F9064, 34, 148` |
| `steps_since_last_prism` | 4 Bytes | `edge.exe+1F9064, 34, 160` |
| `prism_boost_timer`      | 4 Bytes | `edge.exe+1F9064, 34, 168` |
| `angle_speed`            | 4 Bytes | `edge.exe+1F9064, 34, 144` |
| `angle`                  | 4 Bytes | `edge.exe+1F9064, 34, 140` |