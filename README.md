# Feli e Amigos Academy — Gestão

Aplicação web progressiva (PWA), responsiva e com funcionamento offline.

## Activar no GitHub Pages
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, seleccione **Deploy from a branch**.
3. Escolha a branch **main** e a pasta **/(root)**; guarde.
4. Aguarde a publicação. O endereço esperado é: https://felicidadedias.github.io/feli-e-amigos-academy-gest-o/

## Funcionalidades
- Cadastro permanente de alunos e arquivo/reactivação sem apagar histórico.
- Cadastro e arquivo de cursos.
- Matrículas com turmas e horários pré-carregados.
- Pagamentos por selecção de turma/horário e lista dos alunos inscritos nessa turma.
- Registo de pagamentos parciais e recibo imprimível.
- Despesas.
- Painel financeiro e relatório mensal, com saldo inicial, lucro líquido, saldo final transitável e património líquido estimado. O fecho do mês transporta o saldo para o mês seguinte.
- Exportação CSV e cópia de segurança/restauro JSON.
- Base de dados local IndexedDB e cache offline.

## Limites importantes desta versão
- Os dados ficam no navegador e dispositivo em que são registados.
- Dois telemóveis não sincronizam automaticamente. Use cópias JSON para transferir dados manualmente.
- Ainda não há contas individuais, autenticação real ou permissões de administrador/secretária.
- O relatório de saldo por aluno é indicativo, baseado na propina mensal e pagamentos associados; não substitui reconciliação contabilística.
- Faça backups frequentes. Limpar os dados do navegador pode apagar os dados locais.

Não introduza dados pessoais reais de alunos antes de definir uma política de acesso, cópia de segurança e protecção dos dispositivos.
