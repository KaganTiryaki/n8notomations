# n8notomations — Gemini Destekli n8n Otomasyon Koleksiyonu

Yapay zekâ (Google Gemini) ile güçlendirilmiş, **uçtan uca çalışmaya hazır 50 n8n iş akışı**. Her biri gerçek bir iş problemini çözer, ücretsiz/açık altyapı kullanır ve sıfırdan tasarlanmıştır.

> **Tasarım felsefesi:** Ücretli servis bağımlılığını en aza indir. AI için **Gemini** (cömert ücretsiz katman), depolama için **Google Sheets / Airtable free tier**, bildirim için **Telegram**, veri için **ücretsiz RSS & public API'ler** (Reddit JSON, YouTube RSS, wttr.in). Gereksiz vektör-DB/RAG katmanları yok — sade, anlaşılır, gerçekten çalışan akışlar.

---

## 📦 Otomasyonlar

### 🤖 AI_ML
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `form_translate` | Çok dilli iletişim formunu Gemini ile TR+EN'e çevirir, niyet sınıflandırır, Sheets'e loglar, ekibe mail atar | Webhook |
| `email_summarize` | Gelen müşteri e-postasını özetler; duygu + öncelik çıkarır, olumsuzlarda Telegram uyarısı | Yeni Gmail |
| `ticket_triage` | Destek talebini aciliyet/kategori/ekip olarak sınıflandırır; kritikleri anında yönlendirir | Webhook |
| `voice_transcribe` | Telegram sesli notunu Gemini ile transkribe eder, özet + yapılacaklar üretir | Telegram ses |

### ✉️ Email
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `invoice_parse` | Fatura e-postasını yapısal veriye çevirir (satıcı/tutar/vade), deftere ekler, vade hatırlatır | Yeni Gmail |
| `faq_autoreply` | SSS'leri bilgi tabanından güvenle yanıtlar (taslak olarak), gerisini insana bırakır | Yeni Gmail |
| `followup_email` | Bekleyen lead'lere kişiselleştirilmiş takip e-postası yazıp gönderir, sheet'i günceller | Günlük 10:00 |
| `email_digest` | Son 24 saatin okunmamış e-postalarını tek günlük brifinge dönüştürür | Günlük 08:00 |

### 📣 Social_Media
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `blog_crosspost` | Yeni blog yazısını platforma özel metinlerle LinkedIn + X'e paylaşır | Blog RSS |
| `youtube_to_facebook` | Yeni YouTube videosunu Gemini metniyle Facebook sayfasına çapraz paylaşır | YouTube RSS |
| `reddit_monitor` | Subreddit'i tarar, yüksek upvote'lu alakalı gönderileri Telegram'a düşer | Her 30 dk |
| `competitor_monitor` | Rakip Instagram story'lerini izler, istihbarat özeti çıkarır | Her 2 saat |
| `welcome_dm` | Yeni X takipçilerine kişiselleştirilmiş karşılama DM'i gönderir | Her 6 saat |
| `content_scheduler` | Airtable takvimindeki içerikleri caption'ı cilalanmış halde Instagram'da yayınlar | Her saat |
| `monthly_report` | Aylık metrikleri yöneticiye sunulacak anlatısal rapora dönüştürür | Ayın 1'i |
| `youtube_comments` | Video yorumlarını duygu + tema + SSS olarak özetler | Günlük 18:00 |
| `video_generator` | Konu kuyruğundan Gemini senaryosu + görseller + video üretip Drive'a yükler | Günlük 11:00 |

### ⏰ Productivity
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `morning_briefing` | Hava durumu + takvimi motive edici sabah brifingine çevirip Telegram'a yollar | Günlük 07:00 |

### 🛠️ DevOps
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `github_notify` | GitHub push'larını sade Türkçe özete çevirir, risk seviyesi belirler, ekibe bildirir | GitHub webhook |

### 💼 Sales (web tasarım satış botu pipeline'ı)
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `website_audit` | İşletmenin sitesini denetler, zayıf yönleri satış kancasına çevirir | Webhook |
| `no_website_finder` | Google Maps sonuçlarından sitesi olmayan = sıcak lead'leri ayıklar | Günlük 09:00 |
| `lead_enrich` | Lead'i zenginleştirir: ihtiyaç + uygunluk skoru + mesaj açısı | Webhook |
| `mockup_pitch` | Sektöre göre "yeni siteniz böyle olur" teklif e-postası yazar | Webhook |
| `cold_email_send` | Kuyruktaki lead'e kişiselleştirilmiş soğuk e-posta gönderir | Günlük 09:00 |
| `followup_sequence` | Cevap vermeyene 3 adımlı takip mesajı dizisi | Günlük 10:00 |
| `reply_classifier` | Gelen yanıtı ilgili/ilgisiz/soru/çıkış olarak sınıflar | Yeni Gmail |
| `hot_lead_alert` | E-postada satın alma sinyali yakalarsa anında Telegram bildirir | Yeni Gmail |
| `booking_link_sender` | İlgilenen lead'e randevu (Calendly) linki yollar | Webhook |
| `proposal_generator` | Sektör + bütçeye göre yapılandırılmış teklif üretir | Webhook |
| `crm_logger` | Her lead etkileşimini durum etiketiyle pipeline'a kaydeder | Webhook |
| `email_verifier` | Gönderim öncesi adresi doğrular (bounce/itibar koruması) | Webhook |
| `lead_scorer` | Ham lead'leri 1-100 skorlar, günlük sıcak liste çıkarır | Günlük 08:00 |
| `competitor_site_compare` | Prospect sitesini rakiple kıyaslayıp kanca üretir | Webhook |
| `instagram_dm_outreach` | Prospect'e kişiselleştirilmiş DM metni üretir (onaya yollar) | Her 30 dk |

### 🧰 Business
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `whatsapp_autoreply` | Gelen WhatsApp mesajına Gemini ile yanıt üretir ve gönderir | Webhook |
| `review_responder` | Google yorumlarına markaya uygun yanıt taslakları yazar | Günlük 12:00 |
| `testimonial_collector` | Proje teslimi sonrası nazik referans isteme e-postası | Webhook |
| `invoice_reminder` | Vadesi yaklaşan/geçen faturalara hatırlatma e-postası | Günlük 11:00 |
| `meeting_notes` | Toplantı transkriptinden karar + aksiyon maddeleri çıkarır | Webhook |
| `customer_onboarding` | Yeni müşteriye karşılama + sonraki adımlar e-postası | Webhook |
| `churn_alert` | Uzun süredir sessiz müşterileri tespit edip uyarır | Günlük 09:00 |
| `upsell_suggester` | Profil bazlı ek hizmet (bakım/SEO/reklam) önerileri | Günlük 14:00 |
| `expense_logger` | Fiş/fatura e-postalarını yapısal gider verisine çevirir | Yeni Gmail |
| `daily_standup` | Ekip güncellemelerini derli toplu standup özetine çevirir | Günlük 09:00 |

### ✍️ Content
| Akış | Ne yapar | Tetikleyici |
|------|----------|-------------|
| `lead_magnet_delivery` | Form dolduran kişiye teşekkür + indirme linki e-postası | Webhook |
| `seo_keyword_ideas` | Niş için arama amacına göre anahtar kelime + başlık fikri | Günlük 08:00 |
| `blog_writer` | Konu kuyruğundan SEO uyumlu blog taslağı yazar | Günlük 07:00 |
| `social_repurpose` | Bir metni 5 ayrı sosyal medya gönderisine dönüştürür | Webhook |
| `newsletter_digest` | RSS içeriklerini akıcı haftalık bülten metnine çevirir | Günlük 16:00 |
| `sentiment_dashboard` | Geri bildirimleri duygu skoru + temalara özetler | Günlük 18:00 |

---

## 🚀 Kurulum

### 1. Gemini API anahtarı (ücretsiz)
- [aistudio.google.com](https://aistudio.google.com) → **Get API key**

### 2. n8n'e içe aktar
- n8n → **Workflows → Import from File** → ilgili `.json` dosyasını seç

### 3. Kimlik bilgilerini bağla
İçe aktardıktan sonra her akış kullandığı servisin credential'ını ister. Akışlarda geçen placeholder'lar:

| Placeholder | Credential türü | Nereden |
|-------------|-----------------|---------|
| `Google Gemini` | Google Gemini(PaLM) Api | aistudio.google.com |
| `Gmail` / `Google Sheets` / `Google Calendar` / `Google Drive` | Google OAuth2 | Google Cloud Console |
| `Telegram Bot` | Telegram API | @BotFather |
| `Airtable` | Airtable Token | airtable.com/create/tokens |
| `GitHub` | GitHub API | GitHub → Settings → Tokens |
| LinkedIn / X / Facebook | OAuth2 / Page Token | ilgili geliştirici portalı |
| WhatsApp / Places / My Business | HTTP (URL'de token) | Meta / Google Cloud Console |

### 4. Placeholder değerlerini doldur
`YOUR_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`, `YOUR_CHANNEL_ID` gibi büyük harfli alanları kendi değerlerinle değiştir.

---

## 🧩 Teknik notlar
- **Model:** Tüm AI node'ları `models/gemini-2.0-flash` kullanır — hızlı ve ücretsiz katmana uygun. n8n arayüzünden değiştirilebilir.
- **JSON çıktı:** Yapısal veri gereken yerlerde Gemini `jsonOutput` modunda çalışır, sonuç `{{ $json.content.* }}` ile okunur.
- **Hata yönetimi:** Kritik akışlarda `onError` dalı veya IF/Switch ile koşullu yönlendirme bulunur.
- **Dokümantasyon:** Her akışta ne yaptığını anlatan bir Sticky Note vardır.

---

*Bu koleksiyon, yapay zekâ destekli geliştirme yaklaşımıyla sıfırdan kurgulanmıştır. Her akış bağımsız olarak içe aktarılıp çalıştırılabilir.*
