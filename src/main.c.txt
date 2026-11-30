#include <stdio.h>
#include <stdbool.h>
#include <stdint.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_rom_sys.h"
#include "esp_timer.h"

#define DHT_GPIO GPIO_NUM_15
#define READ_INTERVAL_MS 2000

static int wait_for_level_us(gpio_num_t pin, int target_level, int timeout_us) {
  int64_t start_us = esp_timer_get_time();
  while (gpio_get_level(pin) != target_level) {
    if ((esp_timer_get_time() - start_us) >= timeout_us) {
      return -1;
    }
  }

  int64_t level_start_us = esp_timer_get_time();
  while (gpio_get_level(pin) == target_level) {
    if ((esp_timer_get_time() - level_start_us) >= timeout_us) {
      return -1;
    }
  }

  return (int)(esp_timer_get_time() - level_start_us);
}

static bool read_dht22(gpio_num_t pin, float *temperature_c, float *humidity_pct) {
  uint8_t data[5] = {0};

  // Hattı önce boşa çekip sensörün hazır kalmasını sağla
  gpio_set_direction(pin, GPIO_MODE_INPUT);
  gpio_set_pull_mode(pin, GPIO_PULLUP_ONLY);
  vTaskDelay(pdMS_TO_TICKS(10));

  // 1. MCU başlatma darbesi: en az 1 ms LOW çek
  gpio_set_direction(pin, GPIO_MODE_OUTPUT);
  gpio_set_level(pin, 0);
  esp_rom_delay_us(1500);

  // Hattı bırakıp pull-up üzerinden 20-40 us bekle
  gpio_set_direction(pin, GPIO_MODE_INPUT);
  gpio_set_pull_mode(pin, GPIO_PULLUP_ONLY);
  esp_rom_delay_us(25);

  // 2. Sensör yanıtı
  if (wait_for_level_us(pin, 0, 1500) < 0) return false;
  if (wait_for_level_us(pin, 1, 1500) < 0) return false;

  // 3. 40 bitlik veriyi oku
  for (int i = 0; i < 40; i++) {
    if (wait_for_level_us(pin, 0, 1500) < 0) return false;
    int high_us = wait_for_level_us(pin, 1, 1500);
    if (high_us < 0) return false;

    int byte_idx = i / 8;
    data[byte_idx] <<= 1;
    if (high_us > 45) {
      data[byte_idx] |= 1;
    }
  }

  // 4. Checksum kontrolü
  uint8_t checksum = (uint8_t)(data[0] + data[1] + data[2] + data[3]);
  if (checksum != data[4]) {
    return false;
  }

  // 5. Nem ve sıcaklık dönüşümü
  uint16_t raw_hum = ((uint16_t)data[0] << 8) | data[1];
  *humidity_pct = raw_hum / 10.0f;

  uint16_t raw_temp = ((uint16_t)(data[2] & 0x7F) << 8) | data[3];
  *temperature_c = raw_temp / 10.0f;
  if (data[2] & 0x80) {
    *temperature_c = -(*temperature_c);
  }

  return true;
}

static bool is_reading_valid(float temp_c, float hum_pct) {
  if (hum_pct < 0.0f || hum_pct > 100.0f) return false;
  if (temp_c < -40.0f || temp_c > 80.0f) return false;
  return true;
}

void app_main(void) {
  printf("zaman_ms,sicaklik_c,nem_yuzde,durum\n");

  while (true) {
    uint32_t now_ms = (uint32_t)(xTaskGetTickCount() * portTICK_PERIOD_MS);
    float temp_c = 0.0f;
    float hum_pct = 0.0f;

    bool ok = read_dht22(DHT_GPIO, &temp_c, &hum_pct);
    if (!ok || !is_reading_valid(temp_c, hum_pct)) {
      printf("%lu,NA,NA,ERR_SENSOR_READ\n", (unsigned long)now_ms);
    } else {
      printf("%lu,%.1f,%.1f,OK\n", (unsigned long)now_ms, temp_c, hum_pct);
    }

    vTaskDelay(pdMS_TO_TICKS(READ_INTERVAL_MS));
  }
}