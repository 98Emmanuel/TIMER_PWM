STM32 PWM LED Fading using TIM4








📌 Project Overview

This project demonstrates Pulse Width Modulation (PWM) using TIM4 Channel 1 on an STM32 microcontroller to create a smooth LED fading (breathing) effect.

The LED brightness gradually increases and decreases by dynamically adjusting the PWM duty cycle.

This project is ideal for learning:

STM32 Timer configuration

PWM signal generation

Duty cycle manipulation

Basic embedded timing control

⚙️ Hardware Requirements

STM32 Development Board

LED

Current limiting resistor (220Ω recommended)

Connecting wires

🧠 How It Works

The system clock is configured using HSI + PLL.

TIM4 is initialized in PWM Mode 1.

PWM starts on Channel 1.

The duty cycle is gradually:

Increased from 0 → 255

Decreased from 255 → 0

This creates a smooth LED fade effect.

The cycle repeats 10 times before entering the infinite loop.

🕒 Timer Configuration (TIM4)
Parameter	Value
Prescaler	0
Counter Mode	Up
Period (ARR)	255
PWM Mode	PWM1
Channel	TIM_CHANNEL_1
Clock Source	Internal
🔎 PWM Resolution

Since the period is set to 255, this gives an 8-bit resolution:

0 → 0% duty cycle (LED OFF)

255 → 100% duty cycle (LED fully ON)

💡 Core PWM Logic

PWM is started with:

HAL_TIM_PWM_Start(&htim4, TIM_CHANNEL_1);


Brightness is controlled using:

__HAL_TIM_SET_COMPARE(&htim4, TIM_CHANNEL_1, value);


Fade effect:

for (int i = 0; i < 255; i++) {
    __HAL_TIM_SET_COMPARE(&htim4, TIM_CHANNEL_1, i);
    HAL_Delay(5);
}

for (int i = 255; i > 0; i--) {
    __HAL_TIM_SET_COMPARE(&htim4, TIM_CHANNEL_1, i);
    HAL_Delay(5);
}

📂 Project Structure
Core/
 ├── Src/
 │    └── main.c
 ├── Inc/
 │    └── main.h


Generated using STM32CubeMX and built with HAL drivers.

🚀 How to Run

Open the project in STM32CubeIDE.

Build the project.

Flash it to your STM32 board.

Observe the LED fading effect.

📈 Possible Improvements

Use Timer Interrupts instead of HAL_Delay()

Implement continuous fading inside the infinite loop

Add brightness control via UART

Add user button to change fade speed

🎓 Learning Outcomes

After completing this project, you should understand:

How PWM works

How to configure STM32 timers

How to control duty cycle dynamically

Basic embedded timing concepts
