# Debt-Collection-System

## Backups

Ao abrir o sistema, é registrada/atualizada uma tarefa diária do Windows para
executar o backup às 23:59, mesmo com a janela do sistema fechada. O usuário
precisa continuar conectado ao Windows e o computador ligado para a tarefa rodar.
O primeiro backup agendado ocorre no próximo horário configurado.

O sistema mantém um único backup completo na pasta `backup`, ao lado do programa,
com o formato `lista_de_clientes_DD-MM-AAAA_HH-MM.db`. Cada cópia contém o banco
SQLite inteiro, incluindo todos os clientes, histórico e contas. Um novo backup
só substitui o anterior depois de ser criado e validado; backups antigos
reconhecidos pelo sistema são removidos nessa rotação. Se não houver clientes,
nenhum backup novo é criado. As execuções agendadas ficam registradas em
`backup/backup.log`.

Para restaurar os dados, feche o sistema e substitua o arquivo `clientes.db`
usado pelo programa por uma cópia do arquivo mais recente da pasta `backup`,
mantendo o nome `clientes.db`.

O programa mantém `clientes.db` em um caminho fixo ao lado do script/executável,
independentemente da pasta de onde foi iniciado. Se esse arquivo estiver ausente
ou inválido, ou não tiver clientes enquanto houver backup com dados, tenta
restaurar automaticamente o backup válido mais recente das pastas `backup`,
`backups` ou da pasta do programa antes de criar um banco novo. Uma restauração
bem-sucedida é informada na abertura do sistema.
