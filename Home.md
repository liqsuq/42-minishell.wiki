# 大まかなコードフロー
<img alt="minishell構造" src="https://github.com/user-attachments/assets/a9ce4137-807e-49de-9543-c0888a05616d" width="80%">

# EBNF(バッカス・ナウア記法)

```
<PARSE> ::= <PIPELINE>

<PIPELINE> ::= <SIMPLE_CMD>
             | <SIMPLE_CMD> '|' <PIPELINE>

<SIMPLE_CMD> ::= <CMDELEM>+

<CMDELEM> ::= <CMDWORD>
            | <REDIRECT>

<CMDWORD> ::= <WORD>+

<REDIRECT> ::= '>' <WORD>
             | '<' <WORD>
             | '>>' <WORD>
             | '<<' <WORD>
```

# GitHubフローの基本的な流れ

文書でよくある「背景・本文・結論」を「Issue・Branch・PR」に見立てるといいのかも。
本文が素のコードなのがなんともエンジニアらしい。

()内はリポジトリの運用方針による。

1. (課題認識をIssueにする)
<img alt="issue" src="https://github.com/user-attachments/assets/9b1a58ea-4f50-4a0e-8403-9efad064c9ca" width="50%">

2. mainからブランチを作成する(ブランチ名は明瞭簡潔に作業者が分かるように)
3. ブランチで変更をコミットしてリモートにプッシュする
4. プッシュしたブランチでプルリクエストする
<img alt="PR" src="https://github.com/user-attachments/assets/70cd35fe-fa00-49d0-bb94-dd7771ad8633" width="50%">

5. (プルリクエストのレビューを依頼する)
<img alt="review" src="https://github.com/user-attachments/assets/31fe7bbd-8af1-4672-b130-9c16b9ad3b2b" width="50%">

6. (レビューを行って問題が無ければapproveを行う)
<img alt="approve" src="https://github.com/user-attachments/assets/eddcc2f7-3a55-43f2-9d5a-44d39d79e14d" width="50%">

7. PRをmainにマージする
<img alt="merge" src="https://github.com/user-attachments/assets/ef928ccb-23dc-4c74-b38c-23d73efbc612" width="50%">


# git主要コマンド
<img alt="git主要コマンド" src="https://github.com/user-attachments/assets/a0eee6b6-f005-4394-8d90-e95b1405704e" width="80%">

# コマンドに渡された引数を確認する(print_args)
print_args.c:
```
#include <stdio.h>
int main(int argc, char **argv) {
    printf("Num: %d\n", argc);
    for (int i = 0; i < argc; i++) {
        printf("Arg %d: \"%s\"\n", i, argv[i]);
    }
    return 0;
}
```
実行例:
```bash
$ cc -o print_args print_args.c
$ ./print_args test1 test2 test3
Num: 4
Arg 0: "./print_args"
Arg 1: "test1"
Arg 2: "test2"
Arg 3: "test3"
$ ./print_args "" '' "    "
Num: 4
Arg 0: "./print_args"
Arg 1: ""
Arg 2: ""
Arg 3: "    "
```

# デバッグ関数(退避)

```
static void print_argv(char **str) {
	for (int i = 0; str[i] != NULL; i++)
		printf("arg[%d]: \"%s\"\n", i, str[i]);
}

static void print_env(t_env *env) {
	if (env == NULL)
		return;
	printf("key: %s, value: \"%s\"\n", env->key, env->value);
	print_env(env->next);
}

static void print_token(t_token *token) {
	if (token == NULL)
		return;
	printf("token: %d, word: \"%s\"\n", token->kind, token->word);
	print_token(token->next);
}

static void print_redir(t_node *redir) {
	if (redir == NULL)
		return;
	printf("redir: %d, args: \"%s\"\n", redir->args->kind, redir->args->word);
	print_redir(redir->next);
}

static void print_node(t_node *node) {
	if (node == NULL)
		return;
	if (node->args)
	{
		printf("node: %d, args:\n", node->kind);
		print_token(node->args);
	}
	if (node->redirects)
		print_redir(node->redirects);
	print_node(node->next);
}
```

# ねこ式カンマ演算子

```
char	*ft_strndup(const char *s, size_t n)
{
	char	*c;
	char	*ret;

	c = malloc(n + 1);
	if (c == NULL)
		return (NULL);
	ret = c;
	while (*s && n)
		*c++ = (n--, *s++);
	*c = '\0';
	return (ret);
}
```

# 参考資料
## Webページ
[Man page of BASH](https://linuxjm.sourceforge.io/html/GNU_bash/man1/bash.1.html)\
[bashソースコード](https://ftp.gnu.org/gnu/bash/)\
[シェル実装の課題を完走した - JUNのブログ](https://jun-networks.hatenablog.com/entry/2021/07/02/034002)\
[minishellの作り方](https://usatie.notion.site/minishell-29921d3ea13447ad897349acd5733d5e)\
[minishellをどこから手を付けていいのか分からない人へ(pipex, Exam Rank 04)](https://zenn.dev/grigri_grin/articles/54152e7b9e11f8)\
<img alt="the_architecure_of_bash" src="https://github.com/user-attachments/assets/89b58ce6-aeea-46c7-b300-3c6107e18d1f" width="60%">\
[The Architecture of Open Source Applications - The Borne-Again Shell](https://m-takagi.github.io/aosa-ja/aosa.pdf#page=53)\
[The GNU Readline Libraryを使った - メモの日々(2008-03-19)](http://ogawa.s18.xrea.com/tdiary/20080319p02.html)\
[コマンドラインツールを書くなら知っておきたい Bash の 予約済み Exit Code #Zsh - Qiita](https://qiita.com/Linda_pp/items/1104d2d9a263b60e104b)\
[低レイヤを知りたい人のためのCコンパイラ作成入門](https://www.sigbus.info/compilerbook)\
[構文解析 - アルゴリズム講習会](https://dai1741.github.io/maximum-algo-2012/docs/parsing/)\
[POSIX.1-2024 仕様書](https://pubs.opengroup.org/onlinepubs/9799919799/)\
↑Linuxが互換している(？)Unixが満たすべき仕様・bashもPOSIX互換を標榜している(追加機能もいっぱいある)\
[https://ja.wikipedia.org/wiki/終了ステータス](https://ja.wikipedia.org/wiki/%E7%B5%82%E4%BA%86%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9)

## 書籍
[詳解UNIXプログラミング(原題: Advanced Programming in the UNIX Environment)](https://www.amazon.co.jp/dp/4798134880/?coliid=I2SYHWXFFU6PKD&colid=36BZO7MSE5U02&psc=0&ref_=list_c_wl_lv_ov_lig_dp_it)\
[Linuxプログラミングインタフェース(原題: The Linux Programming Interface)](https://www.amazon.co.jp/dp/487311585X?ref=ppx_yo2ov_dt_b_fed_asin_title)





