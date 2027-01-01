# AutoCAD（DWG）⇔ Jw_cad（JWW）相互変換・品質チェックリスト

> **Service Reference:** [AutoCAD・Jw_cadデータ変換・図面整理の外注](https://nextaegn.com/jp/services/autocad-jww-henkan) · [Chuyển đổi DWG ↔ JWW](https://nextaegn.com/vn/services/chuyen-doi-dwg-jww)

## 1. 文字・特殊記号のチェック
- [ ] 日本語フォントの化け（豆腐文字・疑問符化）が発生していないか
- [ ] 特殊記号（`Φ`, `±`, `㎡`, `㎜`, `℃`, 丸数字等）が正しく表示されているか
- [ ] 文字幅・行間が変わり、図面枠や寸法線・引き出し線と重なっていないか

## 2. 縮尺・実寸・寸法線のチェック
- [ ] 通り芯や主要スパンを計測し、実寸（mm）どおりに一致しているか
- [ ] 寸法線が線分と文字に分解されておらず、編集しやすい状態を保てているか
- [ ] 異なる縮尺が混在するレイヤグループ（Jw_cad）からAutoCADレイアウトへ正しく移行されたか

## 3. レイヤー・線色・印刷確認（PDF重ね合わせ）
- [ ] 支給されたレイヤー表 / レイヤグループ規則およびCTB線幅に準拠しているか
- [ ] ハッチング・点線/一点鎖線のピッチ・ブロック要素が壊れていないか
- [ ] 変換後データから印刷確認用PDFを書き出し、元図PDFと重ね合わせて線抜け・太さ違いを照合したか

---
*Detailed guide: https://nextaegn.com/jp/blog/autocad-to-jwcad-dwg-jww-conversion-pitfalls*
