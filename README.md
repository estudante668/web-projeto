Front-end Web Lab
Laboratório de estudos de desenvolvimento front-end, seguindo a trilha de aprendizagem da MDN Web Docs. O projeto evolui de uma página HTML simples para interfaces responsivas e interativas, com versionamento Git.
Objetivo
Aprender os fundamentos da Web e aplicar cada conceito em exercícios práticos, construindo um portfólio de desenvolvimento front-end.
Tecnologias e ferramentas
- HTML5 — estrutura e semântica.
- CSS3 — estilos, layout e responsividade.
- JavaScript — lógica e interatividade (próximas etapas).
- openSUSE Linux, Bash e Vim.
- Git e GitHub — versionamento.
- Google Chrome — testes no navegador.
- Node.js, npm e Prettier — ferramentas de desenvolvimento e formatação.
Estrutura do projeto
projeto-web/
├── README.md
├── .gitignore
└── site/
    ├── index.html
    ├── imagens/
    │   └── imagem-a.jpg
    ├── estilo/
    │   └── style.css       # a criar na etapa de CSS
    └── scripts/
        └── main.js        # a criar na etapa de JavaScript
Como executar
Clone este repositório pelo GitHub e acesse seu diretório:
cd projeto-web/site
Abra o arquivo index.html no navegador. No openSUSE via WSL, com Chrome instalado no Windows:
cmd.exe /c start chrome "$(wslpath -w index.html)"
Não é necessário instalar dependências para visualizar a página HTML estática.
Acompanhamento da evolução
Etapa	Conteúdo	Situação
01	Internet e World Wide Web	Estudado
02	Ambiente de desenvolvimento e sistemas de arquivos	Praticado
03	Linha de comando Linux	Praticado
04	Primeiro documento HTML e imagens	Em prática
05	CSS básico: seletores, propriedades e cores	Em estudo
06	CSS: fontes, caixas, margens e preenchimento	A iniciar
07	Layout: Flexbox e Grid	A iniciar
08	Design responsivo	A iniciar
09	JavaScript: fundamentos e DOM	A iniciar
10	Acessibilidade, testes e qualidade	A iniciar
11	Publicação e projeto final	A iniciar
Exercício atual — CSS básico
- [ ] Criar a folha de estilo em site/estilo/style.css.
- [ ] Vincular o CSS ao HTML usando link.
- [ ] Aplicar seletores de elemento e de classe.
- [ ] Alterar cores, fontes e tamanhos.
- [ ] Trabalhar com o modelo de caixas: margem, borda e preenchimento.
- [ ] Testar a página no navegador e registrar um commit.
Diário de desenvolvimento
Versão	Entrega	Estado
v0.1	Estrutura inicial e página HTML	Em desenvolvimento
v0.2	Primeiros estilos CSS	Planejado
v0.3	Layout responsivo	Planejado
v0.4	Interatividade com JavaScript	Planejado
v1.0	Landing page completa, testada e publicada	Planejado
Metodologia
1. Estudar o conteúdo da MDN.
2. Implementar um pequeno exercício no projeto.
3. Abrir a página no navegador e verificar o resultado.
4. Atualizar a lista de progresso deste README.
5. Registrar a evolução com um commit Git.
Referências
- MDN — Aprendendo desenvolvimento Web
- MDN — CSS básico
- GitHub Docs
- Pro Git
- Prettier
