# 🎉 Bingo local (arquivo único)

Bem-vindo! Este repositório contém uma versão single-file do Bingo com várias opções de configuração, telão sincronizável, export/import e controles de acessibilidade.

🔗 Abra o Bingo (GitHub Pages): [https://bingo.fvds.dev](https://bingo.fvds.dev)

---

## ✨ O que tem aqui

- `bingo.html` — aplicação completa (HTML/CSS/JS) pronta para abrir no navegador.
- Persistência via `localStorage` (estado salvo entre recarregamentos).
- Configurações rápidas através de um modal moderno (cores, tamanhos, comportamento do rodapé, etc.).
- Telão suave (overlay) e opção de abrir em nova aba que escuta `localStorage`.
- Export / Import de estado (JSON) e reset para padrões.

---

## 🚀 Uso rápido

1. Abra o link: [https://bingo.fvds.dev](https://bingo.fvds.dev) ou abra `bingo.html` localmente no navegador.
2. Clique em **Sortear** para sortear um número.
3. Clique em **Config** para ajustar tudo (cores, tamanhos, cor do chip destaque, etc.).
4. Use **Abrir telão** para projetar a última dezena em outra aba.

GIF rápido de demonstração:

![Demonstração curta](https://media.giphy.com/media/3o6Zt8MgUuvSbkZYWc/giphy.gif)

---

## 🧭 Controles principais

- Sortear: sorteia uma dezena não marcada.
- Abrir telão: abre overlay (na página) com a letra + número.
- Abrir telão (nova aba): cria uma página que escuta `localStorage` e mostra a última dezena sorteada.
- Iniciar auto: sorteia automaticamente X dezenas com intervalo configurável.
- Config: abre o modal com várias opções.
- Redefinir: restaura os padrões e limpa os sorteios.

---

## ⚙️ Configurações (modal)

No modal você controla:

- Nome do bingo
- Tamanho do texto do telão (px)
- Tempo de destaque (ms)
- Cores das letras (coluna B I N G O)
- Tamanho dos chips (px)
- Tamanho da fonte dos números nos chips (px)
- Tamanho da fonte dos números do painel (px)
- Cor de destaque do chip selecionado (color picker)
- Mostrar apenas o último sorteado (checkbox)
- Ordenação do rodapé (mais recente / mais antigo)
- Auto-draw: quantidade e intervalo

Todas as opções são salvas no `localStorage` automaticamente.

---

## 📣 Telão

- Ao sortear, o telão (overlay) mostra a letra e o número por alguns segundos. Ele usa uma cor suave baseada na cor definida para cada letra.
- Abrir em nova aba cria uma pequena página HTML que acompanha o estado via `localStorage` (útil para projeção ou segunda tela).

---

## 💾 Export / Import

- **Exportar**: baixa um JSON com o estado atual (útil para backup ou transferir para outra máquina).
- **Importar**: escolha um JSON válido exportado por essa app para restaurar o estado (letras, cores, sorteios, etc.).

---

## ♻️ Reset para padrões

- O botão **Redefinir** restaura os padrões do projeto (incluindo: bingoName, cor de destaque vermelha, `Mostrar apenas o último sorteado` ativado por padrão). Use com cuidado — os sorteios atuais serão apagados.

---

## 🧰 Troubleshooting

- Página exibindo código JS em vez de rodar? Faça um hard reload (Ctrl+F5) e verifique se o arquivo salvo foi o que você editou.
- Servindo via servidor: confirme `Content-Type: text/html`.
- Telão em nova aba não atualiza? Ambas as abas devem estar na mesma origem (mesmo host e protocolo) para que o `storage` event funcione.

---

## 📦 Deploy no GitHub Pages

- O site pode ser servido pelo GitHub Pages. Neste projeto, a URL configurada é: **[https://bingo.fvds.dev](https://bingo.fvds.dev)**.

- Para atualizar o site, faça push para a branch usada pelo Pages (normalmente `main`) e aguarde o deploy.

---

## 🙋‍♂️ Próximos passos que posso ajudar

- Gerar um GIF personalizado do seu fluxo e adicioná-lo ao README.
- Adicionar modo de impressão/export para cartelas de bingo.
- Criar botão para limpar apenas o histórico (manter letras e configurações).

---

Se quiser que eu atualize algo no README (mais gifs, imagens locais, ou um tutorial em vídeo), me diga e eu faço.

Boa sorte nas rodadas — e divirta-se! 🎲🎉
