# 実装ガイド

## 前提条件

- RDRA2.0の図を読むことができる
- Jigを利用する

## プロジェクト準備

- Javaプロジェクトを準備し、JIGを導入
    - dddjava/jig-tutorial: JIGを使用した開発のチュートリアル [https://github.com/dddjava/jig-tutorial](https://github.com/dddjava/jig-tutorial) 参照
- 型 `domain.type` の基本セットを準備
    - TODO: 汎用的な型セットを用意する

## 実装手順

### システム全体を把握

まずはRDRAの図全体を読み、システムの全体のイメージを掴む。

## ドメイン層実装

ビジネスルールをドメイン層に実装する。
画面やDBから実装を行わないこと。

### 情報モデル図

RDRAの情報モデル図を見る。

![](images/01_rdra_info_model.png)

情報がパッケージとなるように実装していく。

空でよいので、クラスを作成。

```java
    package library.domain.model.book;
    
    /**
     * 本
     */
    public class Book {
    }
```

`[package-info.java](http://package-info.java)` 作成。

```java
    /**
     * 本
     */
    package library.domain.model.book;
```

情報を空クラスで一通り実装した状態でJIGを生成。

ビジネスルール関連図 `business-rule-relation.svg` は次のようになる。

![images/business-rule-relation.svg](images/business-rule-relation.svg)

情報モデルの繋がりを参考に、フィールドを持たせる。

例えば、蔵書は本情報を持つ筈なので、 `BookCollection` のフィールドに `Book` を追加。

```java
    /**
     * 蔵書
     */
    public class BookCollection {
        Book book;
    }
```

パッケージ関連図 `package-relation-depth4.svg` 

![images/package-relation-depth4.svg](images/package-relation-depth4.svg)

本の著者やタイトルのように、必要と思われるクラスは作成していく。

```java
    /**
     * 本
     */
    public class Book {
        Author author;
        Title title;
    }
```

### バリエーション図

次に、バリエーション図を見ながら区分値を実装。

![images/_2020-02-09_05.30.41.png](images/_2020-02-09_05.30.41.png)

例えば、遅延日数は貸出図書が返却する筈なので、 `library.domain.model.bookonloan` パッケージに配置。

```java
    package library.domain.model.bookonloan;
    
    /**
     * 遅延日数
     */
    public enum DelayStatus {
        遅延日数３日未満,
        遅延日数７日未満,
        それ以外
    }
```

条件式。

```java
    package library.domain.model.bookonloan;
    
    import library.domain.type.date.Date;
    
    /**
     * 貸出期限
     */
    public class LoanPeriod {
        Date value;
    
        public LoanPeriod(Date value) {
            this.value = value;
        }
    
        public static LoanPeriod loanPeriod(LoanDate loanDate) {
            return new LoanPeriod(loanDate.value().plusDays(14));
        }
    }
```

条件図も実装。

```java
    package library.domain.model.bookonloan;
    
    /**
     * 貸出制限
     */
    public enum LoanRestrictions {
        貸出５冊まで,
        貸出７冊まで,
        貸出４冊まで,
        貸出不可
    }
```

### 状態モデル図

状態をenumで実装。

```java
/**
 * 蔵書の状態
 */
public enum BookCollectionStatus {
    在庫中,
    貸出中
}
```

```java
/**
 * 貸出期限状態
 */
public enum LoanPeriodStatus {
    期限内,
    期限切れ
}
```

### JIGを生成しながら実装

ビジネスルール関連図を見ると、依存関係がない、未使用クラスがあることがわかる。

![](images/2020-02-11-06-08-21.png)

会員は会員種別を持つ、蔵書は蔵書の状態を持つ筈という風に、JIGの図を生成し依存状態が適切か、ねじれていないかを確認しながら、クラスの実装を進めていく。

JIGを生成するために、空クラスや `null` を返却するだけの空メソッドの実装で構わない。

### 気をつけること

- 「ドメイン以外」の実装は全部あとにおき、使わないクラス(ドメイン)でも実装すること。
    - 「とりあえず貸出ユースケースのみを実装したいので、関連するクラスのみを実装する」というようなことはしない。
    - 要・不要の判断をするより、いりそうならとりあえず実装してみる。
        - 後々捨てることになっても構わない。

### RDRAの図と実装に乖離が発生する場合

実装を進めると、RDRAの図通りの実装が難しいケースがでてくる。

例えば今回は、RDRAの情報モデル図には「取置」はないが、ビジネスユースケース図や業務フロー図を見て「貸出予約」と「取置」は別のモデルとして取り扱うこととした。

![](images/01_rdra_info_model.png)

![](images/2020-02-11-06-40-50.png)

この場合、必要であればRDRAの図の方に修正をフィードバックする。
フィードバックしない場合、RDRAの図と実装が乖離していることがわかるように、TODOやFIXMEコメントを残しておく。

このように開発者による判断によってRDRAの図とは異なる実装をすることはOKだが、独断で変に言葉を読み替えて実装しないようには気をつけること。
関係者でJIGの図やExcelの一覧を確認し、必ず話し合いを行うこと。

### バリエーションの条件図によるテストケース作成

貸出制限は会員の現時点の全貸出図書を元に判定する必要があるため、`MemberAllBookOnLoans` というクラスを作成し、ここで判断することにした。

```java
/**
 * 会員の全貸出図書
 */
public class MemberAllBookOnLoans {
    Member member;
    BookOnLoans bookOnLoans;

    LoanRestrictions loanRestrictions(Date date) {
        // 貸出制限の判断
    }
```

条件図をそのままテストケースとして使うことができる。

![](images/2020-02-11-07-00-59.png)

```java
class MemberAllBookOnLoansTest {

    @ParameterizedTest
    @CsvSource({
        "大人, 2020-01-04, , 貸出５冊まで",
        "大人, 2020-01-04, 2020-01-03, 貸出不可",
        "大人, 2020-01-04, 2019-12-31, 貸出不可",
        "大人, 2020-01-04, 2019-12-30, 貸出不可",
        "子供, 2020-01-04, , 貸出７冊まで",
        "子供, 2020-01-04, 2020-01-03, 貸出４冊まで",
        "子供, 2020-01-04, 2019-12-31, 貸出４冊まで",
        "子供, 2020-01-04, 2019-12-30, 貸出不可"
    })
    void 貸出制限の判定ができる(MemberType memberType, String loanDate1, String loanDate2, LoanRestrictions expected) {
        // テスト
    }
}
```

## リポジトリ、サービス実装

TODO: ユースケースとサービスが対応する筈。JIGの図でどうみるか。


## 画面実装

TODO: 画面仕様をどう決めるのか。APIにしてしまうのか？

### 注意すること

フロントの関心事とビジネスルールの関心事は別のこと

## データベース設計

データベース設計をモデル設計は全くの別物。