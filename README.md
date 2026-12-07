# Spor Salonu ve Kişiselleştirilmiş Fitness Takip Uygulaması

> Bu doküman, projenin genel tanıtımını, teknik altyapısını, kurulum adımlarını ve geliştirme yol haritasını içerir.

## 1. Proje Künyesi

| Proje Künye Alanı | Proje Bilgileri |
|---|---|
| **Projenin Adı** | Spor Salonu ve Kişiselleştirilmiş Fitness Takip Uygulaması |
| **Projenin Konusu ve Amacı** | Spor salonu yönetimini, üyelik işlemlerini, kişisel vücut ölçümlerini, antrenman programlarını, beslenme takibini ve yapay zekâ destekli kişiselleştirilmiş önerileri tek bir platformda birleştirmek |
| **Hedef Kitle** | Spor salonu yöneticileri, antrenörler ve spor salonu üyeleri |
| **Kullanılan Temel Teknolojiler** | Next.js, NestJS, TypeScript, PostgreSQL, Redis, REST API, JWT, RBAC, Docker ve yapay zekâ API entegrasyonu |
| **Proje Mimarisi** | Modüler Monolit |
| **Canlı Sunucu (Demo) URL** | Henüz yayınlanmadı |
| **GitHub Kaynak Kod Linki** | Henüz eklenecek |
| **Öğrencinin Adı Soyadı** | Mustafa Yol |
| **Öğrenci Programı** | Yapay Zekâ Operatörlüğü |
| **Üniversite** | Bartın Üniversitesi |
| **Teslim Tarihi** | GG.AA.2026 |

## 2. Projenin Amacı

Bu projenin amacı, spor salonlarında gerçekleştirilen üyelik, antrenman, ölçüm ve gelişim takip işlemlerini dijital bir ortamda birleştirmektir.

Kullanıcılar sisteme kayıt olarak kişisel bilgilerini, boy, kilo ve spor hedeflerini girebilir. Belirli aralıklarla vücut ölçümlerini kaydederek gelişimlerini grafikler üzerinden takip edebilir.

Yapay zekâ desteği sayesinde kullanıcının hedefleri, geçmiş ölçümleri ve antrenman bilgileri değerlendirilerek kişiselleştirilmiş öneriler sunulması amaçlanmaktadır.

## 3. Temel Özellikler

- **Yönetici Paneli:** Üye ekleme, silme, üyelik durumlarını yönetme ve sistem ayarları.
- **Rol Yönetimi:** Yönetici, antrenör ve üye yetkilendirmeleri.
- **Üye Kayıt Sistemi:** Kullanıcı kaydı, profil oluşturma ve kişisel bilgilerin yönetimi.
- **Vücut Ölçüm Takibi:** Boy, kilo, yağ-kas oranı, omuz, göğüs, kol, bel ve basen ölçümlerinin kaydedilmesi.
- **Gelişim Grafikleri:** Kullanıcının zaman içerisindeki fiziksel değişiminin görselleştirilmesi.
- **Antrenman Yönetimi:** Kişiye özel antrenman programları ve egzersiz takibi.
- **Egzersiz İçerikleri:** Hareketlerin görsel ve video içerikleriyle gösterilmesi.
- **Yapay Zekâ Asistanı:** Kullanıcının sorularını cevaplayan ve kişiselleştirilmiş öneriler sunan asistan.
- **Beslenme Takibi:** Günlük beslenme, kalori ve makro besin takibi.
- **Su ve Uyku Takibi:** Günlük su tüketimi ve uyku alışkanlıklarının kaydedilmesi.
- **Sosyal Alan:** Üyelerin gönderi paylaşabilmesi ve etkileşim kurabilmesi.
- **Başarı Rozetleri:** Kullanıcıların hedeflerine ve aktivitelerine göre başarı kazanması.

## 4. Yapay Zekâ Kullanımı

Projede yapay zekâ, kullanıcıların fitness hedeflerine daha uygun öneriler alabilmesi için kullanılacaktır.

Yapay zekâ sisteminin temel görevleri:

1. Kullanıcının profil ve hedef bilgilerini değerlendirmek.
2. Geçmiş vücut ölçümlerini analiz etmek.
3. Kullanıcının gelişim sürecini yorumlamak.
4. Antrenman ve beslenme konusunda kişiselleştirilmiş öneriler sunmak.
5. Kullanıcının sorularını cevaplayan bir AI asistanı olarak çalışmak.

Yapay zekâ, uygulamanın iş kurallarının yerine geçmeyecek; öneri ve analiz katmanı olarak kullanılacaktır. Ölçüm kayıtları, üyelik işlemleri ve temel hesaplamalar uygulamanın kendi servisleri tarafından gerçekleştirilecektir.

## 5. Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| Next.js | Kullanıcı arayüzü ve web uygulaması |
| TypeScript | Tip güvenli yazılım geliştirme |
| NestJS | Backend ve REST API |
| PostgreSQL | İlişkisel veritabanı |
| Redis | Önbellekleme ve geçici veriler |
| JWT | Kimlik doğrulama |
| RBAC | Rol tabanlı yetkilendirme |
| Argon2id | Güvenli parola hashleme |
| Docker | Uygulamanın konteyner ortamında çalıştırılması |
| Yapay Zekâ API | AI asistanı ve kişiselleştirilmiş öneriler |
| Git / GitHub | Sürüm kontrolü ve kaynak kod yönetimi |

## 6. Dokümantasyon

Projenin geliştirme sürecinde aşağıdaki dokümanlar kullanılacaktır:

- `README.md` — Projenin tanıtımı, kurulumu ve genel özellikleri.
- `PROJE_MAKALESI.md` — Problem tanımı, çözüm yaklaşımı, hedef kitle ve proje amacı.
- `ROADMAP.md` — 15 fazdan oluşan geliştirme yol haritası.
- `TEKNOLOJILER.md` — Kullanılan teknolojiler ve teknik açıklamaları.
- `TODO.md` — Yapılacak işler ve tamamlanma durumları.
- `PROGRESS.md` — Projenin geliştirme sürecindeki ilerlemesi.
- `API.md` — Backend servisleri ve API uç noktaları.
- `DATABASE.md` — Veritabanı tabloları ve ilişkileri.
- `AI_SYSTEM.md` — Yapay zekâ çalışma mantığı ve entegrasyon yapısı.
- `TESTS.md` — Test senaryoları ve kontrol listesi.

## 7. Geliştirme Yol Haritası

Proje toplam 15 faz üzerinden geliştirilecektir.

| Faz | Açıklama |
|---|---|
| Faz 0 | Proje planlaması ve teknik altyapı hazırlığı |
| Faz 1 | Proje kurulumu ve geliştirme ortamı |
| Faz 2 | Veritabanı tasarımı ve bağlantıları |
| Faz 3 | Kullanıcı kayıt ve giriş sistemi |
| Faz 4 | Rol ve yetki yönetimi |
| Faz 5 | Yönetici paneli ve üye yönetimi |
| Faz 6 | Üye profili ve kişisel bilgiler |
| Faz 7 | Vücut ölçümü ve gelişim grafikleri |
| Faz 8 | Antrenman programı ve egzersiz yönetimi |
| Faz 9 | Yapay zekâ entegrasyonu ve kişiselleştirilmiş analiz |
| Faz 10 | Beslenme ve makro besin takibi |
| Faz 11 | Su, uyku ve günlük alışkanlık takibi |
| Faz 12 | Sosyal alan ve başarı rozetleri |
| Faz 13 | Test, güvenlik ve hata kontrolleri |
| Faz 14 | Bakım, izleme ve sürüm iyileştirme |

## 8. Proje Mimarisi

Proje, modüler monolit mimarisi kullanılarak geliştirilecektir.

```text
fitness-takip/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── types/
│
├── backend/
│   ├── src/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── members/
│   │   ├── trainers/
│   │   ├── measurements/
│   │   ├── workouts/
│   │   ├── exercises/
│   │   ├── nutrition/
│   │   ├── habits/
│   │   ├── social/
│   │   ├── achievements/
│   │   ├── ai/
│   │   └── common/
│   │
│   └── test/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
├── docs/
│
├── docker/
│
├── README.md
├── ROADMAP.md
├── TODO.md
├── PROGRESS.md
├── PROJE_MAKALESI.md
└── TEKNOLOJILER.md
```

*Not: Bu klasör yapısı hedeflenen mimariyi göstermektedir. Geliştirme sırasında gerçek proje yapısına göre güncellenecektir.*

## 9. Kurulum

Projeyi yerel bilgisayarda çalıştırmak için aşağıdaki adımlar izlenecektir.

**1. Projeyi GitHub üzerinden bilgisayara indirin:**

```bash
git clone <repo-adresi>
cd fitness-takip
```

**2. Bağımlılıkları yükleyin:**

Frontend:

```bash
cd frontend
npm install
```

Backend:

```bash
cd backend
npm install
```

**3. Ortam değişkenlerini oluşturun:**

Frontend ve backend için ilgili `.env.example` dosyaları `.env` dosyalarına kopyalanır ve veritabanı, Redis ve gerekli API bilgileri tanımlanır.

**4. Veritabanı ve Redis servislerini başlatın.**

**5. Uygulamayı çalıştırın:**

Frontend:

```bash
npm run dev
```

Backend:

```bash
npm run start:dev
```

*Not: Komutlar, proje yapılandırması tamamlandığında gerçek package.json dosyalarına göre kesinleştirilecektir.*

## 10. Güvenlik

- JWT tabanlı oturum yönetimi.
- Rol tabanlı erişim kontrolü (RBAC).
- Argon2id ile parola güvenliği.
- API isteklerinde doğrulama ve yetkilendirme.
- Rate limiting ile istek sınırlandırması.
- Gizli API anahtarlarının ortam değişkenlerinde saklanması.
- Kullanıcı verilerinin yetkisiz erişime karşı korunması.

## 11. Test ve Kalite Kontrol

Proje geliştirme sürecinde aşağıdaki kontroller gerçekleştirilecektir:

- Kullanıcı kayıt ve giriş testleri.
- Rol ve yetki kontrolleri.
- Üyelik işlemleri testleri.
- Vücut ölçümü kayıt ve görüntüleme testleri.
- Antrenman ve beslenme işlemleri testleri.
- Yapay zekâ API bağlantı testleri.
- API doğrulama ve güvenlik testleri.
- Hata ve performans kontrolleri.

## 12. Sonuç

Spor Salonu ve Kişiselleştirilmiş Fitness Takip Uygulaması, spor salonlarının yönetim süreçlerini kolaylaştırmayı ve üyelerin fiziksel gelişimlerini düzenli olarak takip edebilmelerini amaçlayan bütünleşik bir web uygulamasıdır.

Yapay zekâ entegrasyonu sayesinde kullanıcıların hedeflerine ve geçmiş verilerine göre kişiselleştirilmiş öneriler sunulması hedeflenmektedir.

Projenin temel amacı, geleneksel spor salonu takip işlemlerini dijitalleştirerek daha düzenli, erişilebilir ve akıllı bir fitness deneyimi oluşturmaktır.
