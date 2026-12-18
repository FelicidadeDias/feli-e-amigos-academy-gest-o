# Feli e Amigos — Portal de Gestão

Portal com dois sistemas independentes, publicados no mesmo endereço e separados por dois botões na página inicial.

## Aceder aos projectos

- **Feli e Amigos Academy — Centro Físico:** `academy.html`
- **Centro Fely e Amigos — Aulas ao Domicílio:** `aulas-domicilio.html`

Página inicial: https://felicidadedias.github.io/feli-e-amigos-academy-gest-o/

## Projecto 1 — Centro Físico

Mantém o sistema de gestão académica e financeira já existente:
- Alunos, cursos e matrículas.
- Pagamentos e recibos.
- Despesas.
- Relatórios financeiros, saldos e fecho mensal.
- Cópia de segurança e restauro JSON.

## Projecto 2 — Aulas ao Domicílio

Sistema autónomo com:
- Cadastro de alunos e encarregados, contactos, idade e localização.
- Cadastro de professores e especialidades. O responsável é criado como professor inicial.
- Pagamentos e pacotes semanais/mensais.
- Registo de aulas, conteúdos, faltas, cancelamentos e reagendamentos.
- Controlo de deslocações, taxa cobrada e custo real.
- Relatórios de assiduidade, desempenho e recebimentos.
- Exportação CSV e cópia de segurança/restauro JSON.

### Preços de referência — Aulas ao Domicílio

- Leitura e escrita: 2.000 Kz por aula (4–17 anos); 2.500 Kz (18+).
- Matemática: 2.500 Kz por aula.
- Acompanhamento escolar: 2.000 Kz (até 14 anos); 2.500 Kz (15+).
- Transporte por aula: 1.000 Kz nas zonas próximas da Estalagem/Moagem; 1.500 Kz nas restantes zonas da área de cobertura.
- Duração de referência: 60 minutos.
- Remuneração do professor: 50% do total efectivamente recebido em cada dia, incluindo o valor das aulas e do táxi/transporte; os restantes 50% pertencem ao Centro. O apuramento é feito por data de recebimento e por professor.
- Pacotes: 2, 3 ou 5 aulas por semana; o mensal considera quatro semanas.

## Separação dos dados

Os módulos utilizam bases de dados IndexedDB distintas:
- Centro Físico: `feliAcademyDB`.
- Aulas ao Domicílio: `felyDomicilioDB`.

Os registos de alunos, professores, pagamentos, aulas, deslocações e relatórios não são partilhados entre módulos.

## Publicação no GitHub Pages

1. Abra **Settings → Pages**.
2. Em **Build and deployment**, seleccione **Deploy from a branch**.
3. Escolha a branch **main** e a pasta **/(root)**.
4. Guarde e aguarde a publicação.

## Limites importantes

- Os dados ficam no navegador e dispositivo em que são registados.
- Não existe sincronização automática entre telemóveis.
- As cópias JSON permitem transferir dados manualmente entre dispositivos.
- Ainda não há autenticação, perfis individuais ou permissões de administrador/secretária.
- Faça backups regulares e proteja o acesso ao dispositivo. Evite guardar dados sensíveis desnecessários de menores.
