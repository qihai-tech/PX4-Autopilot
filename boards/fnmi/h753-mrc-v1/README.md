# FNMI H753-MRC v1

## 板级功能验证

- [ ] PX4 控制台（`UART8`，TX `PE1` / RX `PE0`）
- [ ] USB CDC ACM / QGroundControl 自动连接（D− `PA11` / D+ `PA12`，VBUS 检测 `PA8`）

- [ ] ICM-42688-P（SPI1，片选 `PC0`，数据就绪 `PG0`）
- [ ] BMI088（SPI4，加速度计片选 `PF3`、数据就绪 `PG2`，陀螺仪片选 `PF6`、数据就绪 `PG3`）
- [ ] SPL06-001 气压计（I²C2，`PF1` SCL / `PF0` SDA）
- [ ] IST8310 磁力计（I²C1，`PB8` SCL / `PB9` SDA，`PG4` 复位）
- [ ] ADC 输入电压检测（`PA0`）
- [ ] ADC 5 V 电压检测（`PA3`）
- [ ] ADC 备用电压检测（`PA4`）

- [ ] TELEM1（`UART7`，TX `PE8` / RX `PE7`，硬件流控 RTS `PF8` / CTS `PF9`）
- [ ] TELEM2（`USART1`，TX `PA9` / RX `PA10`）
- [ ] GPS1（`USART3`，TX `PD8` / RX `PD9`）
- [ ] RC IN（`USART6`，TX `PC6` / RX `PC7`）
- [ ] RS485（`USART2`，TX `PD5` / RX `PD6`，方向控制 `PD4`）
- [ ] CAN1（`PD0` RX / `PD1` TX）
- [ ] CAN2（`PB12` RX / `PB13` TX）
- [ ] 以太网（`LAN8742A`，RMII）
- [ ] 外接 I²C4（`PF14` SCL / `PF15` SDA）
- [ ] 外接 SPI2（`PD3` SCK / `PB14` MISO / `PB15` MOSI / `PD11` CS）

- [ ] PWM 输出（8 路，TIM1 CH1–4 对应 `PE9`、`PE11`、`PE13`、`PE14`，TIM4 CH1–4 对应 `PD12`–`PD15`）
- [ ] 板载 RGB LED（R `PH10` / G `PH11` / B `PH12`，低电平点亮）
- [ ] microSD（SDMMC1，`PC13` 插卡检测）
- [ ] Flash 参数存储

## 备注

- 暂无已知问题记录。
- 硬件 v1.1 计划加入 EEPROM 和 FRAM。
