GPassword 是一个简单、高效、易用的手势密码库，基于 CAShapeLayer 和 UIBezeierPath。

## 特性

* 使用代理将手势密码图绘制完成的密码传出
* 使用 CAShapeLayer 和 UIBezeierPath，拥有更好的性能
* 支持定义 3*3、4*4...的矩阵
* 支持多种正常和选中的样式
* 使用 KeyChain 来存储相关信息

## 要求

* iOS 8.0+
* Xcode 9.0+
* Swift 4.0+

## 安装

使用 CocoaPods

```swift
pod "GPassword"
```

或者直接将 Source 文件夹拖到你的项目

## 使用

定义统一的样式，你可以调用：

```swift
GPassword.config { (options) in
    options.connectLineStart = .border
    options.normalstyle = .innerFill
    options.isDrawTriangle = true
    options.matrixNum = 3
}
```

你可以直接使用手势密码视图或者你可以将它添加到对应的视图控制器

```swift
fileprivate lazy var passwordBox: Box = {
    let box = Box(frame: CGRect(x: 50, y: 200, width: GWidth - 2 * 50, height: 400))
    box.delegate = self
    return box
}()
```

然后你需要实现 `EventDelegate` 里的两个代理方法将密码传出和通知绘制完成，业务逻辑也是在这两个方法中集成

```swift
extension PasswordViewController: EventDelegate {
    func sendTouchPoint(with tag: String) {
        password += tag
        // 获取到完整的手势密码
    }
    
    func touchesEnded() {
        // 根据类型（设置、确认、修改）来实现具体的业务逻辑
    }
}
```

具体可以参考 Demo 项目里的类文件 `PasswordViewController.swift`，我写了一个常用的逻辑，可以具体定制、添加动画和交互等

## 原理

1. 继承 CAShapeLayer 实现 `Point.swift` 类，添加到外层 `Box.swift` 上的 `layer` 属性上
2. 重写监听 touch 的几个方法，通过这几个方法获取到触控点，然后计算当前点在不在已绘制的 9 个之内，如果在点亮对应的点

    ```swift
    override open func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        handleTouches(touches)
    }

    override open func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
        handleTouches(touches)
    }

    override open func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
        noMoreTouches()
    }

    override open func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?) {
        noMoreTouches()
    }
    ```

3. 计算角度，在连线的过程中绘制角度是360度都有可能的，除了上下左右就是四个象限内部的点，上下左右好计算，四个象限需要利用`反三角函数 arcsin` 进行计算，角度算出后就可以在内部绘制各种小图形，这里我只实现了`三角形`

   ```swift
   private func calAngle() {
        let count = points.count
        if count > 1 {
            let after = points[count - 1]
            let before = points[count - 2]

            let after_x = after.frame.minX
            let after_y = after.frame.minY
            let before_x = before.frame.minX
            let before_y = before.frame.minY
            
            let absX = fabsf(Float(before_x - after_x))
            let absY = fabsf(Float(before_y - after_y))
            let abxZ = sqrtf(pow(absX, 2) + pow(absY, 2))
            
            if before_x == after_x, before_y > after_y {
                before.angle = 0
            } else if before_x < after_x, before_y > after_y {
                before.angle = -CGFloat(asin(absX/abxZ))
            } else if before_x < after_x, before_y == after_y {
                before.angle = -CGFloat(Double.pi) / 2
            } else if before_x < after_x, before_y < after_y {
                before.angle = -(CGFloat(Double.pi) / 2) - CGFloat(asin(absY/abxZ))
            } else if before_x == after_x, before_y < after_y {
                before.angle = -CGFloat(Double.pi)
            } else if before_x > after_x, before_y < after_y {
                before.angle = -CGFloat(Double.pi) - CGFloat(asin(absX/abxZ))
            } else if before_x > after_x, before_y == after_y {
                before.angle = -CGFloat(Double.pi * 1.5)
            } else if before_x > after_x, before_y > after_y {
                before.angle = -CGFloat(Double.pi * 1.5) - CGFloat(asin(absY/abxZ))
            }
        }
    }
    ```

## 感谢阅读

感谢大家阅读，如果有问题欢迎大家提 issue