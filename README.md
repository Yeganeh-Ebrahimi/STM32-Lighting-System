# STM32F103C6 Firmware: Industrial Lighting & Safety Monitoring System

An embedded firmware project implementing an automated **industrial lighting control and safety monitoring system** based on the **ARM Cortex-M3 STM32F103C6 microcontroller**.

This repository demonstrates fundamental embedded system concepts including:

- Bare-metal peripheral configuration
- ADC analog signal processing
- Hardware interrupts
- PWM-based LED dimming
- UART asynchronous communication
- Timer configuration
- Non-blocking embedded programming techniques

The complete system is simulated using **Proteus VSM** and developed using the **STM32 HAL Library**.

---

# System Architecture

The system consists of multiple synchronized hardware peripherals controlled by the STM32F103C6.

```text
                ┌───────────────────────────────┐
                │        STM32F103C6            │
                │       ARM Cortex-M3           │
                │                               │
POT-HG ────────>│ PA0 (ADC1_IN0)                │
                │                               │
Safety Button ─>│ PC13 (EXTI13)                 │
                │                               │
                │ PA9  (USART1_TX) ─────────────┼────> Virtual Terminal
                │ PA10 (USART1_RX)              │       (Serial Monitor)
                │                               │
                │ PA1 (TIM2_CH2 PWM Output)     │
                └───────────────────────────────┘
                                │
                                ▼
                           Yellow LED
                     (PWM Brightness Control)
```

---

# Hardware Pin Configuration

| Peripheral | STM32 Pin | Function |
|------------|-----------|----------|
| ADC Input | `PA0` | Reads potentiometer analog voltage |
| External Interrupt | `PC13` | Safety button input |
| PWM Output | `PA1` | TIM2 Channel 2 LED dimming |
| UART TX | `PA9` | Serial transmission |
| UART RX | `PA10` | Serial reception |

---

# Analog Input (ADC)

**Pin:** `PA0`  
**Peripheral:** `ADC1_IN0`

The potentiometer generates a variable analog voltage.

The ADC converts this voltage into a digital value:

```
0 ─────────────── 4095
0V              3.3V
```

This value is mapped directly into the PWM duty cycle to control LED brightness.

---

# Safety Button Interrupt

**Pin:** `PC13`

Configuration:

- Mode: `External Interrupt (EXTI15_10)`
- Trigger: `Falling Edge`
- Pull Configuration: `Internal Pull-Up`

When the button is pressed, the input changes:

```
HIGH → LOW
```

The EXTI peripheral detects this edge and triggers the safety interrupt routine.

---

# PWM Lighting Control

**Pin:** `PA1`  
**Peripheral:** `TIM2 Channel 2`

The timer generates a high-frequency PWM waveform.

The LED brightness is controlled by changing the duty cycle:

```
0%   → LED OFF

100% → Maximum Brightness
```

---

# UART Communication

**Interface:** `USART1`

Pins:

```
PA9  → TX
PA10 → RX
```

Configuration:

```
Baud Rate : 9600 bps
Format    : 8N1
```

All system alerts and operation counters are transmitted through UART and displayed inside the Proteus Virtual Terminal.

---

# Embedded Concepts & Technical Explanation

---

# 1. Timer 2 PWM Frequency Calculation

The PWM frequency is calculated using:

$$
PWM_{Frequency} =
\frac{TimerClock}
{(PSC+1)\times(ARR+1)}
$$

---

## Scenario 1: 8MHz Timer Clock

Configuration:

```
PSC = 7
ARR = 999
```

Calculation:

$$
\frac{8,000,000}{(7+1)\times(999+1)}
$$

Result:

```
PWM Frequency = 1 kHz
```

---

## Scenario 2: 72MHz Timer Clock

Configuration:

```
PSC = 71
ARR = 999
```

Calculation:

$$
\frac{72,000,000}{(71+1)\times(999+1)}
$$

Result:

```
PWM Frequency = 1 kHz
```

---

# 2. Interrupt Hardware Lifecycle

When the safety button is pressed:

---

## 1. Interrupt Trigger

The GPIO transition on PC13 generates an asynchronous signal:

```
PC13 Falling Edge
        |
        ▼
       EXTI
        |
        ▼
       NVIC
```

---

## 2. NVIC Processing

The:

```
Nested Vectored Interrupt Controller
```

handles interrupt priority and searches the Vector Table to locate:

```
EXTI15_10_IRQHandler
```

---

## 3. Context Saving

The CPU automatically stores:

```
R0-R3
R12
LR
PC
xPSR
```

into the stack.

This duration is known as:

```
Interrupt Latency
```

---

## 4. ISR Execution

The processor executes:

```c
HAL_GPIO_EXTI_Callback()
```

---

# 3. GPIO Alternate Function Configuration

## Why does PA1 require AF Push-Pull?

If PA1 is configured as a normal GPIO output:

```
GPIO Output
```

the pin is controlled only through:

```
ODR Register
```

Therefore, the TIM2 peripheral cannot directly generate PWM output.

By configuring:

```
PA1 → Alternate Function Push-Pull
```

the hardware connection becomes:

```
TIM2 PWM Engine
        |
        ▼
       PA1
```

---

# 4. Interrupt vs Polling Architecture

## Polling Approach

The CPU continuously checks the button:

```c
while(1)
{
    check_button();
}
```

Problems:

- High CPU usage
- Energy waste
- Possible missed events

---

## Interrupt Approach

The CPU remains free until hardware generates an event.

Advantages:

- Lower CPU utilization
- Faster response
- Better real-time behavior

Architecture:

```
Hardware Event
       |
       ▼
     NVIC
       |
       ▼
      ISR
       |
       ▼
 Application Logic
```

---

# Firmware Core Implementation

```c
#include "main.h"


volatile uint8_t system_active = 1;
volatile uint8_t update_uart = 0;
volatile uint32_t safety_count = 0;

uint32_t adc_value = 0;
uint32_t pwm_duty = 0;


int main(void)
{

    HAL_Init();

    SystemClock_Config();

    MX_GPIO_Init();
    MX_ADC1_Init();
    MX_TIM2_Init();
    MX_USART1_Init();


    HAL_ADC_Start(&hadc1);

    HAL_TIM_PWM_Start(
        &htim2,
        TIM_CHANNEL_2
    );


    while (1)
    {

        if(system_active)
        {

            HAL_ADC_PollForConversion(
                &hadc1,
                10
            );


            adc_value =
            HAL_ADC_GetValue(&hadc1);


            pwm_duty =
            (adc_value * 100) / 4095;


            __HAL_TIM_SET_COMPARE(
                &htim2,
                TIM_CHANNEL_2,
                pwm_duty
            );

        }

        else
        {

            __HAL_TIM_SET_COMPARE(
                &htim2,
                TIM_CHANNEL_2,
                0
            );

        }



        if(update_uart)
        {

            char tx_buffer[64];

            int len =
            sprintf(
                tx_buffer,
                "Safety Alert: Button Pressed %lu times\r\n",
                safety_count
            );


            HAL_UART_Transmit(
                &huart1,
                (uint8_t*)tx_buffer,
                len,
                100
            );


            update_uart = 0;

        }

    }

}
```

---

# External Interrupt Callback

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{

    if(GPIO_Pin == GPIO_PIN_13)
    {

        // Software Debounce Delay
        for(
            volatile int i = 0;
            i < 2000;
            i++
        );


        if(
            HAL_GPIO_ReadPin(
                GPIOC,
                GPIO_PIN_13
            )
            == GPIO_PIN_RESET
        )
        {

            system_active =
            !system_active;


            safety_count++;

            update_uart = 1;

        }

    }

}
```

---

# Simulation Environment

The project is verified using **Proteus VSM**.

Simulation components:

- STM32F103C6 MCU
- POT-HG precision potentiometer
- Push Button safety switch
- Yellow LED indicator
- Virtual Terminal UART monitor

---

# Project Highlights

✅ STM32F103C6 ARM Cortex-M3 Target  
✅ 12-bit ADC Analog Processing  
✅ TIM2 PWM Generation  
✅ 1kHz PWM Frequency Calibration  
✅ EXTI Hardware Interrupt Handling  
✅ Software Debouncing Logic  
✅ UART Serial Reporting  
✅ Non-blocking Embedded Design  
✅ Volatile-Based Shared Flag Protection  
