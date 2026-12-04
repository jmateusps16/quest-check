# Quest Check

Ferramenta estática, mobile-first, para inspeção presencial de um headset Meta Quest 3 seminovo.

## Funcionalidades

- Oito vendedores previamente cadastrados apenas pelo primeiro nome, com Marcílio selecionado inicialmente. Nenhum preço, telefone, endereço ou dado de negociação acompanha o código.
- Checklist independente por aparelho: pendente, OK, falha ou não aplicável; itens críticos não permitem N/A.
- Preparação compartilhada, inspeção física, telas e lentes, funções, controles, bateria, acessórios, procedência, restauração, ativação e inventário.
- Resumo, comparativo, estimativa de autonomia, observações, exportação/importação JSON e impressão.
- Persistência no armazenamento local do navegador, sem backend ou sincronização. Faça backup antes de limpar dados do Safari. Backups podem conter informações pessoais inseridas por você: não publique esses arquivos.

## Publicar no GitHub Pages

1. Em Settings → Secrets and variables → Actions → New repository secret, crie `QUEST_ACCESS_KEY` com uma chave exclusiva, longa e aleatória (mínimo 16 caracteres). Não reutilize senhas nem tokens.
2. Em Settings → Pages → Build and deployment → Source, selecione **GitHub Actions**.
3. Em Actions → Publicar Quest Check → Run workflow, selecione a branch main e execute.
4. Confira a execução e abra https://jmateusps16.github.io/quest-check/ no Safari. Digite a chave cadastrada.

O workflow é manual. Para alterar a chave, atualize a secret e execute o workflow novamente. Para publicar mudanças no HTML, execute novamente o workflow.

## Limites da chave

GitHub Pages serve arquivos estáticos e públicos. O workflow gera apenas um verificador PBKDF2-HMAC-SHA256 (600.000 iterações, salt aleatório de 16 bytes); a chave em texto puro não é incluída no site nem no repositório. O navegador verifica a chave localmente via Web Crypto. Sem o arquivo gerado ou com chave incorreta, a interface permanece fechada. Recarregar a página ou clicar em Bloquear exige nova validação.

**Isso é uma barreira visual contra acesso casual, não autenticação server-side.** O código, os nomes pré-cadastrados e o verificador são públicos, e o bloqueio pode ser contornado. Uma senha fraca também pode ser adivinhada offline. O armazenamento local não é criptografado. Não insira senhas, informações financeiras, documentos ou outros dados sensíveis. Para controle de acesso real, use hospedagem com autenticação no servidor.

Os resultados de inspeção não são enviados ao GitHub pelo aplicativo. Noindex é apenas uma indicação aos mecanismos de busca, não controle de acesso.

## Inspeção

A decisão final é manual. Uma inspeção breve não elimina defeitos intermitentes, nem comprova saúde da bateria, garantia ou procedência. Restaure somente com autorização do vendedor, após os testes e antes do pagamento.
