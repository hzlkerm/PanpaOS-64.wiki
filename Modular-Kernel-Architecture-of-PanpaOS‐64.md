
# PanpaOS-64 Kernel Tasarımı

PanpaOS-64, x86_64 mimarisi üzerine Python tabanlı özgün bir kernel konseptidir. Hem teknik hem felsefi düzlemde modülerlik, açıklık ve dijital sezgi ile şekillenir.

---

## 🚀 Amaç ve Felsefe

- Sistemi “kodun niyetini sezebilen” yapılarla inşa etmek  
- Python ile alışılagelmiş kernel mimarisinin sınırlarını zorlamak  
- Güvenlik, sadelik ve esneklik ilkelerini bir araya getirmek

---

## ⚙️ Mimari Bileşenler

| Modül Adı          | Görev |
|---------------------|-------|
| `boot_manager.py`   | BIOS/UEFI açılış dizgesi, ekran çıkışı  
| `memory_core.py`    | Sanal bellek simülasyonu, sayfa yönetimi  
| `device_io.py`      | Basit klavye / ekran sürücüsü  
| `interrupts.py`     | IRQ yönetimi, exception handler  
| `task_scheduler.py` | Python-tabanlı görev kuyruğu ve öncelik  
| `syscalls.py`       | Basit sistem çağrıları tanımlama  
| `kernel_shell.py`   | Dahili terminal, komut yorumlayıcı  
| `fs_mock.py`        | Sanal dosya sistemi testi

---

## 💡 Teknik Notlar

- Python ile `x86_64` üzerinde gerçek zamanlı çalışabilirlik için PyBoot veya C gömülü modüller kullanılıyor  
- Dosya sistemi ve multi-tasking henüz prototip aşamasında  
- Grafiksel GUI yerine metin bazlı terminal deneyimi ön planda

---

## 📜 Kod Örneği

```python
# interrupts.py (basit exception handler)
def handle_exception(code):
    print(f"[PANPA KERNEL] Exception caught: {code}")
    halt_system()

