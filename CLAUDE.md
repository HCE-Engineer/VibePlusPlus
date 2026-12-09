# CLAUDE.md: bu repoda çalışan Claude için rehber

## Proje
Akış deneyi: bir LLM'in rahat ve az token'la yazması için tasarlanan dil (Akış), aynı işi Python'dan daha az token ve
daha az hatayla yazdırabiliyor mu? **Tek doğru kaynak `AKIS_DENEY.md`** (protokol: hipotez, faz sırası, metrikler,
başarı/başarısızlık eşikleri). Önce onu oku.

- Proje sahibi **H (Hüseyin)**. Ona **Türkçe** cevap ver. Kod, şartname, görev metinleri İngilizce; belgeler Türkçe.
- H genelde "sorma, aklındakini yap" der: küçük kararları kendin ver, yön değiştiren kararları sor.
- **DUR noktalarında dur ve H'ye rapor ver** (DUR 1-4, protokolde).
- Bu repo oyun reposundan (`HCE-Engineer/CyberPunkGame`) ayrıldı; oyunla ilgisi yok.

## Durum (2026-12-09)
| Faz | Durum |
|---|---|
| 1. Transpiler | Bitti, DUR 1 onaylandı |
| Şartname v0.1 | H'nin kararı: "dilin amacı senin rahat yazman, eksikleri en rahat yolla doldur". Yapıldı |
| Şartname v0.2 | İngilizce şartname, `use py` izin listesi, erişim aşaması `| .0`. Yapıldı |
| 2. Görev seti | **Sıradaki iş.** 35 görev (5 dev + 30 test), DUR 2'de liste H'ye |
| 3. Harness + pilot | Bekliyor (DUR 3: pilot, maliyet tahmini, şartname dondurma) |
| 4. Ana koşu + rapor | Bekliyor (DUR 4) |

Ayrıntılı geçmiş: `spec/CHANGELOG.md` (her şartname değişikliği ve gerekçesi), `akis/README.md` (hata kodları,
şartnamenin söylemediği yerlerde uygulamanın verdiği kararlar).

## Değişmez kurallar (protokol §4, §5, §7, §9)
- Şartname sadece pilottan önce ve DUR 3'te dev sonuçlarına göre değişir; her değişiklik `spec/CHANGELOG.md`'ye.
  Pilottan sonra dondurulur.
- `spec/AKIS_SPEC.md` ile `AKIS_DENEY.md` bölüm 2 aynı kalmalı (`akis/tests/test_examples.py` denetler).
- Test görevleri için Akış çözümü yazma, görmeye çalışma; şartnameyi test görevlerine göre ayarlama.
- Görevler ve testler `tasks/LOCK.sha256` kilidinden sonra değişmez. Hata bulursan düzeltme, H'ye bildir.
- Başarı eşikleri sabit. Olumsuz sonuç da sonuçtur; hiçbir şeyi sonucu güzel göstermek için ayarlama.
- Denek bu oturum değil, API üzerinden temiz bağlamla çağrılan modeldir. Model adlarını ve token sayma
  endpoint'ini kullanmadan önce güncel API belgesinden doğrula.
- API maliyeti DUR 3'te onaylanan bütçeyi aşacaksa dur ve sor.
- Her fazın sonunda commit.

## Faz 2 için notlar
- Her görev `tasks/<id>/`: `task.md` (İngilizce, iki kolda aynı), `signature.py`, `signature.aks`,
  `test_hidden.py` (en az 6 test, en az 1 kenar durum), `reference.py`. Çözüm 5-40 satır.
- Katmanlar: K1 veri dönüşümü, K2 algoritma/durum, K3 mühendislik/efektli iş; her katmanda 10 test görevi.
- Kayıt tipleri çalışma zamanında `dict` (`Part(name: ..)` → `{"name": ..}`): Python imzasında `TypedDict` kullan ki
  aynı `test_hidden.py` iki kolu da test etsin. Fonksiyon isimleri iki kolda aynı.
- Hata durumları `pytest.raises(ValueError)` ile test edilir (`fail()` → `AksError(ValueError)`); Python kolu da
  `ValueError` fırlatmalı. Görev metni hatanın ne zaman fırlatılacağını açıkça söylemeli.
- Efektli görevlerde (K3) dosya yolları testte `tmp_path` ile verilir.

## Komutlar
```bash
python3.11 -m venv .venv-akis && .venv-akis/bin/pip install -r requirements-akis.txt
.venv-akis/bin/python -m pytest -q akis/tests         # transpiler testleri
bin/akis check sol.aks                                 # her hata tek satır JSON, çıkış kodu 1
bin/akis build sol.aks -o sol.py                       # üretilen kod `import akis_rt` yapar: PYTHONPATH'e runtime/ ekle
```

## Kod haritası
```
AKIS_DENEY.md        protokol (bölüm 2 = şartname)
spec/                AKIS_SPEC.md (modele verilen metin), CHANGELOG.md
akis/                grammar.lark, parser.py (AST, sözdizimi hataları ve ipuçları), types.py, checker.py (tip/efekt,
                     E1/E2/N1/N2), codegen.py (Python 3.11), cli.py, tests/
runtime/akis_rt.py   yerleşikler, akış aşamaları, AksError
bin/akis             CLI sarmalayıcı
tasks/ harness/ results/   sonraki fazlar
```
