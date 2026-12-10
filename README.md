<div align="center">

<img src="gorseller/logo.svg" alt="bilemio logosu" width="88">

# bilemio

**Günlük Türkçe kelime ve bilgi oyunları.**
Her gün üç oyun, herkese aynı bulmaca. Ücretsiz, üyeliksiz, tarayıcıda.

### [bilemio.com](https://bilemio.com)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

![bilemio ana sayfa: Bugünün oyunları](gorseller/ana-sayfa.png)

</div>

---

## Oyunlar

<table>
  <tr>
    <td align="center" width="33%"><img src="gorseller/ekle.png" alt="Ekle oyun tahtası" width="260"></td>
    <td align="center" width="33%"><img src="gorseller/beslik.png" alt="Beşlik oyun tahtası" width="260"></td>
    <td align="center" width="33%"><img src="gorseller/abece.png" alt="Abece oyun ekranı" width="260"></td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://bilemio.com/ekle">Ekle</a></b><br>Kök belli, doğru ekleri sırayla diz. 10 ek taşı, 5 deneme, süre yok.</td>
    <td valign="top"><b><a href="https://bilemio.com/kelime-oyunu">Beşlik</a></b><br>5 harfli Türkçe kelimeyi 6 denemede bul. 29 harflik Türkçe klavye.</td>
    <td valign="top"><b><a href="https://bilemio.com/abece">Abece</a></b><br>28 harf, 28 soru, 5 dakika. Her cevap o harfle başlar.</td>
  </tr>
</table>

### Ekle: Türkçeye özgü bir oyun

Ekle başka bir dildeki oyunun çevirisi değil; Türkçenin **sondan eklemeli** yapısından doğdu. Oyuncuya bir kök verilir (örneğin `KÖY`), altta 10 ek taşı durur. Doğru ekleri doğru sırayla dizip kelimeyi kurmak gerekir:

```
KÖY · LÜ · LER · İMİZ   →   köylülerimiz: bizim köyden olan insanlarımız
```

Her tahminden sonra taşlar renklenir: yeşil doğru yerde, sarı kelimede var ama yeri başka, soluk kelimede yok. Tepside her zaman 10 taş vardır, böylece taş sayısı kelimenin uzunluğunu ele vermez. Çeldiriciler de rastgele değildir:

- **Köke takılınca gerçek kelime kuranlar.** `KÖY` için `-LÜK` (köylük), `-DE` (köyde) ve `-DEN` (köyden) de anlamlıdır; oyuncu hangisinin bu kelimeye ait olduğunu düşünmek zorunda kalır.
- **Ünlü uyumu ikizleri.** Doğru ek `-LER` ise tepside `-LAR` da durur.

Oyun bitince kelime ekleriyle ve anlamıyla açılır.

---

## Öne çıkanlar

- **Günde bir bulmaca, herkese aynı.** Yeni oyunlar Türkiye saatiyle gece yarısı gelir.
- **Üyelik gerekmez.** İstatistik ve seri ilk oyundan itibaren tutulur. İstenirse e-posta ya da Google ile giriş yapılır ve cihazdaki oyunlar hesaba taşınır.
- **Paylaşılabilir sonuç.** Cevabı ele vermeyen renkli kare ızgarası (`bilemio Beşlik #12 4/6`).
- **Günlük kıyas.** Oyun bitince o gün bilenlerin oranı ve deneme dağılımı.
- **Arşiv.** Geçmiş günlerin kelimeleri ve Abece soruları ([bilemio.com/arsiv](https://bilemio.com/arsiv)). Abece cevapları dokununca açılır, yani dünün oyunu da oynanabilir.
- **Açık ve koyu tema**, mobil öncelikli tasarım, klavyeyle tam oynanış.

<div align="center">
  <img src="gorseller/arsiv.png" alt="Arşiv sayfası: Beşlik kelimesi ve Abece soruları" width="300">
</div>

---

## Nasıl çalışıyor

Bir Beşlik tahmininin yolculuğu: cevap sunucuda kalır, tarayıcıya sadece renkler döner.

```mermaid
sequenceDiagram
    autonumber
    actor O as Oyuncu
    participant T as Tarayıcı
    participant S as Supabase (Postgres)
    O->>T: Sayfayı açar
    T->>S: Bugünün oyunu
    S-->>T: Oyun no, tarih, önceki tahminler (cevap yok)
    O->>T: "LAMBA" yazar
    T->>S: Tahmin: LAMBA
    Note over S: Sözlükte var mı?<br/>Hak kaldı mı?<br/>Cevapla karşılaştır
    S-->>T: Renkler: ⬛🟩🟩⬛🟩
    O->>T: "RAMPA" yazar
    T->>S: Tahmin: RAMPA
    S-->>T: Bildin! Cevap ve günün kıyası artık açık
```

Birkaç mühendislik kararı:

- **Cevap oyun bitmeden tarayıcıya gitmez.** Her tahmin sunucuda kontrol edilir; tarayıcı sadece sonucu (renkler, doğru/yanlış) görür. Abece'nin soruları bile "Başla"ya basılmadan gelmez, sayaç sunucuda tutulur.
- **Türkçe harf işleme her iki tarafta birebir aynı.** `i/İ`, `ı/I` ve şapkalı harfler hem TypeScript'te hem Postgres'te aynı kurallarla normalleştirilir; iki taraf testlerle karşılaştırılır. `"i".toUpperCase()` hatası burada yok.
- **Anonim kimlik ilk hamlede açılır**, ilk ziyarette değil. Siteye bakıp çıkan kimse veritabanında iz bırakmaz.
- **Yönetim paneli yok.** İçerik dosyalarda hazırlanır, elle kontrol edilir, doğrulama scriptinden geçer ve script ile yüklenir. Site çalışırken hiçbir yapay zekâ servisine bağlanmaz.
- **Beşlik sözlüğü** açık kaynak Türkçe dil işleme kütüphanesi [Zemberek](https://github.com/ahmetaa/zemberek-nlp)'ten üretilir; günün cevapları ayrıca elle seçilmiş bir listeden gelir.
- **Çerezsiz ölçüm.** Ziyaret istatistikleri çerez kullanmadan tutulur; reklam ya da izleme çerezi yok.

---

## Tasarım

Dokunsal, basılabilir bir arayüz: 2px mürekkep kenarlıklar, bulanıksız sert gölgeler, hafif eğik çıkartma etiketler ve izometrik çizimler. Emoji ve gradyan yok.

- **Font:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), başlıktan oyun harflerine kadar tek font.
- **Renkler:** İznik çinilerinden esinlenen palet.

| | Açık | Koyu ("Sıcak gece") |
|---|---|---|
| Ana renk | ![#0B6E79](https://img.shields.io/badge/-0B6E79-0B6E79) | ![#4DB3BC](https://img.shields.io/badge/-4DB3BC-4DB3BC) |
| Doğru | ![#2A9A5E](https://img.shields.io/badge/-2A9A5E-2A9A5E) | ![#45B374](https://img.shields.io/badge/-45B374-45B374) |
| Var, yeri başka | ![#D29B2A](https://img.shields.io/badge/-D29B2A-D29B2A) | ![#D9A93A](https://img.shields.io/badge/-D9A93A-D9A93A) |
| Yanlış | ![#B8432F](https://img.shields.io/badge/-B8432F-B8432F) | ![#D8664F](https://img.shields.io/badge/-D8664F-D8664F) |
| Mürekkep | ![#12263A](https://img.shields.io/badge/-12263A-12263A) | ![#CFC5B4](https://img.shields.io/badge/-CFC5B4-CFC5B4) |

---

## Teknoloji

| Katman | Kullanılan |
|---|---|
| Ön yüz | Next.js 16 (App Router, Cache Components), React, TypeScript |
| Arayüz | Tailwind CSS 4, shadcn/ui, Radix |
| Arka uç | Supabase: Postgres, satır düzeyi güvenlik (RLS), RPC fonksiyonları, Auth |
| Giriş | E-posta (bağlantı ve kod), Google |
| Barındırma | Vercel (Frankfurt), alan adı ve DNS Cloudflare |
| E-posta | Resend |
| Test | Vitest, SQL ve uçtan uca RPC testleri |

---

<div align="center">

Bu repo bilemio'nun tanıtım sayfasıdır; oyunun kaynak kodu ve içeriği (sorular, bulmacalar, kelime listeleri) özeldir.<br>
© 2026 bilemio · Tüm hakları saklıdır.

**[bilemio.com](https://bilemio.com)** · [Nasıl oynanır](https://bilemio.com/nasil-oynanir) · [İletişim](https://bilemio.com/iletisim)

</div>
