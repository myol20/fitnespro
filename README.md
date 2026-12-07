# Cursor Proje Şablonu (Güvenli · Hızlı · İyi UX · Token Dostu)

## Kurulum (2 dk)
1. Zip'i proje klasörüne aç; Cursor ile aç.
2. `PROJECT_BRIEF.md` dosyasını doldur (≤ 40 satır).
3. `.cursor/rules/` otomatik yüklenir (Settings → Rules'ta görünür).
4. Cursor Chat'te: `@ROADMAP.md @PROJECT_BRIEF.md @fazlar/faz-00-proje-kurulumu-ve-planlama.md` ile başla.

## Çalışma döngüsü
Faz başına **yeni sohbet** → faz dosyasındaki "Cursor başlangıç istemi"ni yapıştır → plan → uygula → test → `ROADMAP.md` durumunu güncelle → commit.

## Token tasarrufu
- Bağlam = Brief + tek faz dosyası. Tüm fazları aynı anda verme.
- `alwaysApply` yalnızca 2 kısa rule (core, token); güvenlik/performans/UX dosya türüne göre devreye girer.
- `.cursorignore` lockfile/build çıktısını dışarıda tutar.
- Kararlar `docs/DECISIONS.md`'de; sohbette tekrar açıklatma.

## Yapı
```
.cursor/rules/   00-core · 10-security · 20-performance · 30-ux-ui · 40-token-workflow · 50-testing · 60-git-commit · 70-roadmap-workflow
fazlar/          faz-00 … faz-14 (⚙️ 07-10 opsiyonel)
testler/         TEST_KONTROL_LISTESI.md
docs/            DECISIONS.md · PERF_NOTLARI.md
ROADMAP.md  PROJECT_BRIEF.md  AGENTS.md  CHANGELOG.md
```
Opsiyonel fazı gerekmiyorsa `ROADMAP.md`'de ⏭️ yap, atla.
