# Spor Salonu Platformu — Cursor Başlangıç Paketi

Bu paket, yol haritanızın Cursor ile **token-dostu**, **güvenli** ve **performans odaklı** geliştirilmesi için düzenlenmiş halidir.

## Kurulum
1. Paket içeriğini proje deposunun köküne kopyalayın (`.cursor/`, `docs/`, `TODO.md` vb.).
2. Cursor'da projeyi açın; **Settings > Rules** altında `.cursor/rules` kurallarının göründüğünü doğrulayın. Bir kural otomatik eklenmiyorsa buradan türünü (Always / Auto Attached / Agent Requested / Manual) ve glob'unu kontrol edin.
3. `docs/cursor/user-rules.md` içindeki metni **User Rules** alanına yapıştırın.
4. `.env.example` dosyasını `.env` olarak kopyalayıp yerelde doldurun (Git'e eklemeyin).
5. İlk sohbette `/phase-start` komutunu çalıştırın (aktif faz: **0 — Açık kararlar**).

## Yapı
- `TODO.md` — kısa faz indeksi ve durum tablosu
- `docs/roadmap/` — orijinal yol haritası, bölümlere ayrılmış + eklemeler (S00-S29)
- `.cursor/rules/` — kısa, konu bazlı `.mdc` kurallar; `.cursor/commands/` — faz komutları
- `docs/PROGRESS.md`, `docs/INDEX.md`, `docs/security/`, `docs/cursor/`, `docs/templates/`, `docs/architecture/decisions/`

Not: Paket yalnızca planlama/yapılandırma dosyaları içerir; uygulama kodu yoktur.
