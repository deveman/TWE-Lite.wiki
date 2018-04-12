
名	説
## cbAppColdStart()
電源投入時に呼び出される関数
## cbAppWarmStart()	
スリープ復帰時に呼び出される関数
## cbToCoNet_vMain()	
メインループ（無限ループではなく，割り込み等を起点として呼び出される）
## cbToCoNet_vRxEvent()	
無線パケット受信時に呼び出される関数
## cbToCoNet_vTxEvent()	
無線パケット送信完了時に呼び出される関数
## cbToCoNet_vNwkEvent()	
MAC層・ネットワーク層の各種イベント通知時に呼び出される関数
## cbToCoNet_vHwEvent()	
ペリフェラルの割り込み処理の遅延実行部．割り込み処理後に呼び出される関数
## cbToCoNet_u8HwInt()	
ペリフェラルの割り込み時に呼び出される関数．