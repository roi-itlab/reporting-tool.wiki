Если вы удаляете глобальный пакет, все приложения, ссылающиеся на него, сбой.

Вот различные варианты:

npm uninstall <name> удаляет модуль из node_modules, но не package.json

npm uninstall <name> --save также удаляет его из dependencies в package.json

npm uninstall <name> --save-dev также удаляет его из devDependencies в package.json

npm -g uninstall <name> --save также удаляет глобально