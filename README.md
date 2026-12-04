# IOCS_for_X1_MASAKA
シャープX1のHu-Monitor互換IOCS（Monitor）
I/O誌1983年2月号のHu-Monitor互換IOCSのMASK（加野島 英渡執筆）由来のIOCSです。
https://archive.org/details/Io19832/page/n325/mode/2up
# なぜMASAKAを作ったのか
MASK ver1.0 とSWORDをロードして動作させると行入力バッファ（$1403〜）が 
SWORD の先頭（$1500〜）に重なっているため、長い行を入力すると SWORD の
先頭が上書きされて壊れることがあります。MASAKA ではバッファを移して
この問題を解消したうえに機能をダイエットしてコンパクトにしました。
# どういう場合に使うのか
左のMASAKAフォルダを開いてMASAKA.d88をダウンロードしてください。

X1の実機があればよいですが、なくてもエミュレータで再現できます。
https://x1.onoda-pro.com/
MASAKA.d88をセットすればMASAKAモニターが立ち上がります。
SWORDも入っていますのでJ1500とすればSWORDが立ち上がります。
