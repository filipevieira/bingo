Bingo local (arquivo único)

Descrição

Este projeto contém um único arquivo `bingo.html` que implementa um sistema de bingo simples, totalmente local (sem backend) e pronto para abrir no navegador.

Funcionalidades

- Grade de números de 1 a 75 disposta em 5 colunas, com inputs no topo para configurar as letras (por padrão B I N G O).
- Clique em um número: ele aparece em tela cheia por 5 segundos e depois fica marcado como sorteado.
- Os números sorteados e as letras configuradas são persistidos localmente no `localStorage` do navegador. Eles só são removidos quando você clicar em "Redefinir" e confirmar.
- Botão "Compartilhar" tenta usar a API `getDisplayMedia` para capturar a tela e abrir uma nova janela com o stream (ideal para projeção/em telão).
- Interface responsiva e design simples.

Como usar

1. Abra `bingo.html` em seu navegador (arraste para a janela do navegador ou use `start <caminho>` no PowerShell).
2. Se quiser mudar as letras (por exemplo para um idioma diferente), altere os inputs no topo.
3. Clique em qualquer número para exibi-lo em tela cheia por 5s. Após isso, o número fica marcado como sorteado.
4. Para limpar as marcações: clique em "Redefinir" e confirme. Você poderá escolher também limpar as letras (voltam ao padrão B I N G O).
5. Para transmitir a tela: clique em "Compartilhar" e aceite a permissão do navegador. Nota: alguns navegadores requerem HTTPS ou permissões específicas para `getDisplayMedia`.

Compatibilidade e observações

- O funcionamento de compartilhamento de tela (`getDisplayMedia`) pode variar por navegador e por como a página foi aberta (via `file://` alguns navegadores limitam a API). Se não funcionar, tente servir o arquivo localmente com um servidor simples (por exemplo `python -m http.server 8000`) e abra via `http://localhost:8000`.
- Os dados são salvos no `localStorage` do navegador e são específicos do perfil/permissões do navegador. Limpar o armazenamento ou usar outro navegador/remover o perfil resultará em perda das marcações.

Sugestões

- Se desejar que eu adicione um modo de sorteio aleatório (sistema que sorteia números automaticamente), ou exportar/importar o estado (JSON), posso implementar rapidamente.

---
Feito para rodar 100% offline em um único arquivo `bingo.html`. Boa sorte!