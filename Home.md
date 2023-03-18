## Bootstrapインストール

1. Dockerfileにnodeインストールするためのコマンドを追加する。
```
# nodeのインストール
RUN cd /usr/bin
RUN curl -sL https://deb.nodesource.com/setup_18.x | bash -
RUN apt-get install -y nodejs
```
2. コンテナ生成  
`docker compose build`

### appコンテナ内作業
1. laravel/uiをインストール  
`composer require laravel/ui`
2. ログイン／ユーザー登録スカフォールドを生成  
`php artisan ui bootstrap --auth`
3. npm install  
`npm install && npm run dev`

参考：
https://readouble.com/laravel/8.x/ja/frontend.html?header=%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2588%25E3%2583%25AD%25E3%2583%2580%25E3%2582%25AF%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%25B3