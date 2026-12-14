---
name: kaigai-hanno-video
description: 海外の反応（アニメ・ゲーム系）のショート動画を作るときの手順とルール。台本作り、ナレーション、タイトル決めに使う。ナレーションは必ず VOICEVOX。
---

# 海外の反応動画の作り方

## 絶対ルール：ナレーションは VOICEVOX

- ナレーション音声は **必ず VOICEVOX（ボイスボックス）** で作る。
- vidIQ の voiceover / narration、その他のAI音声（ElevenLabs など）は **使わない**。
  動画生成ツールを呼ぶときも `voiceover: "off_user_declined"` にし、`narration` は渡さない。
- 台本は「VOICEVOX にそのまま貼れる形」で出す：1行＝1ブロック、読み間違えやすい語はひらがな／カタカナに直す。
- 動画の概要欄に必ずクレジットを入れる：`VOICEVOX:<キャラ名>`（例：`VOICEVOX:ずんだもん`）。
- 標準の配役：ナレーション＝ずんだもん ノーマル（speaker 3）、海外コメント＝四国めたん ノーマル（speaker 2）、話す速さ 1.15。

### この作業環境で VOICEVOX を動かす手順
```bash
sudo dockerd > /tmp/dockerd.log 2>&1 &          # docker が止まっているとき
docker pull voicevox/voicevox_engine:cpu-latest
docker run -d --rm --name vv -p 50021:50021 voicevox/voicevox_engine:cpu-latest
# POST /audio_query?speaker=ID&text=... → POST /synthesis?speaker=ID で wav を作る
```
書き出す前に `audio_query` の `kana` を見て、読み間違いがないか確かめる。

## 素材のルール

- 元ネタにした他チャンネルの動画を、映像ごと使わない（著作権の申し立てや、「再利用されたコンテンツ」扱いで収益化停止の原因になる）。元の海外投稿を探し、出典を明記して使う。
- 「海外」コメントは、実際の投稿（X / Reddit / TikTok / YouTube）から訳したものだけを使う。作ったコメントを海外の反応として出さない。
- タイトルの「海外「〜」」の部分も、実在するコメントの訳にする。

## 構成（Shorts 45〜55秒）

1. 0–3秒：一番強い画＋強い一言（フック）
2. 状況説明（1〜2行）
3. 海外コメント 4〜6個をテンポよく
4. ひねり／オチ（日本人視聴者が一番反応した切り口）
5. 「みんなはどう思う？」で締めて、コメントを誘う
