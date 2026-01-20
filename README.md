# Guia Completo do Gerenciador de Backup

Bem-vindo ao Gerenciador de Backup! Este sistema foi desenvolvido para garantir a segurança total dos seus atendimentos, permitindo que você faça backup e restaure conversas de forma simples e eficiente.

## Primeiros Passos: Configuração Inicial

Ao abrir o aplicativo pela primeira vez, você será direcionado automaticamente para a tela de Configurações. Siga os passos abaixo para configurar o sistema:

### 1. Conexão com a Instância

- **Link da Instância**: Insira o endereço da sua plataforma (ex: fastcorte.atenderbem.com)
- **API Key Global**: Cole a chave de API fornecida pela sua plataforma

### 2. Dados de Contato

Cadastre seu e-mail e telefone para identificação e contato

### 3. Tipo de Armazenamento

Escolha como os backups serão salvos:

- **SQLite (Banco de Dados)**: Recomendado para consultas rápidas e grande volume de dados
- **JSON**: Formato de arquivo texto, mais portável

### 4. Pasta de Download

- Clique em "Escolher" e selecione a pasta no seu computador onde os backups serão armazenados
- Exemplo: `C:\Users\SeuNome\Desktop\Backups`

### 5. Agendamento Automático (Opcional)

Configure backups automáticos:

- Marque os dias da semana desejados (segunda a domingo)
- Defina o horário para cada dia (formato 00:00)
- Os backups serão executados automaticamente nos horários programados

> **Importante**: Após configurar, clique em "Salvar" para aplicar as configurações.

---

## Como Fazer Backup dos Seus Atendimentos

### Opção 1: Backup Completo (Botão Laranja)

O Backup Completo é ideal para a primeira vez que você usa o sistema ou quando precisa de todo o histórico.

**O que faz:**

- Baixa TODOS os atendimentos históricos da sua instância
- Busca desde o chat mais antigo até os mais recentes
- É um backup mais demorado devido ao volume de dados

> **Atenção**: NÃO desligue o computador durante a execução. O processo pode levar de minutos a horas, dependendo da quantidade de atendimentos. Aguarde até que o sistema confirme a conclusão.

### Opção 2: Backup por Período (Botão Roxo)

O Backup por Período permite selecionar um intervalo específico de datas.

**Como usar:**

1. Clique em "Backup por Período"
2. Defina a Data Inicial (dd/mm/aaaa)
3. Defina a Data Final (dd/mm/aaaa)
4. Clique em "Iniciar Backup"

**Informações Importantes:**

- O backup incluirá todos os atendimentos finalizados no período selecionado
- Período recomendado: até 90 dias para otimizar o processo
- Período mínimo: 1 dia
- O processo pode levar alguns minutos dependendo da quantidade de conversas
- NÃO desligue o computador durante a execução

---

## Painel de Gerenciamento

Após realizar backups, você terá acesso ao painel principal com as seguintes informações:

### Estatísticas

- **Total de Downloads**: Quantidade total de conversas baixadas (ex: 464)
- **Resultados Encontrados**: Conversas encontradas na busca atual
- **Página Atual**: Navegação entre páginas de resultados (ex: 1/47)
- **Último Backup**: Data e hora do último backup realizado (ex: 26/12/2025)

### Filtros de Busca

Localize conversas específicas usando os filtros:

- **Fonte de Dados**: Escolha entre SQLite (Banco de Dados) ou outras fontes
- **Buscar Chat**: Digite ID do atendimento, nome do cliente ou número de telefone
- **Data Inicial e Data Final**: Filtre por período específico

### Lista de Conversas

Cada linha mostra:

- **Checkbox**: Para selecionar conversas para restauração
- **ID**: Número de identificação do atendimento
- **Cliente**: Nome do cliente
- **Número**: Telefone do cliente
- **Início**: Data/hora de início do atendimento
- **Fim**: Data/hora de finalização do atendimento
- **Ação**: Botão "Ver" para visualizar o conteúdo completo

---

## Como Restaurar Conversas

A restauração permite enviar conversas do seu computador de volta para a plataforma online.

### Passo a Passo:

#### 1. Localize a conversa

- Use os filtros de busca (ID, nome ou número)
- Navegue pela lista de backups

#### 2. Visualize o conteúdo (Opcional mas recomendado)

- Clique no botão "Ver"
- Leia todo o conteúdo da conversa armazenada localmente
- Confirme se é a conversa correta antes de restaurar

#### 3. Selecione as conversas

- Marque o checkbox ao lado das conversas desejadas
- Você pode selecionar múltiplas conversas de uma vez

#### 4. Execute a restauração

- Clique no botão "Restaurar Selecionados" (roxo, no topo)
- Aguarde a confirmação de sucesso

#### 5. Verifique na plataforma

- Acesse Relatórios > Histórico de Chats na plataforma online
- Localize a conversa restaurada

---

## Comportamento Importante da Restauração

### Geração de Novo ID

Quando você restaura uma conversa, é importante entender o seguinte:

- A plataforma gera um NOVO ID de atendimento
- O novo ID será o último ID existente + 1

| Situação | Valor |
|----------|-------|
| Chat original tinha ID | 11969 |
| Último chat na plataforma é ID | 15000 |
| Chat restaurado receberá ID | 15001 |

### Conteúdo Preservado

Apesar do novo ID, TODO o conteúdo é preservado exatamente:

- ✓ Todas as mensagens trocadas
- ✓ Data e hora originais
- ✓ Nome e número do cliente
- ✓ Status de encerramento
- ✓ Histórico completo da conversa

> **Exemplo**: Se a conversa tinha a mensagem "Oi" e foi encerrada normalmente, ao restaurar, você verá exatamente isso na plataforma, apenas com um ID diferente.

---

## Dicas e Boas Práticas

### Para Backups:

- ✓ Faça o primeiro backup completo assim que configurar o sistema
- ✓ Configure agendamentos automáticos semanais ou mensais
- ✓ Use backup por período para backups pontuais ou complementares
- ✓ Mantenha o computador ligado e conectado durante o processo
- ✓ Verifique se há espaço suficiente na pasta de download

### Para Restauração:

- ✓ Sempre visualize a conversa antes de restaurar
- ✓ Verifique se a conversa não existe mais na plataforma online antes de restaurar
- ✓ Anote os IDs originais se precisar fazer referência cruzada
- ✓ Restaure em lotes pequenos para facilitar o controle

### Organização:

- ✓ Crie uma estrutura de pastas por mês ou período
- ✓ Mantenha registro dos backups realizados
- ✓ Faça backups regulares para não perder dados importantes

---

## Precisa de Ajuda?

Se tiver dúvidas ou encontrar alguma dificuldade, nossa equipe de suporte está pronta para ajudar!

Entre em contato:

- E-mail de suporte
- Chat online
- Telefone de atendimento

---

## Resumo Rápido

| Função | O que faz | Quando usar |
|--------|-----------|-------------|
| Backup Completo | Baixa todo o histórico | Primeira vez ou backup total |
| Backup por Período | Baixa intervalo específico | Backups pontuais ou complementares |
| Restaurar | Envia conversas de volta | Recuperar atendimentos perdidos |
| Visualizar | Mostra conteúdo localmente | Conferir antes de restaurar |

---

**Seus dados estão seguros!** O Gerenciador de Backup garante que você nunca perca o histórico dos seus atendimentos.