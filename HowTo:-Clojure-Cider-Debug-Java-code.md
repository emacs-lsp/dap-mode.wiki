One of the limitations of Cider is that it does not support debugging Java(or it is not very easy to do so). This page provides information how to do that using `dap-mode`
As a bonus, it will also enable navigation through java code line finding definitions, references, implementations, etc.
1. Follow the guides on installing `lsp-java` and Java section of `dap-mode`.
2. Go to the root of your project and do
``` bash
lein pom
```
This command will generate a project with all deps which then could be imported in `lsp-java` project via the following configuration:

``` emacs-lisp
(setq lsp-java--workspace-folders (list "path to your project"))
```
3. Configure cider to start nrepl with remote debugging enabled and do `cider-jack-in`
```emacs-lisp
(setenv "JAVA_OPTS" "-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=1044")
```
4. Open a file from your project and call `lsp-java-enable`. This command will start Eclipse JDT server which will download all of the project sources.
5. Call `dap-debug` and select `Java Attach configuration` and enter port 1044 (the same port as the port above.).
6. Now you can open java type with `xref-apropos`, type a Java class name and then you can set breakpoints, go to definitions, find references, etc.
![Debug cider](https://github.com/yyoncho/dap-mode/blob/develop/screenshots/cider.png)