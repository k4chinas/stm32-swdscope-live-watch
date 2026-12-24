# stm32-swdscope-live-watch

**Türkçe** · [English](#english)

STM32 kartındaki değişkenleri ST-LINK üzerinden, işlemciyi durdurmadan canlı izleyen Python aracı.
Değerleri tarayıcıda grafik olarak gösterir, dosyaya kaydeder ve istenirse başka bir programa yollar.

STM32CubeIDE'deki *Live Expressions* ile aynı yolu kullanır. Koda bir şey eklemek ya da UART bağlamak
gerekmez, ST-LINK kablosu yeterli.

### Neler yapıyor

- Değişkenleri projenin `.elf` dosyasından bulur, tiplerini kendisi çözer (`float`, struct, dizi)
- Canlı grafik çizer, kayıt alır ve kayıtları sonradan oynatır
- Tetikleyici: `hata > 5` gibi bir koşul olunca öncesiyle birlikte kaydeder
- Çalışan karta değer yazar (PID katsayısı, eşik gibi)
- Veriyi `--stream` ya da UDP ile başka programa aktarır

### Çalıştırma

Gerekenler: Python 3.11 veya üstü, STM32CubeIDE ya da STM32CubeProgrammer, ST-LINK. Ek Python paketi yok.
Windows'ta denendi.

1. Depoyu indirin (*Code > Download ZIP*) ve klasöre çıkarın.
2. `swdscope/Arayuzu-Ac.bat` dosyasına çift tıklayın, ya da:

```bash
cd swdscope
python swdscope.py --web
```

3. Açılan sayfada (`http://127.0.0.1:8730`) projenin `.elf` dosyasını seçin, değişkenleri işaretleyin ve
   **Canlı veriyi çek** deyin.

ST-LINK aynı anda tek programa bağlanır. CubeIDE'de debug açıksa önce onu kapatın.

### Dosyalar

| Yer | İçerik |
|---|---|
| [`swdscope/README.md`](swdscope/README.md) | Komutlar, dosyalar ve testler |
| [`swdscope/KILAVUZ.md`](swdscope/KILAVUZ.md) | Ayrıntılı kılavuz: tetikleyici, kayıt biçimi, hız, sık sorunlar |
| [`swdscope/examples`](swdscope/examples) | Veriyi kendi programınıza alma örneği |

## English

A Python tool that watches the variables of an STM32 live over ST-LINK, without halting the core. It plots the
values in the browser, saves them to a file and can send them to another program.

It works the same way as *Live Expressions* in STM32CubeIDE. No extra code or UART wiring is needed, only the
ST-LINK cable.

### What it does

- Finds the variables in the `.elf` file of the project and works out their types (`float`, structs, arrays)
- Draws live plots, records the data and replays the recordings
- Trigger: records when a condition like `hata > 5` becomes true, including the samples before it
- Writes values to the running board (PID gains, thresholds)
- Sends the data to other programs with `--stream` or UDP

### How to run

You need Python 3.11 or newer, STM32CubeIDE or STM32CubeProgrammer, and an ST-LINK. No extra Python packages.
Tried on Windows.

1. Download the repository (*Code > Download ZIP*) and extract it.
2. Double-click `swdscope/Arayuzu-Ac.bat`, or run:

```bash
cd swdscope
python swdscope.py --web
```

3. On the page that opens (`http://127.0.0.1:8730`), select the `.elf` file of your project, tick the variables
   and press **Canlı veriyi çek** (get live data).

ST-LINK accepts one program at a time, so close the CubeIDE debug session first. The interface and the detailed
guide are in Turkish, [`swdscope/README.md`](swdscope/README.md) has an English section.
