# Totem Renk Hesaplayıcı

Minecraft Java Edition'da totem partiküllerinin renk mantığını simüle eden araç.

## Nasıl çalışır

Oyun particle texture'ına vanilla tonu uygularken **multiply blending** kullanır:

```
sonuç = texture × vanilla_tonu / 255
```

Vanilla'da iki sabit ton var — yeşil `#4DA620` ve sarı `#C8A800`. Bu renk kodun içine hardcode edilmiş, OptiFine veya resource pack ile değiştirilemiyor.

## Kullanım

`index.html` dosyasını tarayıcıda aç, internet bağlantısı gerekmez.

**Texture → Sonuç:** Texture rengini ayarla, oyunda ne göreceğini gör.  
**Sonuç → Texture:** İstediğin rengi gir, hangi texture'ı koyman gerektiğini hesaplar. Fiziksel olarak imkânsız durumları da açıklar.

## Sınırlılıklar

Rengi tam kontrol etmek için vanilla resource pack yeterli değil — mod gerekiyor ([Custom Totem Particles](https://modrinth.com/mod/custom-totem-particles)).
