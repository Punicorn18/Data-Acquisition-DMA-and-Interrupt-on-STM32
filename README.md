# Data-Acquisition-DMA-and-Interrupt-on-STM32

(40 points)因為HAL library無法完全實現本題要求(需透過LL library)，提供程式架構供同學參考及修改
We provide an example code in “timer_trigger_adc_DMA_ver” ($CANVAS_COURSE_REFERENCE$$CANVAS_COURSE_REFERENCE$/files/folder/timer_trigger_adc_DMA_ver) folder to setup ADC triggered by timer, sampling the signal of STM32 internal temperature sensor at a fixed frequency. Further, the code setups DMA to transfer the data from ADC data register to a specific buffer when each conversion finishes. When the top half of buffer is filled, the interrupt will be generated and print all data in the top half of buffer. When the bottom half of buffer is filled, the interrupt makes all data in the bottom half of buffer printed. We left some “to do”s in the code, please finish them.
