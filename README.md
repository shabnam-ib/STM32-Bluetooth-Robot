# Bluetooth-controlled STM32 robot

**Shabnam Ibrahimli · Robotics internship at Mocyborg · 2026**

During my internship at Mocyborg, I worked on a small walking robot controlled from a phone over Bluetooth Low Energy (BLE). My focus was testing how the STM32 firmware translated commands from the phone into physical movements.

**[Download the full demonstration](https://github.com/shabnam-ib/STM32-Bluetooth-Robot/releases/download/v1.0/Movie.on.07.08.26.at.13.41.mov)** · 2 min 12 sec · Original MOV with sound · 199 MB

[![The STM32 robot on a workbench, with its display and leg mechanisms visible](prototype.jpg)](Mocyborg-Demo.mp4)

[Watch the 19-second movement test](Mocyborg-Demo.mp4)

In the short demo, the opening shot shows the legs moving up close. At 00:07, the camera switches to a wider view so you can follow the robot as it turns. The short demo plays at normal speed without audio.

## How I tested the robot

1. I used Keil µVision to build the firmware for the STM32 microcontroller.
2. I used ST-LINK to flash the firmware onto the board.
3. I connected to the robot from LightBlue on iOS and sent movement commands over BLE.
4. I compared each command with the direction the robot moved on the table.

## How a command becomes a movement

LightBlue lets you write a value to a Bluetooth characteristic. The robot's firmware interprets that value as a movement command. For example, to test a left turn, I sent the left-turn command and watched which way the front display rotated.

This gave me two separate checks when testing a movement. Could the phone communicate with the board? Did the robot move in the intended direction?

## What I would test next

I would mark a starting position on the table and repeat each turn from the same angle. Measuring the final heading after each run would show how consistently the robot turns and whether it behaves differently on the left and right.
