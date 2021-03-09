## Any型
データ型の１種でどんな値でも代入できる。

```swift
var ages: [Any] =  []
ages.append(24)
ages.append("三十")
ages.append(22.5)

for any in ages {
    print("彼は\(any)歳です。")
}
```

### Any型の使い方
とりあえずAny型の配列に入れといて後で振り分けとか。

```
let ages: [Any] = [24, "三十", 22.5, 35, 40, "45", 50.5, 60]
var numbers = [Int]()

for any in ages {
    if any is Int {
        numbers.append(any as! Int)
    }
}
numbers // [24, 35, 40, 60]
// Int型の配列が完成した。
```

[参照](https://wakahage-oji.net/swift-ep28/)
