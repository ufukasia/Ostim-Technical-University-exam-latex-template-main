# OSTİM Teknik Üniversitesi Sınav Şablonu (LaTeX)

> **English summary:** A LaTeX exam template (based on the `exam` document class) for OSTİM Technical University, available in Turkish and English. It includes a page header with the university logo, a student information table, a score table, an exam-rules page, and one question per page with optional solutions.

OSTİM Teknik Üniversitesi ara sınav / sınav evrakı hazırlamak için `exam` belge sınıfına dayalı LaTeX şablonu. Türkçe (`vizetaslak.tex`) ve İngilizce (`vizetaslak eng.tex`) sürümleri ve bunların derlenmiş PDF örnekleri depoda bulunur.

## Özellikler

- Her sayfada ortak üst bilgi: logo, fakülte / bölüm / ders / öğretim elemanı alanları, sınav türü, tarih ve süre.
- Her sayfada öğrenci bilgi tablosu (öğrenci no, ad-soyad, imza).
- İlk sayfada soru puan tablosu (S1–S5, her biri 20 puan, toplam 100), sınav kuralları ve öğrenci beyanı.
- Her soru ayrı bir sayfada; çoktan seçmeli (`choices`) ve açık uçlu soru örnekleri.
- `\printanswers` ile cevapların (`solution` ortamı) basılması; öğrenci kopyası için bu satır kapatılabilir.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `vizetaslak.tex` / `vizetaslak.pdf` | Türkçe şablon ve örnek çıktı |
| `vizetaslak eng.tex` / `vizetaslak eng.pdf` | İngilizce şablon ve örnek çıktı |
| `logos/` | Logo ve görseller (şablonda `logos/logoan.png` kullanılır) |
| `.vscode/settings.json` | VS Code LaTeX Workshop için latexmk (pdfLaTeX / XeLaTeX) tarifleri |

## Derleme

Örnek PDF'ler pdfLaTeX ile üretilmiştir:

```bash
latexmk -pdf vizetaslak.tex
latexmk -pdf "vizetaslak eng.tex"
```

Şablon XeLaTeX/LuaLaTeX ile derlendiğinde `fontspec` ile **Latin Modern Roman** yazı tipini kullanır; bu yazı tipinin sistemde kurulu olması gerekir. VS Code'da LaTeX Workshop eklentisi kullanılıyorsa `.vscode/settings.json` içindeki tarifler hazırdır (kaydedince otomatik derleme açıktır).

## Özelleştirme

Başlık bilgileri `.tex` dosyasının başındaki komutlardan değiştirilir:

| Komut | İçerik |
|---|---|
| `\HeaderLogoPath` | Üst bilgideki logo dosyası |
| `\ExamHeaderCenterText` | Fakülte, bölüm, ders kodu/adı, öğretim elemanı |
| `\ExamHeaderRightText` | Sınav türü, tarih, süre |
| `\ExamStudentNoLabel` (İngilizce sürümde `\ExamStudentIdLabel`), `\ExamStudentNameLabel`, `\ExamStudentSignatureLabel` | Öğrenci tablosu başlıkları |

Yeni soru eklemek için her soruyu mevcut örneklerdeki gibi `\newpage`, `\AddToShipoutPictureFG*{\DrawQuestionPageTemplate}` ve `\vspace*{\QuestionTopOffset}` satırlarından sonra `\question` ile başlatın. İlk sayfadaki puan tablosu 5 soru için çizilmiştir; soru sayısı veya puanlar değişirse `\DrawPageTemplate` içindeki tablo da güncellenmelidir.

## Lisans

GNU General Public License v3.0. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

## İletişim

Dr. Öğr. Üyesi Ufuk Asil, OSTİM Teknik Üniversitesi. Sorular ve öneriler için GitHub üzerinden issue açabilirsiniz.
