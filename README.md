# Pardus Cihazımı Bul

Pardus bilgisayarının konumunu aynı Wi-Fi ağındaki bir cihazdan web paneli üzerinden görüntüleyen yerel prototip. Yalnızca kendi cihazınızda veya açık izinle kullanın. Bu sürüm internet üzerinden uzaktan takip sunmaz.

## Gereksinimler

- Pardus GNOME ve amd64 işlemci
- Kurulum için internet bağlantısı
- Bilgisayar ve görüntüleme cihazı için aynı güvenilir Wi-Fi ağı

## Konum doğruluğu

BeaconDB yedek kaynağı kullanıldığında gösterilen konum yaklaşık olabilir. Düşük hassasiyetli bir sonucu kesin adres olarak yorumlamayın. Panel açılmıyorsa önce iki cihazın aynı ağda olduğunu kontrol edin. Hata bildirirken koordinatları, panel adresini ve kişisel bilgileri gizleyin.

## Kurulum

1. [Orijinal takım sürümü 0.1.7 `.deb` paketini indirin.](https://github.com/techasl7585/parduscihazimibul/releases/download/v0.1.7/pardus-cihazimi-bul_0.1.7_amd64.deb)
2. İndirilen pakete çift tıklayın.
3. Pardus Paket Kurucu'da **Kur** düğmesine basın.
4. İstendiğinde sistem parolanızı girin.
5. İki cihazı aynı Wi-Fi ağına bağlayın.
6. Uygulamalar menüsünden **Pardus Cihazımı Bul** uygulamasını açın.

Terminal kullanmak zorunlu değildir. Kurulum paketi gerekli Python, GTK,
GeoClue ve ağ bileşenlerini Pardus depolarından otomatik olarak kurar; arka plan
servisini oluşturur ve sistem başlangıcında etkinleştirir.

İlk kurulum sırasında bağımlılıkların indirilebilmesi için internet bağlantısı
gerekir.


## Ne işe yarar?

- Kullanıcı **Konumumu Paylaş** düğmesine basarak paylaşımı başlatır.
- Bilgisayar kendi konumunu kendi konum kaynaklarıyla belirler ve Konumu Web Panelinde Paylaşır.
- Uygulama web paneli adresini gösterir.
- Web paneli telefon, tablet ve bilgisayar tarayıcılarında açılır. 
- Cihazın Konumu, son görülme zamanı, yerel IP adresi ve konum
  doğruluğu gösterilir.

- Web paneli 8 haneli erişim koduyla korunur.
- Kullanıcı paylaşımı durdurduğunda cihaz kaydı web panelinden kaldırılır.

## Nasıl çalışır?

```mermaid
flowchart LR
    A["Konumumu Paylaş"] --> B["Pardus konum kaynakları"]
    B --> C["Yerel arka plan servisi"]
    C --> D["Aynı ağdaki web paneli"]
```

Uygulama konumu aşağıdaki sırayla arar:

1. **Pardus Konum Servisi (GeoClue):** GPS, modem ve desteklenen sistem konum
   kaynaklarını kullanır.
2. **Positon Wi-Fi konumu:** GeoClue sonuç vermezse bilgisayarın çevresinde
   gördüğü Wi-Fi erişim noktalarından konum hesaplar. Yüksek Hassasiyet
3. **BeaconDB:** Diğer kaynaklar sonuç üretmezse son yedek konum kaynağı olarak
   kullanılır. Düşük Hassasiyet

