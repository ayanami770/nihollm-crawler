# nihollm-corpus クローラについて

このページは、User-Agent に `nihollm-corpus/*` を名乗るプログラムの説明です。
アクセスログでこの名前を見つけてこちらに来られた方へ向けて書いています。

**このクローラの動作について懸念や停止のご要望がありましたら、
[Issues](../../issues) に投稿してください。速やかに対応します。**

---

## 何をしているか

日本語の大規模言語モデル **nihollm** を一から作るための、
**学習用コーパスの収集**です。個人による非営利の研究で、商用利用はしません。

収集の対象は、日本の官公庁が公開している**書き言葉の公文書**に限っています。

- 法令（e-Gov 法令 API）
- 告示・通達・通知（各府省）
- 白書・年次報告書

いずれも公開情報であり、**政府標準利用規約（第2.0版）**
（CC BY 4.0 互換）等に従って利用します。出典は記録し、表示します。

## 取得の方針

| 項目 | 方針 |
|---|---|
| **robots.txt** | 取得前に必ず確認し、`Disallow` に当たるパスへは要求しません |
| **User-Agent** | 偽装しません。ブラウザを騙る文字列は使いません |
| **要求レート** | 全体で上限を掛けます（サイトごとに調整。既定は控えめ） |
| **同一 URL** | **1 回だけ**取得します。再取得は差分更新のときだけです |
| **429 / 503** | 受け取った時点で**全ての取得を停止**し、`Retry-After` に従って待ちます |
| **時間帯** | 特に集中する時間帯は設けていません |
| **取得対象** | 本文 HTML と、本文を含む PDF のみ。画像・動画・スクリプトは取得しません |
| **403** | 返された場合はそこで**停止します**。回避や偽装は行いません |

## 停止・除外のご依頼

以下のいずれの方法でも対応します。

1. **[Issues](../../issues) に投稿する** — 最も確実です。ホスト名かパスをお知らせください
2. **robots.txt に記載する** — `User-agent: nihollm-corpus` に対する `Disallow` を尊重します
3. **403 を返す** — 検知した時点で当該サイトへの取得を停止します

停止のご依頼に理由の説明は不要です。お申し出があれば止めます。

## 名乗っている User-Agent

```
nihollm-corpus/1.0 (+https://github.com/ayanami770/nihollm-crawler)
```

過去には以下の表記も使用していました（2026-09-09 に統一）。

```
nihollm-corpus/1.0 (research; https://github.com/ayanami770)
nihollm-corpus/1.0 (research use)
nihollm-research/1.0 (corpus survey; +https://github.com/ayanami770)
nihollm-aozora-fetch/1.0 (+github.com/ayanami770/nihollm)
```

## nihollm 本体について

nihollm は純 C99 + CUDA で書かれた日本語特化の言語モデルです。
本体のリポジトリは非公開のため、このページを説明の窓口としています。

---

# About the nihollm-corpus crawler

This page describes the program identifying itself as `nihollm-corpus/*`.

**If you have any concerns, or would like this crawler to stop accessing your
site, please open an [issue](../../issues). We will comply promptly and without
requiring an explanation.**

## Purpose

Collecting a training corpus for **nihollm**, a Japanese language model built
from scratch. This is non-commercial personal research.

We fetch only **publicly published written documents of Japanese government
bodies** — statutes, official notices, and white papers — under the Japanese
Government Standard Terms of Use (v2.0), which is compatible with CC BY 4.0.

## Crawling policy

- We check and honour `robots.txt` before fetching.
- We do **not** spoof the User-Agent or impersonate a browser.
- We rate-limit globally, fetch each URL **once**, and request only HTML and
  text-bearing PDFs.
- On `429` / `503` we **halt all fetching** and honour `Retry-After`.
- On `403` we **stop** and do not attempt to work around it.

## How to stop us

1. Open an [issue](../../issues) naming the host or path — most reliable.
2. Add a `Disallow` for `User-agent: nihollm-corpus` in your `robots.txt`.
3. Return `403`; we halt for that site on detection.
