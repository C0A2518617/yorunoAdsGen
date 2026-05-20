# Yoruno Ads Generator
yamlを読み込んで、フォルダから指定の素材でshort動画を作る
moviepy1 & voicevoxApi
## folder
- src_content
- src_bgm
- src_se
- exp_video # 出力先
- main.py # 動画生成のコード
- script.yaml
- README.md

## howToUse
1. script.yamlをLLMに書いてもらう
2. main.pyを実行する
3. exp_videoに動画が出力される

## prompt
```
動画用台本を書いて
## content素材
- thisvideohasbeendeleted.png
- DLbtnPush.mp4
## overlay素材
- concentrationLine.mp4
## se素材
- fanfare.mp3
- tada.mp3
## 台本のフォーマット
title: "xvideoの動画をiPhoneに保存する方法[Yoruno Browser]"

default_speaker: { id: 3, speed: 1.1 }
scenes:
  - content: "thisvideohasbeendeleted.png"
    overlay: "concentrationLine.mp4"
    voice:
      text: "削除からおかずを守りましょう"
    se: "fanfare.mp3"

  - content: "DLbtnPush.mp4"
    voice:
      text: "ヨルノブラウザ、無料でアイフォーン"
      speaker: 3
      pitch: -0.1
      speed: 0.95
    text_overlay: "再生もできるのだ"
    se: "ikisugi.mp3"
```

## memo
- video/audioはloop
- BGM randomly selected by python
- 各ファイルは src_に置くので、ファイル名だけで指定できる
- セリフが終わったら次のシーンに行く
- 1080x1920 30fps
- 字幕は下から20%くらいの位置にcenterで表示
- 字幕のフォントは太めで、白字に黒い縁取り