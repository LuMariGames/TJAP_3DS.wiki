## 日本語
段位道場はTJAP3やOpenTaiko等の様に1曲ずつ流す感じでは無いので、そのシミュで作られた段位は対応していない。  
ではどうするかとなると、**3曲を1曲としてまとめる**必要がある。

何言ってるか分からないと思うので分かりやすく説明します。

例えば、.tja形式の譜面が1つ、.ogg形式の音楽ファイルが3つあるとしよう。  
```
dan-i/
     song1.ogg
     song2.ogg
     song3.ogg
     main.tja
```
その.oggの音楽ファイルを音声編集ソフトを用いて、曲を繋げて1つのデータとして扱います。  
```
dan-i/
     song.ogg (song1.ogg~song3.ogg)
     main.tja
```
そして繋げた音楽データを使って段位を作成するという感じです。  
既に譜面データがある場合はDELAYなどを用いてオフセットを調節すれば完成です。  

因みにこれは太鼓さん大次郎で段位を作る時も同じやり方です(多分)。

正直言って改良している自分でも不便だと思うので出来そうな時に対応させたいと思ったので#NEXTSONG 使える様にしました(過去形)

と言う訳でこのやり方は古くなってます。  
今は簡単に作れる様になったのでドンドン作りましょう！

## English  
The stage dojo does not feel like playing one song at a time like TJAP3 and OpenTaiko, so the stage made with that simulation is not supported.
So when it comes to what to do, it is necessary to summarize **3 songs into one song**.

I don't know what you're saying, so I'll explain it in an easy-to-understand way.

For example, suppose you have one .tja format score and three .ogg format music files.
```
dan-i/
     song1.ogg
     song2.ogg
     song3.ogg
     main.tja
```
The .ogg music file is treated as one data by connecting the song using audio editing software.
```
dan-i/
     song.ogg (song1.ogg~song3.ogg)
     main.tja
```
And it's like creating a stage using the connected music data.
If you already have sheet music data, you can adjust the offset using DELAY, etc. to complete it.

By the way, this is the same way when making a dan rank with Taiko-san Daijiro (probably).

To be honest, I think it's inconvenient for me to improve it, so I'd like to respond when I think I can do it (undecided)