# Score
シリーズとバージョンが違うと、スコアが変わるので注意してください。なお、fasterwhisperおよびjyakoTenシステムとの相性なので、高スコアが高品質というわけではありません。
目安、および同じ音声セットで設定を変えての比較に役立ててください。

## ITA 324 Recitation
### [SpeedSpeech-JA-2022 (ITA04)](https://ast-astrec.nict.go.jp/release/speedspeech_ja_2022/download.html)
私の知る限りの最高品質の音声 [クリエイティブ・コモンズ表示-非営利4.0国際パブリック・ライセンス](https://creativecommons.org/licenses/by-nc/4.0/deed.ja)

| スコア | バージョン | software |model | type | beam | vad | コメント
| ----  | ---- | ---- | ----| ---- |  ---- | ---- |   ---- |  
| 321.413  | 0.107| faster-whisper | large-v3 | float32 |  10 | yes |  | 
| 321.421 | 0.107 | faster-whisper | large-v3 | int8 |  10 | yes |  基本floatの方がいいはずだけど、誤差の範囲 | 
