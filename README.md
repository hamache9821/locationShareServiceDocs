# 車載クラスタを取り巻く位置情報共有サービスのまとめ

## 現状把握しているサービスたち  
* [今ココなう！(β)](http://imakoko-gps.appspot.com/)  
ここではこれを本家とする  
[@fujitalon](https://twitter.com/fujitalon)さんが開発・運用していたのだが、
音信不通より事実上の運用終了状態  

* [ドラココなう！](https://dorakoko.com/)  
[@Wangdora](https://twitter.com/wangdora)さんが開発・運用している事実上の後継サービス  

* [ココイコなう！(α)](http://www.hirakky.jp/kokoiko/)  
[hirakky](https://www.hirakky.jp/)さんが開発・運用している本家風サービス  

* [仮ココなう](https://github.com/hamache9821/ImacocoServer)  
[@hamache9801](https://twitter.com/hamache9801)さんが開発している本家のサーバ機能のエミュレータ  
  [令和対応版](https://github.com/hamache9821/ImacocoServer/commit/07ba9920d332c77c8f9d743c66b94bb47fa77fce)をもって開発終了とする  

* [ろけぽす](https://locapos.com/)  
[@tmyt](https://twitter.com/tmyt)さんの開発した汎用位置情報共有SaaS  

## 各OS別クライアント対応状況

|名称|タイプ|運用状況|Windows|WindowsPhone|Android|iOS|Web|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|[今ココなう！(β)](http://imakoko-gps.appspot.com/)  |PaaS|×|〇||〇|〇|〇|
|[ドラココなう！](http://ch.nicovideo.jp/Wangdora/blomaga/ar893567)  |PaaS|〇|||[〇](http://ch.nicovideo.jp/Wangdora/blomaga/ar792238)|[〇](http://park5.wakwak.com/~mai/reg.html)|[〇](http://ch.nicovideo.jp/Wangdora/blomaga/ar1088770)|
|[ココイコなう！(α)](http://www.hirakky.jp/kokoiko/)  |PaaS|△|||[〇](http://www.hirakky.jp/kokoiko/apk/app_kokoiko_Version1.4.0.apk)|||
|[仮ココなう](https://github.com/hamache9821/ImacocoServer)  |SaaS|×|||×|×|×|
|[ろけぽす](https://locapos.com/)  |SaaS|〇|[〇](http://soft.udonge.net/mikaboshi/)|[〇](http://soft.udonge.net/mikaboshi/)||||
  
〇：あり　△：開発中  ×：停止
