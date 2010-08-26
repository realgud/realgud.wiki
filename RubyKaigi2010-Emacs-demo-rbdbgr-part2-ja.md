コマンドライン枠でコマンドを使う代わりに、ソースコード枠の方で操作することもできます。単一キーストロークだけでデバッガコマンドを実行できるマイナーモードがあります。rdebug-short-key-mode というのがそれです。実際にやってみましょう。
Instead of running commands in a commmand-line window, you can run commands inside the source-code window. There is minor mode that allows single key-strokes to run debugger commands. This is called rdebug-short-key-mode. Let me show that.

`M-x rdebug-short-key-mode`

"ShortKeys" という表示が出たことと、ファイルのバッファがリードオンリーになっているのがポイントです。
Notice the "ShortKeys" indicator and also notice the file is now read only. [points to %%].

この状態でスペースキーを叩くとステップ実行できます。一番下には実際に実行されたコマンドが表示されています。
Now when I hit the space bar, I step a statement. And down in the bottom message area I see the debugger command that was run. 

コールスタック枠には2行表示されています。一つはいま実行している gcd メソッドの、もう一つは gcd を呼び出している箇所のものです。
Notice the call-stack window now has two entries: an entry to reflect that I am in the gcd method and an entry for the place where I called gcd.

ブレークポイントを置くには、b をタイプします。デフォルト状態では有効になりますが、t をタイプすると無効になります。再び t をタイプすると有効に戻ります。
To set a breakpoint I type "b". Breakpoints are enabled by default but to toggle the breakpoint from enabled to disabled I type "t". Type "t" again and the breakpoint is enabled.

Translation courtesy of SAWADA Tadashi.
