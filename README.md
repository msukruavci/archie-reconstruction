# ARCHIE: fotoğraftan 3B nesneye

ARCHIE senior projesinin rekonstrüksiyon tarafının ölçülmüş sonuçları. Bir oda fotoğrafından
tek bir mobilyanın 3B modelini üretmeye çalışıyoruz. Bu sayfa hangi modelleri denediğimizi,
hangisini neden seçtiğimizi ve çıkan mesh'leri tarayıcıda döndürülebilir halde gösteriyor.

**Site:** https://msukruavci.github.io/archie-reconstruction/

## Pipeline

```
oda fotoğrafı -> segmentasyon -> önünde engel varsa inpainting -> mesh üretimi -> ölçek
```

| adım | kullanılan | durum |
|---|---|---|
| Segmentasyon | rembg, SAM 3.1, Grounded SAM | ölçüldü |
| Inpainting | Qwen-Image-2.1 + PrunaAI Remove-Object LoRA, 6 adım | ölçüldü |
| Mesh üretimi | Hunyuan3D-2mv, 30 adım, octree 256 | ölçüldü |
| Ölçek | hiçbir model gerçek boyut vermiyor | çözülmedi |

## Ne ölçtük

- **Mesh modeli.** TripoSR ne gösterirsen göster tıknaz bir kutu veriyor; yassılık ile hatası
  arasındaki korelasyon -0.95. Hunyuan3D oranları koruyor. Hunyuan3D seçildi.
- **Kaç fotoğraf.** 100 nesne, 200 mesh. Üç fotoğraf tek fotoğrafı sadece 40 nesnede yendi.
  Kullanıcıdan tek fotoğraf isteyeceğiz.
- **Inpainting modeli.** Aynı 24 fotoğraf, üç model. Qwen her metrikte birinci. FLUX.2 Klein
  fotoğrafı bozmuyor ama nesneyi de silmiyor. SDXL yerine başka mobilya uyduruyor.
- **Qwen'in ayarları.** Kartın kendi 6 adımlık varsayılanı kazandı ve en hızlısı. Damıtmasız
  40 adım hem 3.6 kat yavaş hem daha kötü.
- **Oklüzyon.** 16 ürün, 112 mesh. Önünde nesne olunca mesh hatası üç katına çıkıyor.
  Inpainting bu hasarın %38'ini geri alıyor, 36 vakanın 27'sinde kazanıyor. Temiz haline
  hiç dönmüyor.

## Boyut sorusu

Hiçbir model gerçek dünya boyutu vermiyor. Üretilen mesh'in en uzun kenarı 200 koşunun hepsinde
sabit, gerçek boyuta gereken çarpan 8.5 kat yayılıyor. Çözüm modelden değil katalogdan gelecek:
kullanıcı zaten bir ürün seçiyor ve ürün sayfaları santimetre yayınlıyor.

## Veri ve lisanslar

Nesneler, fotoğraflar ve gerçek boyutlar: **Amazon Berkeley Objects (ABO), CC BY 4.0,
© Amazon.com.** Buradaki mesh'ler o fotoğraflardan üretilmiş türev eserlerdir.

| model | lisans |
|---|---|
| tencent/Hunyuan3D-2mv | tencent-hunyuan-community (AB, Birleşik Krallık ve Güney Kore hariç) |
| stabilityai/TripoSR | MIT |
| Qwen/Qwen-Image-2.1 | qwen-research, ticari kullanıma kapalı |
| FLUX.2 Klein 4B | Apache 2.0 |
| SDXL inpainting 0.1 | openrail++ |

Qwen ticari kullanıma kapalı olduğu için ürünleşme durumunda Apache 2.0 olan FLUX'a geçilmesi
gerekir; FLUX'ı silebilir hale getirme çalışması sürüyor.

## Yerel çalıştırma

```
python3 -m http.server 8731
```
sonra http://localhost:8731/

Tarayıcılar `.glb` dosyalarını ve modül scriptlerini `file://` üzerinden okumadığı için sayfaya
çift tıklamak yetmiyor.
