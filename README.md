# EGA, FGA và SGA bằng tiếng Việt: bản dịch các tác phẩm của Grothendieck

Bản dịch tiếng Việt các tác phẩm của Alexander Grothendieck: toàn bộ *Fondements de la géométrie algébrique* (FGA,
*Nền tảng hình học đại số*), gồm tám bài trình bày tại Séminaire Bourbaki giai đoạn 1957–1962 (số 149, 182, 190,
195, 212, 221, 232 và 236), các đính chính, bổ sung và bình luận năm 1962; và một phần *Éléments de géométrie
algébrique* (EGA, *Cơ sở hình học đại số*), viết với sự cộng tác của Jean Dieudonné: trọn EGA III
(phần thứ nhất và phần thứ hai), EGA II và Chương I của EGA I (dạng nguồn LaTeX), cùng một số mục riêng lẻ của các phần khác. Kho này chưa có tập SGA
nào.

## Cách thực hiện

Bản dịch, các hiệu chỉnh, biên tập và dàn trang do AI thực hiện. Bản dịch do các mô hình OpenAI Codex thực hiện
(GPT-5.6 Sol và GPT-6.1 Sol, mức nỗ lực Ultra); GPT-6 Astra (mức nỗ lực Ultra) kiểm tra, hiệu chỉnh và lắp ráp. Với
EGA III phần thứ nhất, việc tiếp nhận, dựng lại bản theo bản in, lắp ráp, sửa chữa và kiểm tra do GPT-5.6 Sol thực
hiện. EGA III phần thứ hai do OpenAI Codex dịch vào tháng 9 năm 2026 (mức nỗ lực Ultra; hồ sơ còn lưu không ghi tên mô
hình); Claude Opus 5.6 của Anthropic (mức nỗ lực high) hiệu đính vào tháng 12 năm 2026: so từng công thức với bản tiếng
Pháp hiện hành bằng chương trình, đọc toàn văn một lần bên cạnh bản tiếng Pháp và dàn trang.

Bản tiếng Pháp là nguồn chính. Bản tham khảo tiếng Anh: với FGA là bản dịch của Tim Hosgood, với EGA II là bản dịch
của dự án ryankeleti/ega (xem «Nguồn và ghi công»). Nhiều phần có hai ấn bản riêng: bản hiệu đính, có các sửa chữa
đã ghi nhận, và bản theo bản in (bản ngoại giao), giữ cách đọc của bản in gốc. Các bản đọc EGA III phần thứ nhất đã
được biên dịch tất định và kiểm tra trực quan từng trang.

## Tình trạng

FGA đã dịch trọn. EGA mới dịch một phần (xem «Nội dung»). Văn bản có thể còn lỗi.

## Các ấn bản khác

EGA:

- Tiếng Pháp: [ega-fr](https://github.com/KokunoYumeto/ega-fr): bản chép lại đầy đủ văn bản in, gồm bản ngoại giao và
  bản hiệu đính.
- Tiếng Anh: [ega-en](https://github.com/KokunoYumeto/ega-en): bản dịch đầy đủ (lời giới thiệu, Chương 0–IV).
- Tiếng Tây Ban Nha: [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es): EGA II, EGA III và EGA IV phần 3, 4;
  của EGA IV phần 1, chỉ Chương 0.
- Tiếng Bồ Đào Nha (Brasil): [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br): EGA II, EGA III
  phần thứ nhất, EGA IV phần thứ ba và Chương I của EGA I; các phần khác chỉ có mục riêng lẻ.
- Tiếng Hàn: [ega-ko](https://github.com/KokunoYumeto/ega-ko): EGA I–III; của EGA IV phần 1, Chương 0 §§14–23 và
  Chương IV §1.
- Tiếng Trung giản thể: [ega-zh-hans-cn](https://github.com/KokunoYumeto/ega-zh-hans-cn): EGA I–III; của EGA IV phần
  1, Chương 0 §§14–23 và Chương IV §1.

FGA: [fga-fr](https://github.com/KokunoYumeto/fga-fr) (tiếng Pháp, bản chép lại đầy đủ),
[fga-en](https://github.com/KokunoYumeto/fga-en) (tiếng Anh), [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es)
(tiếng Tây Ban Nha), [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) (tiếng Bồ Đào Nha),
[fga-ko](https://github.com/KokunoYumeto/fga-ko) (tiếng Hàn), [fga-zh-hans-cn](https://github.com/KokunoYumeto/fga-zh-hans-cn)
(tiếng Trung giản thể): tất cả đều đầy đủ.

SGA: [sga-en](https://github.com/KokunoYumeto/sga-en) (tiếng Anh, SGA 1–7 và SGA 4½ đầy đủ),
[sga-es](https://github.com/KokunoYumeto/sga-es) (tiếng Tây Ban Nha, đầy đủ),
[ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br) (tiếng Bồ Đào Nha: SGA 4½ đầy đủ, một phần
SGA 3 và SGA 5).

Mọi ấn bản EGA, FGA và SGA của dự án được liệt kê tại [ega-fga-sga](https://github.com/KokunoYumeto/ega-fga-sga).

## Nội dung

### FGA

Đợt hiệu đính ngày 2 tháng 12 năm 2026, đối chiếu từng trang với bản tiếng Pháp đã hiệu đính và với bản quét, kèm phụ lục 348 chỗ sửa lỗi của bản in: [bản hiệu đính, PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-02-fga/FGA_vi_CURRENT_2026-12-02.pdf) (163 trang) · [bản theo bản in, PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-02-fga/FGA_vi_DIPLOMATIC_2026-12-02.pdf) (141 trang) · [nguồn LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-02-fga/FGA_vi_sources_2026-12-02.zip) · [hồ sơ](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-02-fga/FGA_PTBR_VI_records_2026-12-02.zip) ([ghi chú phát hành](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/tag/v2026-12-02-fga)).

Ấn bản trước, ngày 24 tháng 10 năm 2026; mỗi bản đọc có một tệp LaTeX trực tiếp và một gói đầy đủ các tệp nguồn.

- [Bản hiệu đính, PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-10-24-fga.1/00_FGA_vi_CURRENT_READER.pdf) ·
  [nguồn LaTeX](editions/FGA_CUMULATIVE_CURRENT/README.md)
- [Bản theo bản in, PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-10-24-fga.1/03_FGA_vi_DIPLOMATIC_READER.pdf) ·
  [nguồn LaTeX](editions/FGA_CUMULATIVE_DIPLOMATIC/README.md)

### EGA

- EGA III, phần thứ nhất (Chương 0, §§8–13; Chương III, §§1–5; thư mục, chỉ mục và mục lục): bản hiện hành
  ([PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/025_EGA_III1_VI_CURRENT_READER.pdf) ·
  [LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/026_EGA_III1_VI_CURRENT_READER.tex) ·
  [nguồn](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/027_EGA_III1_VI_CURRENT_READER_SOURCE.zip))
  và bản ngoại giao
  ([PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/028_EGA_III1_VI_DIPLOMATIC_READER.pdf) ·
  [LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/029_EGA_III1_VI_DIPLOMATIC_READER.tex) ·
  [nguồn](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-09-23-preview.2/030_EGA_III1_VI_DIPLOMATIC_READER_SOURCE.zip)).
- EGA III, phần thứ hai (Chương III, §§6–7; chỉ mục, mục lục, đính chính và bổ sung), 23 tháng 12 năm 2026: bản hiện
  hành, 76 trang
  ([PDF](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-23-ega-iii2/EGA_III2_VI_CURRENT_READER.pdf) ·
  [LaTeX](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-23-ega-iii2/EGA_III2_VI_CURRENT_READER.tex) ·
  [nguồn](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/download/v2026-12-23-ega-iii2/EGA_III2_VI_CURRENT_READER_SOURCE.zip)).
- EGA II (§§1–8, thư mục, bảng tra, mục lục và đính chính), nguồn LaTeX:
  [bản hiệu đính](editions/EGA_II_current/README.md) · [bản ngoại giao](editions/EGA_II_diplomatic/README.md).
- EGA I, Chương I (§§1–10 và bảng tra), nguồn LaTeX: [bản hiệu đính](editions/EGA_I_chapter_I_current/README.md).
- Các mục riêng lẻ: EGA I, §§7.3.1–7.3.7; EGA II, Hệ quả II.7.3.10 và chứng minh
  ([ega2_II_7_3_10_vi.tex](ega2_II_7_3_10_vi.tex), [PROVENANCE.md](PROVENANCE.md)); EGA IV, các mục 2.1 và 2.8, và
  Chương 0, mục 14 và mục 15 đến 15.1.16; trong
  [bản phát hành ngày 7 tháng 9 năm 2026](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases/tag/v2026-09-07-preview.1).

Các phiên bản trước nằm trong [các bản phát hành trên GitHub](https://github.com/KokunoYumeto/ega-fga-sga-vi/releases).

## Nguồn và ghi công

- EGA: Alexander Grothendieck, với sự cộng tác của Jean Dieudonné, *Éléments de géométrie algébrique*, *Publications
  mathématiques de l'IHÉS* (1960–1967), trên [NUMDAM](https://www.numdam.org/journals/PMIHES/).
- FGA: Alexander Grothendieck, *Fondements de la géométrie algébrique*, trên [NUMDAM](https://www.numdam.org/). Bản
  tham khảo tiếng Anh có lời văn kế thừa từ bản dịch của
  [Tim Hosgood](https://github.com/thosgood/fga/tree/9976dd5f8e2ddcb388f0a07f3aa334f120d1019f) (phiên bản 9976dd5);
  ông ghi nhận Steve Hnizdur về sửa chữa và Jon Sterling về hỗ trợ kỹ thuật.
- EGA II: bản tham khảo tiếng Anh và cấu trúc TeX có nguồn gốc từ bản dịch do con người thực hiện
  [ryankeleti/ega](https://github.com/ryankeleti/ega/tree/3d7afe28c99d1887ccdb85acf2ca1afd93fb1971) (phiên bản
  3d7afe2), với các cộng tác viên Mateo Carmona, Tim Holzschuh, Tim Hosgood, Ryan Keleti, Thiago Solovera & Nery và
  Wayne Yang ([ATTRIBUTION_EGA_II.md](ATTRIBUTION_EGA_II.md)).
- Bản dịch tiếng Việt không được gán cho các dịch giả nêu trên.

## Quyền

Trong phạm vi người xuất bản có quyền đối với bản dịch, các hiệu chỉnh và phần dàn trang do AI thực hiện, các quyền
đó được hiến tặng vào phạm vi công cộng theo [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
Điều này không ảnh hưởng đến quyền đối với các tác phẩm gốc và các bản dịch do con người thực hiện nêu trên, và không
cho phép sử dụng chúng. Thông báo đầy đủ: [RIGHTS_NOTICE.md](RIGHTS_NOTICE.md).
