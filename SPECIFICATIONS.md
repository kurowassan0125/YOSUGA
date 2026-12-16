# Sēsh Weave / Product Specifications

YOSUGA — Public development overview / 公開開発仕様

**Status: Preliminary development targets / 暫定開発目標**

## 1. Product architecture / 製品構成

| Item / 項目 | Development target / 開発目標 |
|---|---|
| Brand / ブランド | Sēsh（セーシュ） |
| Model / 製品名 | Weave |
| Layout / 配列 | Fixed, one-piece Alice 65%; ANSI/JIS choice under evaluation / 固定式・非分離一体型Alice 65%、ANSI/JISは検討中 |
| Switches / スイッチ | Gateron low-profile mechanical; exact generation under evaluation / ロープロファイルメカニカル、世代は検討中 |
| Switch replacement / 交換 | Hot-swap target / ホットスワップ |
| Mount / マウント | Gasket mount |
| Enclosure / 筐体 | Full CNC-machined aluminum housing in standard finishes / 通常仕様はフルCNC加工アルミ筐体 |
| Host connectivity / ホスト接続 | USB Type-C; wireless under evaluation / USB Type-C、無線対応は検討中 |
| Expansion / 拡張 | Left, right, top and center / 左右・上部・中央 |
| Firmware / ファームウェア | Open-source target; ZMK / Zephyr candidates / OSS化を目標、ZMK・Zephyrを検討 |

## 2. Modular architecture / 拡張機構

The same detachable magnetic connector geometry is intended across module locations where practical. The interface is intended to be publicly documented after engineering validation.

同一形状の端子同士を接続できるジェンダーレス磁気端子を構想し、実現可能な範囲で各拡張位置に共通化します。技術検証後に接続規格を公開する方針です。

| Item / 項目 | Target / 目標 |
|---|---|
| Attachment / 着脱 | Magnetic, keyed alignment / 磁気着脱・位置決め構造 |
| Data / 通信 | USB 2.0 High-Speed target |
| Power / 給電 | 5 V target |
| Connection / 接続 | Hot-plug target / ホットプラグ |
| USB topology / USB構成 | Integrated hub with independent USB devices under evaluation / 内蔵ハブ・独立USBデバイス方式を検討 |

Signal integrity, power budgeting, insertion reliability, connector durability and USB interoperability require validation. Wireless module integration is not finalized.

信号品質、給電容量、着脱時の動作、端子耐久性、USB互換性は要検証です。無線接続時の拡張モジュール連携は未確定です。

## 3. Expansion modules / 拡張モジュール

| Product | Function / 機能 | Intended location / 想定位置 |
|---|---|---|
| Count | Numeric keypad / テンキー | Side / 側面 |
| Turn | Rotary dial / ダイヤル | Side / 側面 |
| Cue | Macro pad / マクロパッド | Side / 側面 |
| Glide | Trackpad / トラックパッド | Side / 側面 |
| Reach | Physical function-key row / 物理Fn列 | Top / 上部 |
| Canvas | Touch display / 横長タッチディスプレイ | Top / 上部 |
| Point | Pointing stick / ポインティングスティック | Center / 中央 |
| Shift | Joystick / ジョイスティック | Center / 中央 |
| Roll | Compact trackball / 小型トラックボール | Center / 中央 |

Module dimensions, simultaneous combinations, compatibility and availability are subject to engineering validation. Modules may be introduced in phases.

モジュールの寸法、同時装着構成、互換性、提供時期は要検証です。段階的な発売も検討します。

## 4. Sēsh Compose / 設定ソフトウェア

Development concept / 開発構想:

- Keymap and layer editing / キーマップ・レイヤー編集
- Macro configuration / マクロ設定
- Module discovery and configuration / モジュール認識・設定
- Pointing device settings / ポインティングデバイス設定
- Canvas display customization / Canvas表示設定
- Profile management and firmware updates / プロファイル管理・ファームウェア更新

Implementation and platform support are under evaluation. / 実装方式と対応OSは検討中です。

## 5. CHROMA 30 / カラー・素材・表面仕上げ

CHROMA 30 includes 18 ordinary solid colors, two special optical finishes, two natural wood finishes, one transparent exterior and seven DUET combinations.

通常単色18種、特殊加工2種、天然木2種、透明外装1種、DUET 7種で構成します。本体と拡張モジュールへの適用を目標とします。

### Pantone Reference Rev.0.2 / 近似参照色

| No. | Finish | sRGB HEX reference | Approximate Pantone Solid Coated reference |
|---:|---|---|---|
| 01 | NOCT | #1B1E27 | 532 C |
| 02 | PORCELAIN | #F2EEE6 | Warm Gray 1 C |
| 03 | GARNET | #842D42 | 7638 C |
| 04 | COBALT | #305AD5 | 2725 C |
| 05 | VERDANT | #376B49 | 4208 C |
| 06 | IRIS | #74518B | 2082 C |
| 07 | EMBER | #C65C38 | 7580 C |
| 08 | GLACIER | #B7DCE7 | 7457 C |
| 09 | SOLSTICE | #DCC188 | 3599 C |
| 10 | PETAL | #E5B3C6 | 509 C |
| 11 | SLATE | #596674 | 431 C |
| 12 | ZIRICOTE | Natural wood | Physical sample |
| 13 | DUSK | #5C6FA5 | 7668 C |
| 14 | TERRA | #AE745C | 4264 C |
| 15 | SAGE | #98AA91 | 7494 C |
| 16 | FJORD | #355B6D | 7545 C |
| 17 | DUNE | #C8B28E | 4249 C |
| 18 | HUSH | #B7AEC6 | 523 C |
| 19 | SHELL | #DED4C6 | Warm Gray 1 C |
| 20 | GRAPHITE | #45484F | 7540 C |
| 21 | MOSS | #65734B | 4215 C |
| 22 | REVEAL | Transparent | Physical sample |
| 23 | BLACK LIMBA | Natural wood | Physical sample |
| 24 | ECLIPSE DUET | #191B20 × #B9BEC5 | 532 C × 4274 C |
| 25 | GLACIER DUET | #F2F3EF × #9DBFD3 | Cool Gray 1 C × 2155 C |
| 26 | EQUINOX DUET | #DBD4C5 × #343B46 | 7527 C × 4140 C |
| 27 | EMBER DUET | #29272B × #B65B38 | 426 C × 7592 C |
| 28 | TIDAL DUET | #193D58 × #448D87 | 302 C × 2462 C |
| 29 | VESPER DUET | #65516E × #C4BCC9 | 7666 C × 665 C |
| 30 | STRATA DUET | #62432D × #8C9299 | 2472 C (wood reference only) × Cool Gray 8 C |

HEX values are digital design references; Pantone codes are approximate, preliminary references, not measured production standards. Physical approved samples will govern final production colors. Material-specific color matching is required, especially for light whites and high color-difference candidates.

HEX値はデザイン原色、Pantone番号は暫定の近似参照色です。量産色は承認済みの実物見本で管理し、素材ごとの調色を行う方針です。

- IRIS: Shift Mica angle-dependent finish / 角度依存の特殊顔料
- SOLSTICE: Diffraction finish / 回折加工
- ZIRICOTE and BLACK LIMBA: Natural wood physical references / 天然木現物見本
- REVEAL: Transparent exterior; transmittance, haze and finish to be defined / 透明度・ヘイズ・表面仕上げを指定予定
- STRATA DUET: Natural wood and gray finish concept / 天然木とグレー仕上げ

Specific processes, material compatibility, gloss, tolerances, minimum order quantities and costs require supplier evaluation. The transparent and natural wood finishes may require enclosure changes.

具体的な加工法、素材適合性、光沢、許容差、最低発注数量、費用は製造協力先と検証します。透明・天然木仕様は筐体構成が異なる場合があります。

## 6. Commercial direction / 販売構想

Initial crowdfunding, followed by build-to-order (BTO) sales with independently selectable body and module finishes and module configurations, is planned. The first-release selection, retail prices and production schedule are not finalized.

初回はクラウドファンディング、その後は本体・モジュールのカラーや構成を個別選択できる受注組立方式（BTO）を構想しています。初回提供範囲、価格、量産日程は未確定です。

## 7. Validation and status / 検証・開発状況

Concept and specifications are under development. Engineering partner selection, detailed design, prototype testing, manufacturing quotations, production validation and applicable compliance assessments remain to be completed.

現在は構想・仕様策定段階です。製造協力先の選定、詳細設計、試作検証、量産見積もり、量産検証、必要な適合性評価は未完了です。

All specifications are development targets rather than confirmed capabilities. References to third-party standards, components and software do not imply partnerships, endorsements or certification. Detailed engineering documentation and internal cost estimates are not included.

掲載内容は開発目標であり、完成済みの機能ではありません。第三者の規格・部品・ソフトウェアへの言及は提携、公認、認証を意味しません。詳細設計資料、内部原価試算は公開対象外です。

© 2026 YOSUGA Project. All rights reserved.
