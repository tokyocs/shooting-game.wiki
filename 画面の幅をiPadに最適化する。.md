### やりたいこと
* 画面の幅をiPadのものに合わせる。

### 下記画像を参照のこと
![画面調整の方法](https://github.com/tokyocs/shooting-game/wiki/images/gamescene_adjust.png)

### `.aspectFill` と `.aspectFit` の違い

* `.aspectFill` は余計な部分を切って見えるように表示する。
* `.aspectFit` は画面にピッタリ合うように縮小・拡大して表示する。

```GameViewController.swift
// GameViewController.swift内
class GameViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        
        if let view = self.view as! SKView? {
            // Load the SKScene from 'GameScene.sks'
            if let scene = SKScene(fileNamed: "GameScene") {
                // Set the scale mode to scale to fit the window
                scene.scaleMode = .aspectFill // ここを.aspectFill もしくは .aspectFitにする
                
                // Present the scene
                view.presentScene(scene)
            }
            
            // 本番はこの下はすべてfalseにする（右下に表示されている数値）
            view.ignoresSiblingOrder = true
            view.showsFPS = true
            view.showsNodeCount = true
        }
    }
}
```
