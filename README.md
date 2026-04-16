# STM32 Timer Interrupt LED Blink

## 📌 Project Overview

This project demonstrates how to blink an LED using an STM32 timer interrupt.
The LED is toggled automatically inside the timer callback function instead of using `HAL_Delay()`.

```c
#define myled GPIO_PIN_5

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    HAL_GPIO_TogglePin(GPIOA, myled);
}
```

---

## ⚙️ Hardware Setup

| Component   | Connection         |
| ----------- | ------------------ |
| LED         | PA5                |
| STM32 Board | NUCLEO / STM32 MCU |

> PA5 is commonly connected to the onboard LED on many STM32 boards.

---

## 🧠 How It Works

1. Configure a timer (TIM2 / TIM3 / others).
2. Set Prescaler and Period.
3. Start timer interrupt mode:

```c
HAL_TIM_Base_Start_IT(&htim2);
```

4. When timer overflows, STM32 calls:

```c
HAL_TIM_PeriodElapsedCallback()
```

5. LED toggles ON/OFF automatically.

---

## ⏱ Example Timer Setting (1 Second Blink)

If clock = **80 MHz**

```text
Prescaler = 7999
Period    = 9999
```

Calculation:

```text
80,000,000 / (7999 + 1) = 10,000 Hz
10,000 / (9999 + 1) = 1 Hz
```

Interrupt occurs every **1 second**.

---

## 📂 Main Code

```c
#define myled GPIO_PIN_5

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    HAL_GPIO_TogglePin(GPIOA, myled);
}
```

---

## 🚀 Advantages

* Non-blocking code
* Accurate timing
* CPU available for other tasks
* Better than `HAL_Delay()`

---

## 🛠 STM32CubeIDE Settings

### GPIO

* PA5 → Output Push Pull

### Timer

* Enable TIMx
* Internal Clock Source
* Enable Update Interrupt

### NVIC

* Enable Timer Global Interrupt

---

## 📸 Expected Result

LED on **PA5** blinks continuously based on timer period.

---

## 📚 Learning Goals

* STM32 Timer Basics
* Interrupts
* Callback Functions
* GPIO Control
