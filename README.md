# Debt-Collection-System

## Backups

Ao abrir o sistema, é registrada/atualizada uma tarefa diária do Windows para
executar o backup às 23:59, mesmo com a janela do sistema fechada. O usuário
precisa continuar conectado ao Windows e o computador ligado para a tarefa rodar.
O primeiro backup agendado ocorre no próximo horário configurado.

Os arquivos ficam na pasta `backup` ao lado do programa e seguem o formato
`lista_de_clientes_DD-MM-AAAA_HH-MM.db` (com sufixo numérico se houver mais de
um backup no mesmo minuto). Backups manuais e após novos cadastros usam o mesmo
formato. Se não houver clientes cadastrados, nenhum arquivo de backup é criado;
as execuções agendadas ficam registradas em `backup/backup.log`.
