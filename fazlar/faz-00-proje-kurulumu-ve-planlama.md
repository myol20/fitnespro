# Faz 00 — Proje Kurulumu ve Planlama

**Bağlam:** `PROJECT_BRIEF.md` + bu dosya. Rule'lar: security · performance · ux-ui otomatik uygulanır.

## Amaç
Depo, ortam, CI ve çalışma düzenini hazırlamak.

## Görevler
- [ ] Git deposu; `main` + `faz-XX/ad` branch akışı.
- [ ] Monorepo (öneri) klasör yapısı; `PROJECT_BRIEF.md` doldur.
- [ ] Node LTS, paket yöneticisi, Docker doğrula.
- [ ] `.gitignore`, `.editorconfig`, ESLint, Prettier, `tsconfig` strict.
- [ ] `.env.example` hazır; gerçek `.env` Git dışı.
- [ ] CI: lint + typecheck + test + bağımlılık taraması.
- [ ] Pre-commit (lint-staged/husky) ve secret taraması (gitleaks).

## Kriter kontrolü
- 🔒 Güvenlik: Gizli veri sızıntısı önleme, bağımlılık taraması.
- ⚡ Performans: Hızlı kurulum (≤ 5 dk), hızlı CI (önbellek).
- 🎨 UX: README'de tek komutla çalıştırma.

## Kabul kriterleri
- [ ] Temiz klonda kurulum yönergesi çalışıyor.
- [ ] Gizli dosya Git'e girmiyor.
- [ ] CI yeşil.

## Cursor başlangıç istemi
> `@ROADMAP.md @PROJECT_BRIEF.md @fazlar/faz-00-proje-kurulumu-ve-planlama.md` Faz 00'i uygula. Önce ≤5 maddelik plan çıkar, sonra görevleri sırayla yap, her görevden sonra test et. Bitince ROADMAP durumunu güncelle.
