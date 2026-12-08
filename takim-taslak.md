# Takım skill'i: taslak (v0.1, kod yok)

Sade Kod'dan ayrı, Community'ye eklenmeyecek. Sade Kod'un 5 kuralı her işçiye iş talimatı olarak girer, yeni kural eklenmez.

## Yapı (Seçenek A)
Yönetici = senin konuştuğun ana oturum (Sonnet, yüksek efor). İşçiler ve denetçi ana oturumun hemen altında çalışır (1 katman, iç içe ajan yok).
Büyük yeni projede yönetici yalnız planlama için Opus'lu, salt okunur bir planlayıcı alt-ajan çağırır; o `PLAN.md` taslağını yazar.

## Dosyalar (her rol düz markdown, başlık kısmı çalışmak için şart)
- `SKILL.md`: akış, limitler, ilk çalışmada kontroller.
- `yonetici.md`: planlar, dağıtır, yükseltir, sana onay sorar.
- `planlayici.md`: Opus, salt okunur, sadece `PLAN.md` üretir (yalnız büyük yeni projede).
- `isci.md`: tek görev yapar. Model ve efor çağrıda verilir (Haiku mekanik, Sonnet normal).
- `denetci.md`: Sonnet orta efor, dosya yazma araçları kapalı, testleri çalıştırır.

## Akış
1. İş gelir. Yeni ve büyük proje ise planlayıcı `PLAN.md` çizer: özellik listesi, her özellik için kabul testi, hangi dosya kimin. Sen bir kez onaylarsın. Küçük/orta işte yönetici planı kendisi çizer.
2. Yönetici işleri bağımsız dosyalara böler. Aynı dosyaya iki işçi girmez (Kural 4).
3. İşçiler paralel çalışır (tavan kişi ayarlı, varsayılan 3-4).
4. Denetçi taze bağlamda okur, testleri çalıştırır, işçinin raporuna güvenmez.
5. Test kırmızıysa yükselt. Yeşilse iş biter.

## Yükseltme
Haiku 1 deneme → Sonnet 2 deneme → Opus. "Çözemedi" = test kırmızı kalması. Her deneme yeni çağrıdır, öncekinin hatası özet olarak eklenir. Opus da çözemezse dur ve sana dön.

## Efor önerisi (ölçülmedi)
Haiku düşük/orta, Sonnet orta, planlayıcı Opus yüksek, denetçi Sonnet orta.

## Durma koşulları
- Görev başına en fazla deneme: 4 (Haiku 1 + Sonnet 2 + Opus 1).
- Bütçe tavanı: deneme ve görev sayısı üzerinden (harcamayı okumak doğrulanmadı).
- Yıkıcı işlem (silme, üzerine yazma, yeni kütüphane): dur, bir kez sor. İşçi sormaz, yöneticiye "onay gerekli" döner.
- Takılınca sessiz durmaz, 4 satırlık raporla "şurada tıkandım" der.

## Haiku kuralları
- Yalnız dar kapsamlı, testle doğrulanan mekanik iş: dosya okuma, arama, küçük düzenleme, basit test.
- Bağlamı 100K token altında tut (üstünde fiyat 5 katına çıkıyor, kaynak ikinci el).
- İlk birkaç işte gerçek token ve deneme sayısını kaydet.

## İş raporu (her işçi, 4 satır)
1. Ne değişti (kaç satır). 2. Nasıl denenir. 3. Neyi kontrol edemedim. 4. Nasıl geri alınır.

## İlk çalışmada skill'in kontrol edeceği şeyler
- Oturum Sonnet/yüksek değilse seni uyarır (modeli kendisi değiştiremez).
- `CLAUDE_CODE_EFFORT_LEVEL` tanımlıysa uyarır: tüm efor ayarlarını ezer.
- "Kullanıcı bu skill'i çağırdıysa ajan başlatma izni verilmiştir" (ortam kuralı açık talep ister).

## Ölçülmemiş / doğrulanmamış varsayımlar
1. Kurulu Claude Code sürümü çağrıda `effort` parametresini (v2.1.292+) destekliyor mu.
2. Haiku'nun hangi efor seviyelerini kabul ettiği (kaynaklar medium'u varsayılan diyor, ikinci el).
3. Yöneticinin "mekanik / normal" ayrımını doğru yapacağı.
4. Haiku-önce merdiveninin Sonnet-doğrudan'dan ucuz olduğu (iş başı maliyet ölçülmedi).
5. Oturum içinde harcamanın okunabildiği (bütçe tavanı SDK'da var, burada doğrulanmadı).
6. Paralel tavan yalnız talimattır. Sert sınır: `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`.
7. "Salt okunur" denetçi: `Edit/Write` kapatılır ama testler için `Bash` açık kalır, `Bash` yazabilir. Koruma yazılı kuraldır.
8. Sade Kod'un işçiye `skills` başlığıyla adıyla yüklenip yüklenmediği (denenmedi). Güvenli yol: 5 kuralı `isci.md` içine kopyalamak.
9. Arka plandaki işçinin kullanıcıya soru soramayacağı.
10. Fiyat ve Terminal-Bench rakamları ikinci el kaynaklardan. Anthropic fiyat sayfasından kontrol et.

## Sonraki adım
Onaylarsan: önce `isci.md` + `denetci.md` ile tek küçük görevde Haiku ve Sonnet'i yan yana dene, token ve deneme sayısını yaz. Sonra kalan dosyalar.
