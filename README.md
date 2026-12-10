# WRF Forecast Center

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux%20x86__64-lightgrey)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-orange)

**WRF Forecast Center** is a standalone desktop meteorological and severe weather visualization suite designed for analyzing **WRF-ARW** and **WRF-ArWen** numerical weather prediction outputs (`wrfout_d01_*` NetCDF files). Built for forecasters, storm researchers, and atmospheric enthusiasts, it bundles all required scientific libraries, offline high-resolution basemaps, and video encoding tools out of the box—no Conda, Python, or external dependencies required.

*[Русская версия описания ниже / Russian version below](#wrf-forecast-center-ru)*

---

## Key Features

* **15 Specialized Convective & Synoptic Layers:** High-resolution meteorological diagnostics with custom colormaps, domain borders, hydrography, and city labels.
* **Interactive Click-to-Sounding (`SHARPPy Reimagined`):** Click any grid point on supported convective maps to launch a synchronized vertical atmospheric profile (Skew-T Log-P, hodograph, and thermodynamic/kinematic indices).
* **Model & Source Configuration:** Dedicated startup dialog supporting **WRF-ARW** and **WRF-ArWen** runs with customizable header metadata.
* **One-Click MP4 Animation Export:** Built-in `FFmpeg` pipeline renders smooth time-series forecast loops directly from generated map sequences.
* **Bilingual Interface (`EN / RU`):** Instant live switching between English and Russian across the entire UI.
* **Fully Self-Contained:** Standalone compiled binaries for Windows and Linux with bundled Cartopy/PROJ geodata—works completely offline.

---

## Visualization Layers (15)

| Layer | Description |
| :--- | :--- |
| **Reflectivity (`radar`)** | Simulated 1 km AGL / composite radar reflectivity |
| **MLCAPE (`mlcape`)** | Mixed-Layer Convective Available Potential Energy & CIN |
| **SRH 0–1 km (`srh1`)** | Low-level 0–1 km Storm-Relative Helicity |
| **Bulk Shear (`bulk_shear`)** | Deep-layer 0–6 km Bulk Wind Difference (BWD) |
| **Low-Level Shear (`lls`)** | Near-surface vertical wind shear diagnostics |
| **STP (`stp`)** | Significant Tornado Parameter |
| **SCP (`scp`)** | Supercell Composite Parameter |
| **SCS (`scs_original`)** | Severe Convective Storm Composite |
| **Updraft Helicity (`uh`)** | Rotating updraft intensity diagnostic |
| **Storm Tracks (`tracks`)** | Accumulated rotation / updraft helicity swaths |
| **Lightning (`lightning`)** | Lightning flash rate / potential density |
| **850 hPa Theta-E (`theta_e_850`)** | Equivalent potential temperature & moisture advection |
| **Langevin Tornado (`langevin_tornado`)** | Custom tornado environment composite |
| **Tornado Matrix (`tornado_matrix`)** | Multi-parameter tornadic potential diagnostic |
| **Severe Outlook (`outlook`)** | Automated convective risk categories |

---

## Screenshots

![Main Interface — Map View](screenshots/main_window.png)
![Main Interface — Diagnostics](screenshots/main_window2.png)
![SHARPPy Reimagined Sounding](screenshots/sharppy_sounding.png)

---

## Download & Installation

Download the latest release binaries from the **[Releases](../../releases)** page.

### Windows 10 / 11 (x64)
1. Download `WRF_Forecast_Center_Setup.exe` (and optionally verify its checksum via `WRF_Forecast_Center_Setup.exe.sha256`).
2. Run the installer.
   > **Note on Windows SmartScreen:** Because the executable is not signed with a commercial EV certificate, Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info** → **Run anyway** to proceed.
3. Launch **WRF Forecast Center** from the Desktop or Start Menu.

### Linux (x86_64)
1. Download `WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz` and `WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz.sha256`.
2. Verify integrity and extract:
   ```bash
   sha256sum -c WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz.sha256
   tar -xzf WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz
   cd WRF_Forecast_Center_v1.0.0_Linux_x86_64
   ./WRF_Forecast_Center
   ```

---

## Input Data Requirements

* Standard WRF NetCDF output files matching `wrfout_d01_*` (or higher-resolution nested domains `wrfout_d02_*`).
* Place your `wrfout_*` files into the working directory or select the target folder directly inside the application.

---

## License & Attribution

**WRF Forecast Center** is proprietary, closed-source freeware created by **sstrizhovv**. See [LICENSE](LICENSE) for full terms.

* Free to install and use for research, forecasting, and educational purposes.
* Rendered maps (`.png`) and animations (`.mp4`) may be freely published and shared provided built-in watermarks and attribution (**`Maps rendered by sstrizhovv`**) remain intact.

---
---

<a id="wrf-forecast-center-ru"></a>
# WRF Forecast Center (RU)

**WRF Forecast Center** — автономное настольное приложение для метеорологического анализа и визуализации выходных данных численных моделей **WRF-ARW** и **WRF-ArWen** (файлы NetCDF `wrfout_d01_*`). Программа поставляется в виде готовых скомпилированных дистрибутивов со всеми научными библиотеками, офлайн-картографией и встроенным кодеком `FFmpeg` — установка Conda, Python или сторонних пакетов не требуется.

## Основные возможности

* **15 специализированных слоёв визуализации:** расчёт конвективных и синоптических полей с настроенными цветовыми шкалами, границами доменов, гидрографией и подписями городов.
* **Вертикальное зондирование по клику (`SHARPPy Reimagined`):** клик по любой точке на конвективных картах открывает синхронизированное окно аэрологической диаграммы (Skew-T Log-P, годограф и конвективные индексы).
* **Выбор модели и источника данных:** стартовый диалог настройки параметров прогона (**WRF-ARW** / **WRF-ArWen**) и заголовков карт.
* **Экспорт анимаций в MP4:** встроенный конвейер на базе `FFmpeg` собирает плавные видеоролики из серии прогнозных карт в один клик.
* **Двуязычный интерфейс (`RU / EN`):** мгновенное переключение языка интерфейса без перезапуска программы.
* **Полная автономность:** офлайн-геоданные Cartopy/PROJ вшиты в дистрибутив — программа работает без подключения к интернету.

## Установка и запуск

Актуальные сборки доступны в разделе **[Releases](../../releases)**.

### Windows 10 / 11 (x64)
1. Скачайте установщик `WRF_Forecast_Center_Setup.exe` (при необходимости сверьте контрольную сумму с `WRF_Forecast_Center_Setup.exe.sha256`).
2. Запустите установку.
   > **Предупреждение Windows SmartScreen:** так как бинарный файл не подписан платным коммерческим сертификатом, Windows может показать окно *«Система Windows защитила ваш компьютер»*. Нажмите **Подробнее** → **Выполнить в любом случае**.
3. Запустите **WRF Forecast Center** с рабочего стола или из меню «Пуск».

### Linux (x86_64)
1. Скачайте архив `WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz` и файл `.sha256`.
2. Проверьте контрольную сумму и распакуйте дистрибутив:
   ```bash
   sha256sum -c WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz.sha256
   tar -xzf WRF_Forecast_Center_v1.0.0_Linux_x86_64.tar.gz
   cd WRF_Forecast_Center_v1.0.0_Linux_x86_64
   ./WRF_Forecast_Center
   ```

## Лицензия

**WRF Forecast Center** распространяется как бесплатное проприетарное ПО с закрытым исходным кодом (автор: **sstrizhovv**). Полный текст соглашения приведён в файле [LICENSE](LICENSE).

* Разрешается свободная публикация готовых карт (`.png`) и анимаций (`.mp4`) в научных работах, статьях и Telegram-каналах при сохранении встроенного логотипа и подписи **`Maps rendered by sstrizhovv`**.
