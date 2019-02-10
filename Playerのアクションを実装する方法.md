# Playerに何かしらのアクションをさせたい場合
1. 対象のオブジェクト(無い場合は空のオブジェクト)にScripts > ActionTriggerをアタッチ
2. そのオブジェクトにBoxCollider2Dをアタッチ
3. そのオブジェクトのLayerをActionTriggerに変更
4. ActionTriggerのActionsのSizeを1にし、+を押した後、実行したい関数を指定
5. ゲーム中にPlayerを対象オブジェクトのBoxCollider2Dの前まで移動させ、スペースキーを押すと指定した関数が実行される  
(Playerの正面にあるActionTriggerレイヤーのColliderを取得し、そのオブジェクトのActionTriggerに指定された関数を実行)
  
  
**※ActionTriggerの使用例としてBlowerを作成した**
  
  
  
他にも例えば、、、
1. 箱を作ってActionTrigger、BoxColliderをアタッチし、LayerをActionTriggerに変更
2. 箱に「自身をPlayerの子オブジェクトにする」という処理の関数を書いたスクリプトをアタッチし、ActionTriggerのActionsにこの関数を指定  
→箱の前でスペースキーを押すと箱を動かせる(Playerと一緒に箱が移動する)