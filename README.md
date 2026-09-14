# get_next_line

ファイルディスクリプタからテキストを1行ずつ読み込み、呼び出し元へ返す関数をCで実装したプロジェクトです。

```c
char *line;

line = get_next_line(fd);
while (line != NULL)
{
    printf("%s", line);
    free(line);
    line = get_next_line(fd);
}
```

一度の`read`でファイル全体を処理するのではなく、指定された`BUFFER_SIZE`ごとに読み込みます。1行を返した後も、次の行に属するデータを`static`変数へ保持し、次回の呼び出しから処理を再開します。

> A C function that reads and returns one line at a time from a file descriptor.

## このプロジェクトについて

get_next_lineは、フランス発のエンジニア養成機関「42」の課題です。繰り返し呼び出せる行読み込み関数の実装を通して、ファイルディスクリプタ、静的変数、動的メモリ管理、EOFの扱いを学びます。

関数の返り値は、読み込んだ1行を格納した動的確保済みの文字列です。改行が存在する場合は末尾の`\n`を含み、EOFへ到達して読み取る文字がなくなった場合、またはエラーが発生した場合は`NULL`を返します。

```mermaid
flowchart LR
    A[get_next_lineを呼ぶ] --> B[backupを確認]
    B --> C{改行を含む?}
    C -->|いいえ| D[BUFFER_SIZEずつread]
    D --> E[backupへ連結]
    E --> C
    C -->|はい| F[改行までを1行として切り出す]
    D -->|EOF| F
    F --> G[残りをbackupへ保存]
    G --> H[1行を返す]
```

## 実装でこだわった点

### 1. `static`変数で読み残しを保持する

`get_next_line`内の`backup`は`static`変数として宣言しています。通常のローカル変数と異なり、関数が終了しても値が保持されるため、前回の呼び出しで読みすぎた文字列を次回へ引き継げます。

例えば、1回の`read`で次の内容を取得したとします。

```text
first line\nsecond
```

この場合、最初の呼び出しでは`first line\n`を返し、`second`は`backup`へ残します。次の呼び出しでは、その`second`から読み込みを再開します。

### 2. 改行が見つかるまで追加で読み込む

`read_to_backup`は、次のいずれかを満たすまで`read`を繰り返します。

- `backup`内に改行が見つかった
- EOFへ到達した
- 読み込みエラーが発生した

読み取ったデータには終端文字`\0`を加え、既存の`backup`と`ft_strjoin`で連結します。`BUFFER_SIZE`より長い行でも、複数回に分けて読み込むことで1行として返せます。

### 3. 返す1行と次回分を分離する

改行を含むデータを読み込んだ後は、文字列を2つの領域に分けます。

| 処理 | 内容 |
| --- | --- |
| `extract_line` | 先頭から改行までを新しい文字列へコピーする |
| `update_stash` | 改行より後ろを新しい`backup`として保存する |

改行文字は現在の行に含めます。そのため、呼び出し側は複数行を順番に出力しても元の改行を維持できます。

### 4. 最終行に改行がなくても返す

テキストファイルの最終行が必ず改行で終わるとは限りません。EOFへ到達した時点で`backup`に文字が残っていれば、その内容を最後の1行として複製して返します。

```text
first line\n
last line
```

この例では、2回目の呼び出しで`last line`を返し、その次の呼び出しで`NULL`を返します。

### 5. 読み込み済みデータを使って不要な`read`を避ける

呼び出し開始時点で`backup`に改行が含まれている場合、新たに`read`せず、すでに保持しているデータから1行を切り出します。必要なところまで読み、残りを次回へ回す構造です。

### 6. エラーとEOFで状態を整理する

`read`が`-1`を返した場合は、読み込み用バッファと保持中の`backup`を解放して`NULL`を返します。EOF後に空文字列しか残っていない場合も`backup`を解放し、以降の呼び出しで読み取る行がないことを示します。

返された行は呼び出し側が所有するため、使用後に`free`する必要があります。

### 7. `BUFFER_SIZE`をコンパイル時に変更できる

ヘッダでは`BUFFER_SIZE`が未定義の場合のみ、既定値として`42`を設定しています。そのため、コンパイルオプションから任意の値を指定できます。

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 \
  get_next_line.c get_next_line_utils.c main.c
```

`1`のような小さい値や、大きな値でも同じインターフェースで動作します。

## 設計上の選択と限界

この実装は1つの`static char *backup`を使用するmandatory版です。異なる複数のファイルディスクリプタを交互に読み込むbonus仕様には対応していません。

文字列を追加で読み込むたびに、既存データと新しいデータを格納できる領域を確保してコピーします。構造が分かりやすい一方、非常に長い1行では連結回数とコピー量が増えます。

テキスト入力を対象としており、文字列の終端に`\0`を使用するため、バイナリファイルの読み込みは想定していません。

## 使用技術

- C
- Unix system call: `read`
- ファイルディスクリプタ
- `static`変数による状態保持
- `malloc`と`free`による動的メモリ管理
- 文字列の分割と連結

使用する補助関数も、`ft_strlen`、`ft_strdup`、`ft_strjoin`などとして実装しています。

## コンパイルと実行

### 必要環境

- Unix系OS（Linux / macOS）
- `cc`

### テスト用の`main.c`

```c
#include "get_next_line.h"

int main(int argc, char **argv)
{
    char *line;
    int  fd;

    if (argc != 2)
        return (1);
    fd = open(argv[1], O_RDONLY);
    if (fd < 0)
        return (1);
    line = get_next_line(fd);
    while (line != NULL)
    {
        printf("%s", line);
        free(line);
        line = get_next_line(fd);
    }
    close(fd);
    return (0);
}
```

### コンパイル

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
  get_next_line.c get_next_line_utils.c main.c -o gnl
```

### 実行

```bash
./gnl sample.txt
```

異なるバッファサイズで挙動を確認できます。

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 \
  get_next_line.c get_next_line_utils.c main.c -o gnl

cc -Wall -Wextra -Werror -D BUFFER_SIZE=9999 \
  get_next_line.c get_next_line_utils.c main.c -o gnl
```

## 主なファイル構成

| ファイル | 役割 |
| --- | --- |
| `get_next_line.c` | 読み込み、行の返却、残り文字列の更新 |
| `get_next_line_utils.c` | 文字列の複製、連結、改行検出、行の切り出し |
| `get_next_line.h` | マクロ、必要なヘッダ、関数プロトタイプ |

## この実装を通して学んだこと

- 関数呼び出しをまたいで状態を保持する`static`変数の性質
- getline関数がどのようにして実装されているか。
- `read`の返り値から成功、EOF、エラーを区別する方法
- 読み込む単位と、呼び出し側へ返す単位が異なる処理の設計
- 所有権を意識して、確保したメモリを適切なタイミングで解放する重要性
- 空ファイル、改行のみの行、改行なしの最終行など境界条件への対応
