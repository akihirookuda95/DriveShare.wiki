<h1>🚗 <strong>DriveShare アプリ仕様書</strong></h1>
<hr>
<h2>1. <strong>概要</strong></h2>
<p>ドライブルートの記録と共有を目的としたWebアプリケーション。<br>
自分が実際に走ったルートを地図上に記録し、写真やコメントとともに保存。<br>
後々SNS機能を追加し、他ユーザーとルート情報を共有できるサービスへ拡張予定。</p>
<hr>
<h2>2. <strong>開発目的</strong></h2>
<ul>
<li>自分の「お気に入りドライブルート」を記録して振り返りたい</li>
<li>他の人のドライブルートも参考にして、新しいドライブを楽しみたい</li>
<li>MaaS関連のプロジェクト経験を積む</li>
<li>転職ポートフォリオとして活用できるプロダクトを作る</li>
</ul>
<hr>
<h2>3. <strong>ターゲットユーザー</strong></h2>
<ul>
<li>ドライブが趣味の個人ドライバー</li>
<li>ドライブルートを探している旅行者・ライダー</li>
<li>自分の走ったルートを整理・共有したい人</li>
</ul>
<hr>
<h2>4. <strong>主要機能（MVP）</strong></h2>

機能名 | 説明
-- | --
ルート登録 | タイトル、説明、スタート地点、ゴール地点、経由地を登録する
ルート表示 | 地図上に登録ルートを描画し、情報を確認できる
ルート一覧 | 登録済みのルートを一覧表示し、選択して詳細を確認できる
ルート編集 | 登録済みルート情報を編集できる
ルート削除 | 不要なルートを削除できる
写真アップロード | ルートに関連する写真を登録し、表示できる


<hr>
<h2>10. <strong>運用方針・ルール</strong></h2>
<ul>
<li><code inline="">dev</code>ブランチで開発し、安定版は<code inline="">main</code>へマージ</li>
<li>コミットメッセージルール<br>
　<code inline="">feat:</code> 機能追加 / <code inline="">fix:</code> バグ修正 / <code inline="">refactor:</code> リファクタリング など</li>
<li>GitHub Issueでタスクを管理（タグ例：<code inline="">feature</code>, <code inline="">bug</code>, <code inline="">question</code>）</li>
</ul>
