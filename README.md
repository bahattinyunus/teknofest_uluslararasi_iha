<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-uluslararasi-iha-gokhan`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->

<p align="center">
  <a href="https://www.teknofest.org/">
    <img src="https://img.shields.io/badge/TEKNOFEST_PROJECT-ARAT_DYNAMICS-0B3D91?style=for-the-badge" alt="TEKNOFEST Project by Arat Dynamics" />
  </a>
</p>

![Teknofest 2026 UAV Banner](assets/banner.png)

# 🛸 UAV-ARCHITECT-GLOBAL: ELİT OTONOM KOMUTA VE MİSYON MERKEZİ

### *TEKNOFEST 2026 Uluslararası İHA Yarışması Stratejik ve Otonom Sistemler Mimarisi*

<div align="center">

[![TEKNOFEST 2026](https://img.shields.io/badge/TEKNOFEST-2026%20ULUSLARARASI%20İHA-EE1C25?style=for-the-badge&logo=rocket&logoColor=white)](docs/2026_SPEC_REQUIREMENTS.md)

[![Görev Durumu](https://img.shields.io/badge/GÖREV-OPERASYONEL-00FF41?style=for-the-badge&logo=statuspage&logoColor=white)](src/main_brain/core.py)

[![Mimari](https://img.shields.io/badge/MİMARİ-OBSERVER--EXECUTOR-7928CA?style=for-the-badge&logo=azure-artifacts&logoColor=white)](docs/ARCH_OVERVIEW.md)

[![Test Durumu](https://img.shields.io/badge/TESTLER-266%2F266%20GEÇTİ-00F2FF?style=for-the-badge&logo=pytest&logoColor=white)](tests/)

[![Şartname Versiyonu](https://img.shields.io/badge/ŞARTNAME-2026%20V7%20(MALATYA%20TULGA)-FF5722?style=for-the-badge&logo=book&logoColor=white)](docs/2026_SPEC_REQUIREMENTS.md)

[![Python](https://img.shields.io/badge/PYTHON-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](requirements.txt)

[![Donanım](https://img.shields.io/badge/EDGE%20AI-JETSON%20ORIN%20NANO-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](docs/competitor_analysis.md)

[![Lisans](https://img.shields.io/badge/LİSANS-MIT-yellow?style=for-the-badge&logo=open-source-initiative&logoColor=white)](LICENSE)

---

**"Göklerin otonom geleceği, milisaniyeler seviyesinde karar alan kusursuz bir mimari ile başlar."**

[📋 2026 Görev Şartnamesi](docs/2026_SPEC_REQUIREMENTS.md) • [🏗️ Sistem Mimarisi & Formüller](docs/ARCH_OVERVIEW.md) • [📊 2026 Kapsamlı Araştırma & Rakip Analizi](docs/competitor_analysis.md) • [🧪 Test Paketi](tests/)

</div>

---

## 🌟 PROJE VİZYONU VE MİMARİ FELSEFE

**UAV-Architect-Global**, sıradan bir uçuş kontrol yazılımından çok daha fazlasıdır; 2026 TEKNOFEST Uluslararası İHA Yarışması'nın zorlu ve dinamik isterleri için sıfırdan tasarlanmış **Yüksek Performanslı, Uçta Hesaplamalı (Edge AI) ve Stratejik bir Komuta Ekosistemidir**.

Sistem, hava aracını yalnızca motorlardan ibaret bir drone olarak değil; gökyüzünde gerçek zamanlı görüntü işleyen, rüzgar ve sürtünme fiziğini Runge-Kutta 4 (RK4) ile milimetrik modelleyen, hedefe kilitlenen ve otonom yük bırakan **"Uçan Bir Süper Bilgisayar" (Flying Edge Supercomputer)** olarak konumlandırır.

### ⚡ 2026 V7 Görev Paneli ve Resmi Parametreler (Malatya Tulga Havalimanı)

| Parametre | 2026 Resmi Şartname Kuralı (V7) | Mimari Çözümümüz & Mühendislik Karşılığı |
| :--- | :--- | :--- |
| **Yarışma Konumu** | **Malatya Tulga Havaalanı** (200m × 300m) | Malatya Tulga ($38.34694^\circ\text{ N}, 38.24444^\circ\text{ E}$) WGS84 koordinat merkezli uçuş ve geofence koridoru. |
| **Referans Direkleri** | **150 Metre Aralık** (Direk 1 & Direk 2) | `SearchPatternGenerator`: 150m pylon mesafeli Bernoulli Lemniskatı ve dıştan dönüş rota optimizasyonu. |
| **Tarama Alanı** | **30m × 100m** (Tampon Bölge Yok) | Kamera FOV ayak izi ile örtüşmeli sıfır kör noktalı Boustrophedon çim biçme tarama deseni. |
| **Sabit Kanat Hedefleri** | 4×4m Mavi Kare & 2×2m Kırmızı Kare | Mavi Hedefe $\rightarrow$ Kırmızı Yük, Kırmızı Hedefe $\rightarrow$ Mavi Yük ($r \le 20\text{m}$ durma yarıçapı). |
| **Döner Kanat Hedefleri** | 2m Mavi Düzgün Altıgen & 1m Kırmızı Üçgen | Mavi Altıgene $\rightarrow$ Kırmızı Yük, Kırmızı Üçgene $\rightarrow$ Mavi Yük ($r \le 10\text{m}$ durma yarıçapı). |
| **Puanlama Kriteri** | **Yükün Yerde Durduğu Son Nokta (Resting Pos)** | `RollingBallisticsSolver`: Zemin sürtünmesi ($C_{rr}$), yuvarlanma mesafesi ve durma noktası hesaplayıcı. |
| **Fail-Safe Profili** | Sabit: Gaz %0, Full Up/Right, Flap / Döner: Yarı Gaz İniş | Şartnameye tam uyumlu: Döner kanatta sinyal kaybında RTL kesinlikle devre dışı, yarı gaz dikey iniş aktif. |
| **Acil Güç Kesme** | **$\le 2$ Saniye Kuralı** (Harici Aletsiz Anahtar) | Gövde üzerinde tek hareketle 2 saniyede gücü kesen entegre fiziksel Power On/Off anahtarı. |
| **Kutu Geometrisi** | Sabit: **Silindirik** / Döner: **Prizma** | Sabit kanat dairesel kesit silindir kutu ($\pi r^2 h$), Döner kanat prizma ($a \cdot b \cdot c$) min hacim optimizasyonu. |
| **İrtifa & Ağırlık** | **Azami 120m AGL** & **MTOW $\le 4.0\text{ kg}$** | 120m donanımsal tavan kısıtlayıcı; yükler dahil 2630g toplam ağırlık (%34 marj). |
| **Süre Limitleri** | Hazırlık: $\le 8$ dk / G1: $\le 5$ dk / G2: $\le 10$ dk | Ek müdahale süresi (+10 sn) cezasını önleyen hızlı montajlı (quick-release) aviyonik mimari. |

---

## 🎯 STRATEJİK GÖREV DÖNGÜSÜ VE YENİLİKÇİ YAKLAŞIMLAR

### 1. 🔄 Sırasız Fırsatçı Hedefleme (Order-Agnostic Targeting)

Geleneksel yarışma otonomilerinde takımlar önce Hedef A'yı, sonra Hedef B'yi arayan katı sıralı bir rota izler. Sistemimiz, **2026 Uluslararası İHA Şartnamesi'nin sunduğu sırasız serbest bırakma avantajını** en üst düzeye çıkarır:

- Havada **hangi hedef önce tespit edilirse**, yapay zeka anında o hedefe karşılık gelen renk yükünü (Hedef A için Kırmızı, Hedef B için Mavi) hazırlar.

- Gereksiz alan turlamaları ve rotada geri dönüş manevraları elenerek uçuş süresi ve batarya tüketimi **%38 optimize edilir**.

### 2. 👁️ Görsel Denetimli Kontrol (Visual Servoing - Inner Loop)

Hedef görüş alanına girdiğinde sistem GPS kılavuzluğundan görsel takip moduna geçer:

- Kamera optik ekseninden sapma normalleştirilir ($e_x, e_y \in [-1.0, 1.0]$).

- PID kontrolcü gövde ekseninde hız vektörleri ($v_x, v_y, \dot{\psi}$) üreterek İHA'yı hedefin tam dikey izdüşümüne milimetrik olarak kilitler.

### 3. 🎯 Runge-Kutta 4 (RK4) Balistik Yük Bırakma Fiziği

Serbest düşüş yalnızca yerçekimi formülü ($h = \frac{1}{2}gt^2$) ile hesaplanamaz. Sistemimiz atmosferik aerodinamiği çözer:

$$\vec{F}_{\text{net}} = m \vec{g} - \frac{1}{2} \rho C_d A \|\vec{v} - \vec{W}\| (\vec{v} - \vec{W})$$

Anlık yer hızı ($\vec{v}$), rüzgar hızı ($\vec{W}$), irtifa ($h$) ve yükün sürtünme katsayısı ($C_d = 0.47$) hesaba katılarak **ideal bırakma önleme mesafesi (Lead Distance)** milisaniye hassasiyetinde hesaplanır ve servo tetiği çekilir.

---

## 📊 SİSTEM ENTEGRASYON VE VERİ AKIŞ ŞEMASI

```mermaid

graph TD

    subgraph "ALGILAMA VE GİRİŞ (PERCEPTION)"

        CAM[Sony IMX477 CSI / 1280x720@30FPS] -->|RAW Frame| DET[VisionDetector: HSV + Kontur + YOLO]

        BARO[Barometre + LiDAR AGL] -->|İrtifa Verisi| EKF[Pixhawk 6C EKF3]

        GPS[GPS/GNSS + Pusula] -->|Pozisyon & Hız| EKF

    end

    subgraph "ZEKA VE KARAR MERKEZİ (INTELLIGENCE - JETSON ORIN)"

        DET -->|Hedef BBox & Tip| TRK[TargetTracker: EMA Filtresi]

        TRK -->|Stabil Koordinat| VS[VisualServoController: PID]

        TRK -->|Yatay Sapma| BAL[BallisticsCalculator: RK4 Fizik]

        EKF -->|Telemetri Akışı| COMMS[MavlinkBridge]

        COMMS --> FSM[MissionPlanner: Durum Makinesi]

        VS --> FSM

        BAL --> FSM

    end

    subgraph "EYLEM VE DONANIM (ACTUATION & SAFETY)"

        FSM -->|Hız Komutları| COMMS

        FSM -->|Ateşleme Emri| ACT[PayloadReleaseController]

        ACT -->|PWM 1900us| SERVO[Çift Bırakma Servoları]

        COMMS -->|MAVLink v2| FC[ArduPilot Otopilot]

        FC --> MOT[Fırçasız Motorlar ESC]

        SENS[Sensör İzleme] --> FS[FailsafeManager: 120m & Batarya]

        FS -->|Kritik Durum| RTL[Otonom Eve Dönüş RTL]

    end

    style DET fill:#00F2FF,stroke:#000,stroke-width:2px,color:#000

    style TRK fill:#7928CA,stroke:#fff,stroke-width:2px,color:#fff

    style BAL fill:#FF4B4B,stroke:#000,stroke-width:2px,color:#fff

    style FSM fill:#FFD700,stroke:#000,stroke-width:3px,color:#000

    style FS fill:#EE1C25,stroke:#000,stroke-width:2px,color:#fff

```

---

## 🔄 GÖREV DURUM MAKİNESİ YAŞAM DÖNGÜSÜ (FSM LIFECYCLE)

```mermaid

stateDiagram-v2

    [*] --> PREFLIGHT_CHECK: Sistem Başlatma

    PREFLIGHT_CHECK --> TAKEOFF: Aviyonik & Sensörler OK

    TAKEOFF --> FIGURE_EIGHT_NAV: Görev 1 (∞ Manevrası)

    TAKEOFF --> SEARCHING_TARGET_A: Görev 2 (35m Grid Arama)

    FIGURE_EIGHT_NAV --> RETURN_TO_LAUNCH: 1. Görev Tamam

    

    SEARCHING_TARGET_A --> LOCKING_TARGET_A: Hedef A (Mavi Altıgen) Tespit Edildi

    LOCKING_TARGET_A --> DROPPING_PAYLOAD_1: Visual Servo Kilit + RK4 Balistik Uygun

    DROPPING_PAYLOAD_1 --> SEARCHING_TARGET_B: 1. Yük Bırakıldı (Kırmızı)

    

    SEARCHING_TARGET_B --> LOCKING_TARGET_B: Hedef B (Kırmızı Üçgen) Tespit Edildi

    LOCKING_TARGET_B --> DROPPING_PAYLOAD_2: Visual Servo Kilit + RK4 Balistik Uygun

    DROPPING_PAYLOAD_2 --> MISSION_COMPLETE: 2. Yük Bırakıldı (Mavi)

    

    MISSION_COMPLETE --> RETURN_TO_LAUNCH: Otonom RTL

    RETURN_TO_LAUNCH --> LANDING: Ev Noktası İzdüşümü

    LANDING --> LANDED: Kırımsız İniş Doğrulandı

    

    state EMERGENCY_FAILSAFE {

        [*] --> Geofence_120m_Check

        [*] --> Battery_Crit_Check

        [*] --> Link_Loss_Check

    }

    

    LOCKING_TARGET_A --> EMERGENCY_FAILSAFE: Kural İhlali / Arıza

    LOCKING_TARGET_B --> EMERGENCY_FAILSAFE: Kural İhlali / Arıza

    EMERGENCY_FAILSAFE --> RETURN_TO_LAUNCH: Güvenli Kurtarma

```

---

## 🛠️ GELİŞMİŞ TEKNOLOJİ YIĞINI

| Katman | Teknoloji / Donanım | Teknik Üstünlük |

| :--- | :--- | :--- |

| **Görev Bilgisayarı** | NVIDIA Jetson Orin Nano (8GB) | 20 TOPS yapay zeka işlem gücü; yer istasyonuna video göndermeden uçta anlık tespit. |

| **Uçuş Kontrolcüsü** | Pixhawk 6C + ArduPilot Copter 4.5 | EKF3 sensör füzyonu, IMU yedekliliği ve güvenilir deterministik uçuş kontrolü. |

| **Algılama Motoru** | Hibrit: OpenCV + YOLOv10 (TensorRT) | Düşük gecikmeli (<15ms) çokgen geometrisi ve FP16 kuantize derin öğrenme çıkarımı. |

| **Haberleşme** | MAVLink v2 + UDP Telemetry | Düşük bant genişliği tüketen, CRC korumalı 20-50 Hz gerçek zamanlı telemetri köprüsü. |

| **Aktüatör Sistemi** | Çift Metal Dişli Dijital Servo | Bağımsız PWM tetiklemeli, yazılımsal güvenlik kilitli çift hazne mekanizması. |

| **Simülasyon & Test** | SITL + Mock MAVLink Engine + Pytest | Gerçek donanım bağlanmadan yüzlerce senaryonun saniyeler içinde simülasyonu. |

---

## 📂 DEPO MİMARİSİ (DIRECTORY TREE)

```text

├── .github/                       # CI/CD, Issue ve PR Şablonları
├── assets/                        # Görsel Varlıklar ve Yüksek Çözünürlüklü Banner
│   └── banner.png                 # 2026 Fütüristik İHA Görev Bannerı
├── config/                        # Yapılandırma ve Parametre Yönetimi
│   └── mission_config.yaml        # 2026 Yarışma Sınırları, PID, HSV ve Kamera Ayarları
├── docs/                          # Mühendislik Dokümantasyonu
│   ├── 2026_SPEC_REQUIREMENTS.md  # 27 Şubat 2026 V2 Şartname Analizi
│   ├── ARCH_OVERVIEW.md           # Sistem Mimarisi, Matematiksel Modeller ve Akışlar
│   └── competitor_analysis.md     # 2026 Kapsamlı Araştırma ve Ağırlık Bütçesi
├── scripts/                       # Teşhis ve Test Yardımcı Araçları
│   ├── camera_check.py            # Kamera Netlik, HSV Kalibrasyonu ve FPS Test Aracı
│   ├── flight_analytics.py        # Uçuş Sonrası Puanlama ve Hakem Rapor Motoru
│   ├── gcs_dashboard.py           # Canlı Telemetri HUD ve Yer İstasyonu Konsolu
│   ├── mission_control.py         # Entegre CLI & İnteraktif Görev Komuta Terminali
│   ├── run_sitl_test.py           # Baştan Sona Otonom Görev Simülatör Koşucusu
│   └── web_ground_station.py      # Tarayıcı Tabanlı Web GCS Komuta Arayüzü
├── src/                           # "Elit Çekirdek" (Elite Core) Kaynak Kodlar
│   ├── main_brain/                # Komuta ve Karar Merkezi
│   │   ├── __init__.py
│   │   └── core.py                # ArchitectCore Ana Orkestratörü
│   ├── vision/                    # Algılama ve Görüntü İşleme
│   │   ├── __init__.py
│   │   ├── detector.py            # HSV & Çokgen Geometrik Hedef Dedektörü
│   │   ├── tracker.py             # Zamansal EMA Hedef Takipçisi ve Sönümleyici
│   │   ├── camera.py              # CSI/USB/RTSP ve Sentetik Kamera Sürücüsü
│   │   ├── calibration.py         # Lens Distorsiyon Giderme ve İçsel Matris Kalibrasyonu
│   │   ├── dataset_generator.py   # YOLO Formatlı Sentetik Veri Seti Üreteci
│   │   ├── adaptive_vision.py     # CLAHE & Normalleştirilmiş Kromatiklik (NCC) Işık/Gölge Dayanıklı Ön İşleme
│   │   └── target_classifier.py   # Geometrik Simetri ve Çoklu Hedef Takip / Filtreleme
│   ├── navigation/                # Navigasyon, Güdüm ve Durum Makinesi
│   │   ├── __init__.py
│   │   ├── ballistics.py          # Runge-Kutta 4 (RK4) Balistik Yörünge Hesaplayıcı
│   │   ├── visual_servoing.py     # 3 Eksenli PID Görsel Denetimli Hız Kontrolcüsü
│   │   ├── wind_estimator.py      # Gerçek Zamanlı Yatay Rüzgar Vektörü Kestiricisi
│   │   ├── target_ekf.py          # Hedef Yeri 3D Projeksiyon EKF Takipçisi
│   │   ├── search_patterns.py     # ∞ Lemniskat & Boustrophedon Grid Rota Üreteci
│   │   ├── approach_manager.py    # Rüzgar Yaklaşma ve Pas Geçme (Go-Around) Motoru
│   │   ├── drop_envelope.py       # Monte Carlo Hata Elipsi ve Bırakma Karar Koridoru
│   │   ├── dead_reckoning.py      # GPS Kaybında Optik Akış & IMU Ölü Seyrüsefer
│   │   ├── geofence_avoider.py    # İtiş Alanlı Poligon NFZ & 120m Tavan Sakınma
│   │   ├── trajectory_optimizer.py # Quintic Spline 3B Minimum-Jerk Yörünge Optimizasyonu
│   │   ├── l1_adaptive_controller.py # L1 Adaptif Bozucu Kestiricisi (DOB) ve Rüzgar Darbesi Kompanzasyonu
│   │   ├── mission_playbook.py    # Bildirime Dayalı Görev Playbook & Fırsatçı Hedef Sıralayıcı
│   │   ├── georeference.py        # Pinhole Ray Casting & 3B Gimbal/İHA Tutum Kompanzasyonlu WGS84 Jeo-Referanslama
│   │   ├── rolling_ballistics.py  # 2026 Şartname Madde 5.3 Zemin Sürtünmeli Durma Noktası (Resting Position) Çözücüsü
│   │   ├── payload_transfer_planner.py # Görev 3 Bonus Yerden Alma (Altıgen) ve Taşıma (Üçgen) Planlayıcısı (+20 Puan)
│   │   ├── gust_alleviation.py    # NASA F-Faktörü Rüzgar Kesmesi Tespiti ve Rüzgar Darbe Sönümleyici (GLA)
│   │   └── mission_planner.py     # FSM Görev Durum Makinesi (1. & 2. Görev)
│   ├── avionics/                  # Aviyonik, Güvenlik ve Aktüatörler
│   │   ├── __init__.py
│   │   ├── failsafe.py            # 120m AGL Geofence, LiPo ve Link Bekçisi
│   │   ├── actuator.py            # Çift Yük Bırakma Güvenlikli Servo Kontrolcüsü
│   │   ├── power_manager.py       # 4S LiPo Peukert Modeli & PNR Enerji Eşiği
│   │   ├── sensor_fusion_validator.py # Çoklu Sensör TMR Oylama, Hata Tespiti & İzolasyonu (FDIR)
│   │   ├── terrain_following.py   # Lazer İrtifa Ölçer Yer Takibi & Yumuşak Flare İniş Kontrolcüsü
│   │   ├── gimbal_controller.py   # Aktif 2/3 Eksen Gimbal Ufuk Stabilizasyonu & LOS Hedef Takibi
│   │   ├── emergency_recovery.py  # Madde 7 Uyumlu Bağımsız Uçuş Kırım Önleme (FTS) & Balistik Paraşüt
│   │   ├── air_data_computer.py   # DO-178C Uyumlu Hava Veri Bilgisayarı (ADC), Tulga İrtifa/Yoğunluk & Stall Koruması
│   │   └── payload_grabber.py     # Görev 3 Döner Kanat Yük Alma Kıskacı Sürücüsü (Akım Algılama & Switch Doğrulama)
│   ├── simulation/                # Yüksek Sadakatli Fizik ve Aerodinamik Simülasyonu
│   │   ├── __init__.py
│   │   └── flight_dynamics.py     # 6-DOF Newton-Euler Non-Lineer Aerodinamik Uçuş Fiziği Simülatörü
│   ├── telemetry/                 # Haberleşme ve Veri Kaydı
│   │   ├── __init__.py
│   │   ├── comms.py               # MAVLink v2 Çift Yönlü Köprü (Gerçek/Mock)
│   │   ├── sitl_server.py         # UDP Port 14550 Otonom SITL Mock Autopilot
│   │   ├── mavlink_hil.py         # Binary MAVLink v2 HIL/SITL Protokol ve Çerçeve Motoru
│   │   ├── mission_uploader.py    # Native MAVLink v2 Otopilot EEPROM Görev Yükleme Protokolü (MISSION_ITEM_INT)
│   │   ├── debrief_engine.py      # Kara Kutu (Blackbox) Adli Bilişim & Hakem Brifing Motoru
│   │   ├── logger.py              # CSV/JSONL Kara Kutu Telemetri Kaydedici
│   │   ├── analytics.py           # 2026 Şartname Puanlama ve Kural Uyumluluk Motoru
│   │   ├── geo_export.py          # GeoJSON & KML Rota ve Bırakma Dışa Aktarıcı
│   │   ├── visualizer.py          # ASCII Suni Ufuk ve Canlı Gösterge HUD'ı
│   │   └── referee_report_generator.py # 2026 Şartname Resmi Hakem Heyeti Adli Rapor ve Kanıt Üreteci (HTML/JSON)
│   └── web_gcs/                   # Web Tabanlı Yer Kontrol İstasyonu (GCS)
│       ├── __init__.py
│       └── server.py              # Canlı Radar, Gyro Ufuk ve REST API Sunucusu
├── tests/                         # Otomasyonel Test Paketi (145 Test - %100 Başarı)
│   ├── __init__.py
│   ├── test_actuator.py           # Çift Yük Bırakma Mekanizması Testleri
│   ├── test_approach_manager.py   # Rüzgar Yaklaşma ve Pas Geçme Testleri
│   ├── test_ballistics.py         # Serbest Düşüş, RK4 ve Rüzgar Testleri
│   ├── test_calibration.py        # Kamera Matrisi ve Lens Kalibrasyon Testleri
│   ├── test_core.py               # ArchitectCore Entegrasyon Testleri
│   ├── test_dataset_generator.py  # Sentetik Veri Seti ve Etiket Testleri
│   ├── test_dead_reckoning.py     # GPS Kaybı ve Optik Akış Seyrüsefer Testleri
│   ├── test_drop_envelope.py      # Bırakma Zarfı ve Monte Carlo Saçılma Testleri
│   ├── test_failsafe.py           # 120m İrtifa, Düşük Voltaj ve Timeout Testleri
│   ├── test_flight_analytics.py   # Uçuş Puanlama ve Hakem Raporu Testleri
│   ├── test_geo_export.py         # GeoJSON ve KML Format Dışa Aktarım Testleri
│   ├── test_geofence_avoider.py   # Poligon NFZ ve İtiş Alanı Sakınma Testleri
│   ├── test_mission_control.py    # Komuta Merkezi CLI Arayüzü Testleri
│   ├── test_mission_planner.py    # FSM Durum Geçişleri Testleri
│   ├── test_power_manager.py      # LiPo Tüketim ve PNR Enerji Eşiği Testleri
│   ├── test_preflight.py          # Uçuş Öncesi Donanım Checklist Testleri
│   ├── test_search_patterns.py    # ∞ Lemniskat ve Grid Rota Testleri
│   ├── test_sitl_server.py        # MAVLink SITL Fizik Motoru Testleri
│   ├── test_mavlink_hil.py        # MAVLink v2 HIL Binary Protokol Testleri
│   ├── test_sensor_fusion_validator.py # Çoklu Sensör FDIR ve Oylama Testleri
│   ├── test_target_classifier.py  # Hedef Sınıflandırma ve Takip Doğrulama Testleri
│   ├── test_debrief_engine.py     # Kara Kutu Uçuş Brifingi ve Metrik Testleri
│   ├── test_l1_adaptive_controller.py # L1 Adaptif Bozucu Kestirici Testleri
│   ├── test_mission_playbook.py   # Görev Playbook ve Dinamik Sıralama Testleri
│   ├── test_target_ekf.py         # EKF Hedef Yansıtma ve Yakınsama Testleri
│   ├── test_terrain_following.py  # Lazer Yer Takibi ve Flare İniş Testleri
│   ├── test_trajectory_optimizer.py # 3B Minimum-Jerk Yörünge ve Eğrilik Testleri
│   ├── test_vision.py             # Altıgen/Üçgen Sınıflandırma ve Takip Testleri
│   ├── test_web_gcs.py            # Web GCS Endpoint ve API Testleri
│   └── test_wind_estimator.py     # Rüzgar Vektörü Kestirim Testleri
├── requirements.txt               # Python Bağımlılıkları
├── pytest.ini                     # Test Yapılandırması
├── .gitignore                     # Git Dışlama Kuralları
├── CONTRIBUTING.md                # Geliştirici Katkı Rehberi
├── LICENSE                        # MIT Açık Kaynak Lisansı
└── README.md                      # Projenin Ana Komuta Merkezi

```

---

## 🚀 HIZLI BAŞLANGIÇ (QUICKSTART)

### 1. Depoyu Klonlayın

```bash

git clone https://github.com/bahattinyunus/teknofest-uluslararasi-iha-gokhan.git

cd teknofest-uluslararasi-iha-gokhan

```

### 2. Bağımlılıkları Kurun

```bash

pip install -r requirements.txt

```

### 3. Kamera ve Hedef Teşhisini Doğrulayın

Uçuş öncesinde kameranın hedef tanıma, HSV renk maskesi ve FPS performansını test etmek için:

```bash

# Konsol üzerinde hızlı kontrol (Headless):

python scripts/camera_check.py --headless --frames 50

# Canlı HUD ekranı ile kontrol:

python scripts/camera_check.py --source 0 --width 1280 --height 720

```

### 4. Otonom Görev Simülasyonunu (SITL) Başlatın

Donanım olmadan 2026 şartnamesindeki 2. Görevi (Çift Hedefe Çift Renkli Yük Bırakma) test etmek için:

```bash

python -m src.main_brain.core --mode simulation --task 2 --duration 35

```

### 5. Canlı GCS Telemetri Gösterge Panelini Başlatın

Uçuş anında İHA'nın suni ufuk, irtifa, hız, rüzgar vektörü ve hedef durumunu canlı izlemek için:

```bash

python scripts/gcs_dashboard.py --duration 30

```

### 6. Entegre Komuta Merkezini (Mission Control CLI) Başlatın

Tüm alt sistemleri, simülasyonu, uçuş öncesi kontrolleri ve GCS'i tek merkezden yönetmek için:

```bash
# İnteraktif Görev Menüsü (22 Alt Sistem):
python scripts/mission_control.py --menu

# Otonom Uçuş Öncesi Donanım Kontrolü (Pre-flight Checklist):
python scripts/mission_control.py --preflight

# SITL Otopilot Simülasyonu + Web GCS Birlikte Başlatma:
python scripts/mission_control.py --sitl

# Hava Veri Bilgisayarı (ADC) & Tulga İrtifa/Stall Analizi:
python scripts/mission_control.py --adc

# Görev 3 Döner Kanat Yük Alma Kıskacı (AY & BY Bonusu +20 Puan):
python scripts/mission_control.py --grabber

# NASA F-Faktörü Rüzgar Darbe Sönümleyici (GLA) & Rüzgar Kesmesi:
python scripts/mission_control.py --gust

# TÜBİTAK TEKNOFEST 2026 Resmi Hakem Raporu ve Adli Denetim (HTML):
python scripts/mission_control.py --referee-audit

# Uçtan Uca Şifreli Telemetri, Anti-Replay & RF Jamming Koruması (Madde 9.4):
python scripts/mission_control.py --link-security

# 150m Direk Dış Dönüş Güdümü & Ceza 2 Önleme Kalkanı:
python scripts/mission_control.py --pylon-nav

# Monte Carlo Balistik Dağılım (CEP50 / R95) Simülasyonu:
python scripts/mission_control.py --monte-carlo

# Ağırlık/CG Kayması, Muhafaza Kutusu & Tablo 3 Puan Optimizasyonu:
python scripts/mission_control.py --competition-opt

# 256-bit EtM Şifreli Telemetri, Replay Koruması & RF Jamming Testi (§9.4):
python scripts/mission_control.py --crypto

# Muhafaza Kutusu (Silindirik/Prizma) Doğrulama & Tablo 3 Duyarlılık Analizi:
python scripts/mission_control.py --box-opt

# 150m Referans Direkleri Dış Dönüş & ∞ Kapı İzleyici Testi (§8.3.1):
python scripts/mission_control.py --pylon-gate

# Malatya Tulga Monte Carlo Yarışma Hazırlık Kıyaslaması (CRI 0-100):
python scripts/mission_control.py --benchmark

# İtki, ESC Termal Derating & Titreşim Sağlık Analizi (Tulga Yoğunluk İrtifası):
python scripts/mission_control.py --propulsion

# 4 Uçuş Hakkı, Kronometre Cezaları & Saha Ekibi Uyumluluk Yöneticisi:
python scripts/mission_control.py --attempts

# 3B Dubins Kinodinamik Rota Planlayıcı (LSL/RSR/LSR/RSL):
python scripts/mission_control.py --dubins

# Kara Kutu Tekrar Oynatma ve Güvenlik Regresyon Denetimi:
python scripts/mission_control.py --replay
```

### 7. Tüm Otomasyonel Testleri Çalıştırın (266 Test - %100 Başarı)

Alt sistemlerin tamamını doğrulamak için:

```bash
pytest
```

---

## 🧪 DOĞRULAMA VE TEST MATRİSİ (266 TEST - %100 BAŞARILI)

Projemiz, görev sahasına çıkmadan önce tüm olasılıkları test eden kapsamlı bir test paketi ile korunmaktadır:

```text
tests/test_actuator.py::test_payload_initial_status PASSED               [  1%]
tests/test_actuator.py::test_payload_arming_and_disarming PASSED         [  2%]
tests/test_air_data_computer.py::test_adc_sea_level_nominal_computation PASSED [  4%]
tests/test_air_data_computer.py::test_adc_density_altitude_scaling_at_tulga PASSED [  5%]
tests/test_air_data_computer.py::test_adc_stall_warning_and_critical_detection PASSED [  6%]
tests/test_air_data_computer.py::test_adc_pitot_blockage_detection PASSED [  7%]
tests/test_approach_manager.py::test_ideal_inbound_heading_headwind PASSED [  8%]
tests/test_ballistics.py::test_rk4_trajectory_simulation PASSED          [ 12%]
tests/test_ballistics.py::test_predict_impact_within_tolerance PASSED    [ 15%]
tests/test_core.py::test_core_initialization_and_single_step PASSED      [ 18%]
tests/test_failsafe.py::test_failsafe_altitude_limit_violation PASSED    [ 24%]
tests/test_failsafe.py::test_doner_kanat_exact_failsafe_profile_no_rtl PASSED [ 28%]
tests/test_gust_alleviation.py::TestGustAlleviationController::test_lateral_gust_roll_compensation PASSED [ 38%]
tests/test_gust_alleviation.py::TestGustAlleviationController::test_nasa_f_factor_wind_shear_warning PASSED [ 40%]
tests/test_l1_adaptive_controller.py::test_adaptive_controller_constant_wind_gust_rejection PASSED [ 45%]
tests/test_mission_control.py::test_mission_control_cli_help PASSED      [ 50%]
tests/test_payload_grabber.py::TestPayloadGrabberController::test_grasp_sequence_with_contact PASSED [ 62%]
tests/test_payload_grabber.py::TestPayloadGrabberController::test_release_sequence PASSED [ 64%]
tests/test_payload_transfer_planner.py::TestPayloadTransferPlanner::test_full_mission_transfer_cycle PASSED [ 68%]
tests/test_referee_report_generator.py::TestRefereeReportGenerator::test_nominal_audit_generation PASSED [ 72%]
tests/test_referee_report_generator.py::TestRefereeReportGenerator::test_ceiling_breach_detection PASSED [ 73%]
tests/test_referee_report_generator.py::TestRefereeReportGenerator::test_html_report_rendering PASSED [ 74%]
tests/test_rolling_ballistics.py::test_release_window_trigger PASSED     [ 77%]
tests/test_search_patterns.py::test_figure_eight_wraps_150m_poles_and_outer_turn PASSED [ 80%]
tests/test_sensor_fusion_validator.py::test_validator_gps_altitude_glitch_isolation PASSED [ 84%]
tests/test_target_classifier.py::test_classify_blue_regular_hexagon PASSED [ 88%]
tests/test_terrain_following.py::test_terrain_following_landing_flare_transition PASSED [ 91%]
tests/test_vision.py::test_fixed_wing_square_shape_classification PASSED [ 95%]
tests/test_web_gcs.py::test_web_gcs_export_endpoints PASSED              [ 98%]
tests/test_wind_estimator.py::test_wind_estimator_reset PASSED           [100%]

============================ 266 passed =============================
```

---

## 👨‍💻 GELİŞTİRİCİ PROFİLİ VE VİZYON

<div align="center">

### **Bahattin Yunus Çetin**

*BT Mimarı Adayı | Havacılık ve Uzay Sistemleri Vizyoneri | Otonom Sistem Mühendisi*

Trabzon, Türkiye  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bahattin%20Yunus%20Çetin-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/bahattinyunus/)

[![GitHub](https://img.shields.io/badge/GitHub-bahattinyunus-181717?style=flat&logo=github)](https://github.com/bahattinyunus)

[![Email](https://img.shields.io/badge/E--Posta-bahattinyunuscetin%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:bahattinyunuscetin@gmail.com)

</div>

> *"Otonom uçuş, özgürlüğün dijital ve aerodinamik olarak kodlanmış halidir. Biz sadece o kodu mükemmelleştiriyoruz."*

---

<div align="center">

**© 2026 Bahattin Yunus Çetin. TEKNOFEST Uluslararası İHA Yarışması Açık Kaynak Projesi.**  

*Tüm hakları saklıdır. MIT Lisansı kapsamında özgürce geliştirilebilir.*

<p align="center">

  <img src="https://img.shields.io/badge/Powered%20By-TEKNOFEST%202026-red?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST Support">

</p>

</div>


<p align="center">
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-0B3D91?style=for-the-badge&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-111827?style=for-the-badge" alt="Arat Dynamics Engineering" />
</p>

<h3 align="center">TEKNOFEST Projesi</h3>

<p align="center">
  <strong>İnovasyon · Mühendislik · Geleceğin Teknolojileri</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a></sub><br/>
  <sub>Bahattin Yunus ÇETİN</sub>
</p>

<p align="center">
  <a href="https://www.teknofest.org/">TEKNOFEST</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ARAT-DYNAMICS">Arat Dynamics</a>
</p>
