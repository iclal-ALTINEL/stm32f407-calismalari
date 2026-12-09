# STM32F407 Çalışmaları

STM32F407VGT6 mikrodenetleyicisi üzerinde, STM32CubeIDE ve HAL kütüphanesi kullanarak yaptığım çevre birimi (peripheral) çalışmaları. Projeler basit GPIO kontrolünden başlayıp zamanlayıcı (timer), ADC, DMA, I2C ve WS2812 (NeoPixel) LED sürmeye kadar ilerliyor.

## Donanım ve Araçlar

| | |
|---|---|
| **Kart** | STM32F407VGT6 (ARM Cortex-M4) |
| **Geliştirme ortamı** | STM32CubeIDE |
| **Kütüphane** | STM32 HAL |
| **Ek donanımlar** | Potansiyometre, buton, SSD1306 OLED ekran (I2C), WS2812 24'lü LED halka, röle modülü, servo motor, rotary encoder |

## Projeler

Projeler, yapıldıkları sıraya göre listelenmiştir.

| # | Proje | Konu | Çevre birimleri | Açıklama |
|---|---|---|---|---|
| 1 | `Sayac_ve_led` | GPIO çıkış | GPIO | Sayaç değerine göre kart üzerindeki 4 LED'i sırayla yakıp söndürme |
| 2 | `Buton_led` | GPIO giriş/çıkış | GPIO | Butona her basışta sayacı artırma ve sayaca göre farklı LED yakma |
| 3 | `Timer_led` | Zamanlayıcı | TIM4 (Output Compare) | 4 LED'i işlemciyi meşgul etmeden, zamanlayıcının 4 kanalıyla yakıp söndürme |
| 4 | `Timer_buton` | Zamanlayıcı + giriş | TIM4, GPIO | `Timer_led` uygulamasını butonla başlatıp durdurma |
| 5 | `ADC_pot_deger_okuma` | Analog okuma | ADC1, ADC2, ADC3 | Üç potansiyometreyi üç ayrı ADC ile yoklama (polling) yöntemiyle okuma |
| 6 | `ADC_pot_DMA` | ADC + DMA | ADC1, DMA | Üç ADC kanalını DMA ile, işlemciye yük bindirmeden sürekli okuma |
| 7 | `PWM` | PWM | ADC1, TIM1 | Potansiyometre değeriyle PWM görev döngüsünü (duty cycle) ayarlama |
| 8 | `OLED` | I2C haberleşme | I2C1, ADC1 | ADC değerini SSD1306 OLED ekranda gösterme |
| 9 | `TIMER_OLED_KRONOMETRE` | Zamanlayıcı kesmesi | TIM2 (kesme), I2C1, GPIO | İki butonla başlatılıp sıfırlanan, OLED ekranlı kronometre |
| 10 | `OLED_MENU` | Menü arayüzü | I2C1, ADC1, DMA, GPIO | İki butonla gezilen menüde 4 analog kanalın değerlerini gösterme |
| 11 | `far_korna_silecek_role` | Elektrikli araç uygulaması | TIM2 (PWM), GPIO | Butonlarla far ve korna rölelerini, servo motorla sileceği kontrol etme |
| 12 | `neopixsel` | WS2812 sürme | TIM1 (PWM), DMA | 24 LED'lik halkada renk geçişleri; LED zamanlaması PWM + DMA ile üretiliyor |
| 13 | `neopixsel_pot` | WS2812 + ADC | TIM1, DMA, ADC1 | Üç potansiyometre ile LED halkanın kırmızı, yeşil ve mavi değerlerini ayarlama |
| 14 | `neopixsel_encoder_oled_role` | Enkoder + çoklu çevre birimi | TIM2 (Encoder Mode), TIM1, DMA, I2C1, GPIO | Butonla renk modu seçme, enkoderle parlaklık ayarlama; seçilen mod OLED'de görünüyor, röleyle bir yük kontrol ediliyor |

## Klasör Yapısı

Her klasör bağımsız bir STM32CubeIDE projesidir:

```
<proje>/
├── Core/
│   ├── Inc/          # Başlık dosyaları (main.h, kütüphane başlıkları)
│   ├── Src/          # Kaynak kodlar (main.c, kesme işleyicileri)
│   └── Startup/      # Başlangıç (startup) assembly dosyası
├── Drivers/          # CMSIS ve STM32F4 HAL sürücüleri
├── <proje>.ioc       # STM32CubeMX yapılandırması (pin ve clock ayarları)
└── *.ld              # Linker betikleri (bellek yerleşimi)
```

## Projeyi Açma ve Derleme

1. STM32CubeIDE'de **File → Import → General → Existing Projects into Workspace** seçeneğini aç.
2. Açmak istediğin projenin klasörünü seç ve **Finish**'e tıkla.
3. **Project → Build Project** ile derle.

Derleme çıktıları (`Debug/` klasörü) depoya eklenmemiştir. Proje ilk açıldığında yeniden derlenmesi gerekir.

## Kullanılan Harici Kaynaklar

- **WS2812 (NeoPixel) sürme kodu:** `WS2812_Send()` ve `Set_Brightness()` fonksiyonları, ControllersTech'in [STM32 WS2812 (NeoPixel) Control Using PWM + DMA](https://controllerstech.com/interface-ws2812-with-stm32/) yazısından ve aynı konudaki video anlatımından yardım alınarak yazılmıştır. `neopixsel`, `neopixsel_pot` ve `neopixsel_encoder_oled_role` projelerinde kullanılıyor.
- **SSD1306 OLED sürücüsü:** [afiskon/stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306) (MIT lisansı). OLED kullanan projelerin `Core/` klasöründe yer alıyor.
