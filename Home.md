### 事前準備

**前提**

以降の説明は、リポジトリを「/develop/project」配下に置いてある前提の説明です！
別の場所に置いている方は、適宜読み替えてください


1. フォーク

[Javaの人](https://github.com/adachishohei/springboot-practice)

[PHPの人](https://github.com/adachishohei/laravel-practice)

2. Dockerのインストール

docker for Macをインストールします

```
$ brew cask install docker
```

docker for macの環境設定(preferences)を開き、File Sharingタブを開き、 ＋ボタンから「/develop/projects/」を追加して、Apply & Restart ボタンをクリックして反映して下さい。

<img width="245" alt="docker-1" src="https://user-images.githubusercontent.com/41992406/60310263-0a138280-998d-11e9-8a64-fe98b3c7ad2a.png">

<img width="735" alt="docker-2" src="https://user-images.githubusercontent.com/41992406/60310266-0bdd4600-998d-11e9-9b5b-61352d1cd798.png">



docker for macの環境設定(preferences)を開き、Advanceタブを開き、 memoryを4Gくらいにしておいてください

<img width="498" alt="docker-3" src="https://user-images.githubusercontent.com/41992406/60310270-0da70980-998d-11e9-8803-f05313155a69.png">


3. 競合するポートを閉鎖(こちらは、開始前で大丈夫です)

今回使用するポートは、 Javaの人は、「8080, 3306」、PHPの人は、「80, 3306」なので、それが空いていることを確認してください

```
lsof -i:80
lsof -i:8080
lsof -i:3306
```

[TIPS]

- Kitematicをインストールしてると、便利な場面もあるかと思うので、お好みでインストールしておいてください
docker for macの環境設定(preferences)を開き、 Kitematicを選択すれば、Installできるかと思います