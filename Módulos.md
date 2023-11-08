A seguir serão descritos os módulos programados em Python que compõem a solução Pink.

Inicialmente, é feita a conexão com o banco de dados MySQL que, em nosso caso, está rodando localmente via Docker. Para isso, foi construído um módulo específico.

Neste módulo, nós realizamos a conexão com o banco via biblioteca MySQL e usamos um arquivo de environment para salvar senhas de modo que não fique visível ao usuário.