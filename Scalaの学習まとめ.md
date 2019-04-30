# Scalaの学習

https://dwango.github.io/scala_text/
より
## Scalaとは

- オブジェクト指向プログラミングと関数型プログラミングの統合
- Javaと互換性があり、ライブラリも使用可能

## Scalaの基本

- 変数には、`val`と`var`の2種類がある
  `val`は値の再代入が不可。`var`は値の再代入が可能。基本的には`val`のみでプログラミングする
    Swiftでいうところの、`let`(再代入不可)と`var`(再代入可能)

## 制御構文
### if式
```Scala
if (条件式) A {else B}
```

### while式
```Scala
while (条件式) A
```

### for式(`flatMap`・`map`・`withFilter`・`foreach`などあるが、ここでは基本的な使い方)
```Scala
for(ジェネレータ1; ジェネレータ2; ... ジェネレータn) A

# ジェネレータ1 = a1 <- exp1; ジェネレータ2 = a2 <- exp2; ... ジェネレータn = an <- expn
```
ex)
```Scala
for (x <- 1 to 5; y <- 1 until 5) {
    println("x = " + x + "y =" + y)
}
```
`1 to 5`は1から5まで(5を含む)の範囲  
`1 until 5`は1から5まで(5を含まない)の範囲です。

for-comprehension)
```Scala
for (e <- List("A", "B", "C", "D", "E")) yield {
    "Pre" + e
}
```
`for`構文は`yield`キーワードを使うことで、
コレクションの要素を加工して返すという全く異なる要素に使うことが可能

### match式

```Scala
マッチ対象の式 match {
    case パターン1 [if ガード1] => 式1
    case パターン2 [if ガード2] => 式2
    case パターン3 [if ガード3] => 式3
    case ...
    case パターンN [if ガードN] => 式N
}
```
漏れがないようにするために、パターンにワイルドカード(`_`など)を使用することも可能

## クラス
### フィールド定義

```Scala
(private[this/package名]/protected[package名]) (val/var) fieldName: Type = Expression
```
※  `private[this]`を付けたフィールドへのアクセスは一般にJVMレベルでのフィールドへの直接アクセスになるため、若干高速。


### 抽象メンバー
その時点では実装を書くことができず、後述する継承の際に、メソッド・フィールドの実装を与えたいという時に、抽象メンバーを定義する。

メソッドver)
```Scala
(private[this/package名]/protected[package名]) def methodName(parameter1: Type1, parameter2: Type2, ...): ReturnType
```
フィールドver)
```Scala
(private[this/package名]/protected[package名]) (val/var) fieldName: Type
```


### 継承
#### 目的

1. スーパークラスの実装をサブクラスでも使うことで実装を再利用すること
2. 複数のサブクラスが共通のスーパークラスのインターフェースを継承することで処理を共通化すること(サブタイピング・ポリモーフィズムと呼ぶ)

    - Scalaでは、トレイトという仕組みで複数の実装の継承を実現している。(下記のトレイトを参照)

通常のScalaのクラスの継承)
```Scala
class SubClass(....) extends SuperClass {
    ....
}
```

## オブジェクト

- Scalaでは、全ての値がオブジェクトで、全てのメソッドは何らかのオブジェクトに所属している

`object`構文の主な用途

1. ユーティリティメソッドやグローバルな状態の置き場所
2. オブジェクトのファクトリメソッド
3. Singletonパターン

objectの基本構文
```Scala
object オブジェクト名 extends クラス名 with トレイト名2 ... {
    本体
} 
```

- クラスと同じファイル内、同じ名前で定義されたシングルトンオブジェクトは、コンパニオンオブジェクトと呼ばれる
    - コンパニオンオブジェクトは、対応するクラスに対して特権的なアクセス権を持つ


## トレイト

- Scalaのトレイトはクラスからコンストラクタを定義する機能を抜いたようなもの
トレイトの定義
```Scala
trait TraitName {
    (a filed or a method definition)の0回以上の繰り返し
}
```
### トレイトの基本
クラスに比べて以下のような特徴がある
- 複数のトレイトを1つのクラスやトレイトにミックスインできる
    - 複数のクラスを継承させたい場合は、クラスをトレイトにする必要がある
- 直接インスタンス化できない
    - トレントを使うときは通常、それを継承したクラスを作る。トレントが単体で使われることを想定していないための制限である。
- クラスパラメータ(コンストラクタの引数)を取ることができない
    - トレイトに抽象メンバを持たせることで値を渡すことが可能
    ```Scala
    trait TraitA {
        val name: String
        def printName(): Unit = println(name)
    }

    // クラスにしてnameを上書きする
    class ClassA(val name: String) extends TraitA

    object ObjectA {
        val a = new ClassA("Objective-C")

        // nameを上書きするような実装を与えてもよい
        val a2 = new TraitA { val name = "Swift" }
    }
    ```

### 菱形継承問題を解決するための線形化(linearization)
継承関係が複雑になったメソッドを全て明示的に呼ぶのは大変であるため、
トレイトがミックスインされた順番をトレイトの継承順番とみなす線形化という機能がある。

```Scala
trait TraitA {
    def greet(): Unit
}

trait TraitB extends TraitA {
    override def greet(): Unit = println("Good morning!")
}

trait TraitC extends TraintA {
    override def greet(): Unit = println("Good evening!")
}

class ClassA extends TraitB with TraitC
```

実行文)
```
scala> (new ClassA).greet()

Good everning!
```
トレイトの継承順番が線形化され、後からミックスインした`TraitC`が優先されているため、`ClassA`の`greet`メソッドの呼び出しで`TraitC`の`greet`メソッドが実行されている。

### 自分型

- 自分型を使う場合、抽象トレイトを指定し、後から実装を追加するという形になる。(このように後(または外)から利用するモジュールの実装を与えることを依存性の注入と呼ぶ)
- 型の循環参照(相互参照)を許す

#### 落とし穴：トレイトの初期化順序
```Scala
trait A {
    val foo: String
}

trait B extends A {
    val bar = foo + "World"
}

class C extends B {
    val foo = "Hello"

    def printBar(): Unit = println(bar)
}
```

実行文
```
scala> (new C).printBar()

nullWorld
```
Scalaのクラス・トレントはスーバークラスから順番に初期化される。
そのため、この例では、クラス`C`はトレイト`B`を継承し、トレイト`B`はトレイト`A`を継承している。
つまり、初期化はトレイト`A`が一番先に行われ変数`bar`が宣言され、中身は何も代入していないので、nullになる。次に、トレント`B`で変数`bar`が宣言され、`null`である`foo`と"World"という文字列から`"nullWorld"`という文字列が作られ、変数`bar`に代入される。

#### トレイトの`val`の初期化順序の回避方法

```Scala
trait A {
    val foo: String
}

trait B extends A {
    lazy val bar = foo + "World" //もしくは def bar でもよい
}

class C extends B {
    val foo = "Hello"

    def printBar(): Unit = println(bar)
}
```

実行文
```
scala> (new C).printBar()

HelloWorld
```
`bar`の初期化に`lazy val`を使うことで、`bar`の初期化が実際に行われるまで遅延されることがなくなる。

## 型パラメータと変位指定

Scalaでは、何も指定しなかった型パラメータは通常は非変(invariant)になる。

### 共変(covariant)

配列型はJavaでは共変
```Java
Object[] objects = new String[1];
objects[0] = 100;
```
このコードは、Javaはコードとしてコンパイルは通るが、
実行すると、`java.lang.ArrayStoreException`が発生する。
これは、`objects`に入っているのが、実際には、`String`の配列(`String`のみを要素として持つ)なのに、2行目で`int`型(ボクシング変換されて`Integer型`)の値である`100`を渡そうとしていることになる。

配列型はScalaでは非変なので、上記のコードをコンパイルするとその時点でエラーが表示される。

