Docker側にホスト側のAWS Credentailsを読み込ませるときは以下のように行う。

`volumes:`の場所にパスを追記することで、Docker側にAWSのCredentialsを渡すことができる

```
version: '3'
services:
  python3:
    restart: always
    build: .
    container_name: 'python3'
    working_dir: '/root/'
    tty: true
    volumes:
      - ./opt:/root/opt
      - $HOME/.aws/:/root/.aws/
```
