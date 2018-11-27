# LUNA PSGPAM

2018年時点の結論

PSGPAM (PSG Pulse Amplitude Modulation)
LUNA だと PSGPCM ではダメなわけ
チップのデータシートにはない周辺の回路
音声出力端子からスピーカーまで
REC.OUT端子の回路上の位置
LUNA におけるボリューム(半固定抵抗器)の選定
 LCD のコントラスト調整用半固定抵抗と同じ部品が採用されている
アンプの入力範囲と飽和
チャンネル合成
　加算合成
　調和合成

HD647180XP (HD64180コア、組み込み用デバイス付き、Z180相当、Z80ソフトウェアコンパチブル(一部除く))
HD647180XP 内蔵ローカルメモリ(512バイト)

LUNA のアクセスウェイト
共有メモリ

XPLX LUNA XP multiplex firmware
 TIMECOUNTER
 PCM
 PAM
 PSG
 SPK
 LPR
 FDC
 SIO0
 SIO1

PSG PCM/PAM データフォーマット
 bit7 REWIND+SIGNAL
 bit6 SIGNAL
 bit5 RESET

audio2 ホスト側エンコーダ

未解決の問題
 audio2 側のブロック境界ノイズ。1サンプル分の 0 が現れるケースがあるようだ。
 audio2 再生開始時に無音区間ができるケース。なにかが間に合っていない。
 PAM 周波数の向上と、相比の再選定。PAM 相間遷移の再評価。
 調和合成に基づく PSGPCM 側の検討。VR3番からの取り出しで何が変わるか。
 TIMECOUNTER との共存。
 未実装デバイスの実装。
 PSG MML ドライバのほうはどうしよう。
 
 