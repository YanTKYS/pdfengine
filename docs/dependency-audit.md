# 依存ライブラリの確認（Issue #126）

確認日：2026-12-27。起点は `main` の `b1f907a`。研究エンジンの開発休止は維持し、外部PDFを扱う依存の保守だけを行った。編集機能・描画方式・安全判定は変えていない。勧告は日々増えるため、この表は確認日時点のものである。

## 確認方法と情報の確度

- 固定版・解決版ごとに、PyPI JSON APIの `vulnerabilities`（OSV由来、GHSA・CVEを含む）を照会した。件数は同じCVE・GHSAをまとめた数である。
- PyMuPDFとuharfbuzzが同梱するMuPDF・HarfBuzz（C言語のライブラリ）の問題は、PyPIの勧告に現れない。別に次を確認した。
  - MuPDF：上流リポジトリのコミット（バグ番号と日付）、PyMuPDFの変更履歴。CVEの影響範囲はWeb検索の要約で、**NVDの原文は未確認**（この環境から接続できない）。
  - HarfBuzz：上流のGitHub Security Advisories。

## 判定と対応

| 依存 | 改定前 → 改定後（lock） | 勧告と、この使い方への影響 | 対応 |
|---|---|---|---|
| pypdf（実行） | 6.10.0 → **7.4.2** | 50件。外部PDFの読込で、無限ループ・過大なメモリや時間。該当する | 更新。最も新しい修正は7.2.0にしかなく、6系では足りない。7.3〜7.4の追加の上限も含めるため最新版にした |
| Pillow（テストと `prototypes/`） | 12.3.0 → **13.0.0** | 43件。`pdfeditor/` は読み込まない。`prototypes/paragraph_frame/` とテストは使うが、開くのは自分で描画したPNG | 更新。13.0.0にも修正版のない1件（GHSA-rr9w-vmjp-9cg9、`ImageMath` の整数除算）が残る。`ImageMath` は使わない |
| fontTools（実行） | 4.64.0のまま、下限 4.59 → **4.60.2** | 4.60.2未満にCVE-2025-66034 | 下限だけ上げた |
| pytest（テスト） | 9.1.1のまま、下限 8 → **9.0.3** | 9.0.3未満にCVE-2025-71176 | 下限だけ上げた |
| setuptools（ビルド） | 下限 77.0.3 → **84.1.0** | 3件。sdist作成時の除外漏れ（CVE-2026-59890）は配布で問題になる | 下限だけ上げた |
| PyMuPDF（実行） | 1.27.2.3のまま、下限 1.26 → **1.27.2.3** | 下記。PyPIの勧告は0件 | 2.xへは上げない（判断事項） |
| uharfbuzz 0.55.0（実行） | 変更なし | PyPIは0件。同梱HarfBuzz 14.2.1は下記 | 変更しない |
| uniseg、reportlab、その他lockの依存 | 変更なし | 確認した版に勧告なし | 変更しない |

### MuPDF（PyMuPDF 1.27.2.3 に同梱の 1.27.2）

| 問題 | 内容 | この使い方への影響 |
|---|---|---|
| CVE-2026-3308、CVE-2026-25556 | 1.27.0以下。下限1.26はこれを許していた | 下限の引き上げで除外 |
| 上流バグ709562（2026-08-07修正） | 字形キャッシュ描画の範囲外書き込みの可能性 | **残る**。外部PDFの描画で通り得る |
| 上流バグ709746（2026-09-23修正） | 描画時のメモリ過読 | **残る** |
| 上流バグ709768／CVE-2026-112036（2026-09-30修正） | 署名ロック処理の二重解放 | 署名の処理は呼ばない |
| CVE-2026-7233 | CFFフォントのsubset処理の範囲外読み取り | MuPDFのfont subsetは呼ばない（fontToolsを使う） |
| CVE-2026-82035（PyMuPDF） | CLI `pymupdf extract` のパストラバーサル | CLIは使わない。`extract_font()` はbytesを返すだけでファイルを書かない |

下流の配布元の報告では、709562・709746の修正はPyMuPDF 2.0（MuPDF 1.28.5）以降に、709768はその後の版（2.3は1.28.7）に含まれる。CVE-2026-82035は2.0で修正された。1.28.2（MuPDF 1.28.2）には709562・709746の修正が入っていないため、1.28系へ上げても解決しない。

**最小対策（2.xへ上げるまで）**

- 出所を確認できるPDFを扱う。出所が分からないPDFは、ネットワークを切った非管理者権限の隔離環境（コンテナ等）で、時間とメモリの上限を付けて処理する。
- 信頼できないPDFに `python -m pymupdf extract` を使わない。
- これらは被害を狭める運用で、脆弱性を直すものではない。

### HarfBuzz 14.2.1

GHSA-r62p-jr5f-3mjm（`libharfbuzz-subset` の範囲外読み取り）は14.6.0以下が対象で、勧告のページに修正版の記載はない。このエンジンはHarfBuzzを字形の配置（`hb.shape`）にだけ使い、subsetと可変フォントのinstancingはfontToolsで行うため、この経路は通らない。14.3以降の変更履歴には番号のない堅牢化もあるが、HarfBuzzに渡すfontは利用者が指定したもの、PDFの埋め込みfontの場合もあり、「影響なし」と証明したわけではない。

## pypdf 7 への更新で直した非互換

版を変えるだけでは壊れた。いずれもpypdfの非公開の仕組みに頼る箇所である。

| 変化（7.4.2） | 直さない場合 | 対応 |
|---|---|---|
| `read_object()` が20バイト未満の数値を直接作り、`NumberObject.read_from_stream` を呼ばない | **黙って**資源の小数が丸められて保存される | `pdf_primitives.py` で `read_object` にも差し込む |
| `read_until_regex` がキーワード引数だけになった | 保存が失敗する | 呼び方を合わせ、pypdfの長さ上限も渡す |
| `PdfWriter._ID` が `_file_identifiers` に改名 | 保存が失敗する | 名前を合わせる |
| `PdfWriter._id_translated` のキーが番号から（番号, 世代）に変更 | tag付きPDF等の編集が `KeyError` で拒否される（Wordの実PDFで再現） | `pdf_save.cloned_object_numbers()` に集約 |

## 結果（Linux x64、Python 3.12.3）

| 範囲 | 改定前 | 改定後 |
|---|---|---|
| full suite | 2,835合格・3不合格・21 skip（909秒） | 2,839合格・3不合格・21 skip（993秒。合格の増分4件は追加したテスト） |
| `tests/test_pdf_save.py`（`cryptography` あり、AES含む） | 29合格 | 33合格 |
| 実PDFスモーク6件（大阪府Word 2件、LibreOffice 4件） | 保存5・拒否1 | 記録の差0件。保存した10 PDFは96dpiの画素・抽出text・小数tokenが一致 |

- 改定前からの不合格3件：`test_known_space_provider_transition_is_not_metric_drift`、`test_ordinary_source_output_owner_guard_stays_closed`、`test_anisotropic_source_noop_keeps_existing_outside_pixel_refusal`。改定前後で同じメッセージで、今回は直していない。
- 未実行：Windows、固定評価（`fidelity` ほか。`osaka_fusei_477` とpdf.jsのPDFがない）、スモークのW3〜W5（大阪府ガイドラインの公開PDFが評価時のハッシュと一致しない）、I1・関連段階のI2〜I5・A1・T1（入力がない）。いずれも合格に数えない。

### PyMuPDF 2.3 の試行（採用していない）

pypdf 7.4.2との組合せで同じfull suiteを流した。1.27.2.3との差は不合格3件で、いずれも上流の挙動の修正がテストの素材・前提に現れたものである。

- 2件（画像がある場所への拒否）：`insert_image` が正方形画像の縦横比を保つようになり、素材の画像が小さく置かれた。`keep_proportion=False` で同じ配置にすると合格した。
- 1件（`test_removed_old_ink_beyond_the_renderer_box_is_inside_the_planned_area`）：`get_texttrace` の字高の修正で、「描画器の枠はインクより低い」という前提が成り立たなくなった。前提の行を外すと残りは合格するが、この回帰試験の狙いは再現しなくなる。

実PDFスモーク6件は一致した。依存はonnxruntime、numpy、networkx、PyYAML、psutil、tabulate、pymupdf4llm、pymupdf-layoutが増え、環境は144MBから338MBになる。ライセンス表示は同じ「AGPL 3.0または商用」で、レイアウト解析のONNXモデルは本体wheelに同梱される。

## 配布・再利用の条件

- 独自コードはAGPL-3.0-only。PyMuPDF/MuPDFはAGPL 3.0またはArtifexの商用ライセンス。配布やネットワーク経由の提供には[ライセンス方針](licensing.md)の確認が必要。
- pypdf 7.4.2はBSD-3-Clause。再配布では著作権表示と許諾文を残す。
- Python 3.12以上。実行は `requirements.lock.txt` の版を使う。
- pypdfは完全固定する。非公開の仕組み（上の表）に頼るため、版を変えるときは `tests/test_pdf_save.py`、full suite、実PDFスモークを通す。
- pypdf 7は壊れた、または極端に大きいPDFへの上限が6.10より厳しい。以前は読めたPDFが拒否される可能性がある（今回の実PDFでは起きていない）。
- 既知の制限（改定前から）：資源辞書の**キー**に非UTF-8の名前があると、保存時に別のbytesになる。6.10.0でも同じで、今回は変えていない。
