+ 依赖

    ```
    $ apt install gtk3 fontconfig xorgproto ninja cmake clang pkg-config llvm python3 python-pip libglvnd-dev
    ```
    安装高版本`dart-sdk`

+ 同步

    ```
    $ cd termux-flutter/engine
    $ make sync 
    ```

+ 编译

    ```
    $ make
    ```

+ 打包`dart-sdk.tar.gz`和`engine.tar.gz`

    ```
    $ make release
    ```
