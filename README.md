# AkıllıBant

**pH'a duyarlı, rengini telefonla okuyabileceğin akıllı yara bandı prototipi.**

Evde bakım gören hastalarda (özellikle diyabetlilerde) yara enfeksiyonunun pansuman açılmadan, erkenden fark edilmesine yardımcı olmayı hedefler. AkıllıBant **tanı koymaz**; yalnızca erken uyarı verir.

**Uygulamayı dene:** https://nisagoktas.github.io/akillibant/

## Nasıl çalışır?

- **Aljinat film:** Sodyum aljinat ve gliserinden yapılan, kalsiyum klorürle çapraz bağlanmış film bandın gövdesini oluşturur.
- **Kırmızı lahana antosiyanini:** Ortamın pH'ına göre renk değiştirir. pH 5'te mor tonlarında, pH 8–9'da mavi/turkuaz görünür. Sağlıklı cilt pH'ı yaklaşık 4,2–5,6, enfekte yaralarda 7,3 ve üzeridir.
- **Sarı kantaron yağı (P3 serisi):** Literatürde anti-biyofilm potansiyeli bildirilmiştir. Bu çalışmada antibakteriyel etkisi test edilmemiştir.
- **Telefonla okuma:** Bandın fotoğrafı çekilir; yapay zekâ modeli rengi "Normal" ya da "Riskli" olarak sınıflandırır. Güven %70'in altında kalırsa karar vermez, "Emin olamadım, tekrar çek" der.

## Uygulama ve model

- Web uygulaması (HTML/JavaScript, GitHub Pages) tarayıcıda çalışır, kurulum gerekmez.
- Model: Google Teachable Machine (TensorFlow.js), iki sınıf: Normal ve Riskli.
- Fotoğraflar cihazda işlenir, hiçbir yere gönderilmez.
- Model bağlantısı `index.html` içindeki `MODEL_URL` satırındadır.

## Deney ve sonuçlar (ön prototip)

- 3 seri (P1 pilot, P2 sade, P3 kantaron yağlı), toplam 6 film üretildi; 30 parça pH 5, 7, 8 ve 9 su banyolarında test edildi. Üç seride de pH arttıkça renk maviye/turkuaza kaydı; en belirgin geçiş P3'te görüldü.
- Eğitim: 17 parçadan 100 fotoğraf (50 Normal: pH 5; 50 Riskli: pH 9 ve P3'ün pH 8'i).
- Sınav: Eğitimde hiç görülmeyen bir filmden 4 parça, 40 fotoğraf. Yanlış sınıf kararı yok; 35'i (%87,5) net doğru, 5'inde güven eşiğin altında kaldığı için "Emin olamadım" denildi.
- Bu sonuçlar küçük bir testin **kavram kanıtıdır**.

## Sınırlar

Laboratuvarsız ön prototiptir. Test suları deiyonize su bazlıdır, gerçek yara sıvısı değildir. Antibakteriyel etki ve gerçek yara ortamı test edilmemiştir. Tanı koymaz; yaranla ilgili endişen varsa bir sağlık kuruluşuna başvur.

## Proje sahibi

Nisa Nur Göktaş — Kütahya Dumlupınar Üniversitesi, Biyoloji (örgün lisans) · Anadolu Üniversitesi Açıköğretim, Yönetim Bilişim Sistemleri

Turkcell Yarının Teknoloji Liderleri 2027 başvurusu için hazırlanmıştır.
