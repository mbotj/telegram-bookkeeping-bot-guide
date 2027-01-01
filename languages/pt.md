# Telegram Bot de contabilidade · Guia de utilização

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · **Português** · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Registre a renda e as despesas do grupo por nome. Veja os registros e gerencie permissões e configurações de bot em um painel dedicado.

[Página do produto](https://krgbot.com/intl/pt/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_pt) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos os bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/pt.md)

## Funcionalidades

- Registre receitas, despesas, nomes e notas. Calcule os valores antes de gravar, se necessário.
- Veja todas as entradas, os últimos 1 a 7 dias ou registros de um nome específico.
- Desfazer a última entrada ou limpar um livro de grupo selecionado. Visualize e confirme as ações da web primeiro.
- Atribua operadores e controle o acesso e as permissões do livro-razão por grupo.
- Edite o nome e os comandos do bot. O bot e o site compartilham um livro-razão.

## Guia de utilização

### 1. Operações diárias

Adicione o bot com permissão de enviar. O proprietário inicia com 开始记账; outros operadores precisam de autorização. +100#货款 regista receita, -50#运费 despesa e +1000 张三 um nome. +89\*6.3#货款 calcula e regista; 2+5\*3 só calcula. Confira valor, nota e total devolvidos.

### 2. Mensagens e definições

查账 mostra tudo, 查账3 os últimos três dias, 查账/张三 procura nomes ou notas; aceita 1–7 dias. Se alterar comandos, use os guardados. /start e /help aparecem no menu se válidos; comandos chineses não levam barra adicional. Preencher no web prepara o comando sem executar.

### 3. Verificação e permissões

Selecione grupo ou introduza ID verificado, preencha sentido, valor, nota e multiplicador opcional, pré-visualize o comando original e confirme. Resultados web ficam no painel sem mensagens extra ao grupo. 撤回 remove o último lançamento; 清账 limpa o grupo escolhido. Operadores de grupo não podem limpar nem gerir permissões. Entregue chaves individuais só a autorizados; chaves revogadas deixam de funcionar. Em fila não significa concluído.

## Perguntas frequentes

### Os comandos da web enviam mensagens para o grupo?

Os resultados aparecem apenas no painel. Nenhuma mensagem extra é enviada para o grupo.

### Por que o livro-razão do grupo está faltando?

Adicione o bot ao grupo. O proprietário ou um operador autorizado deve iniciar a gravação de entradas. Em seguida, recarregue a lista de grupos.

### Os operadores de grupo podem gerenciar todos os grupos?

Eles só podem acessar grupos atribuídos. Eles não podem limpar contas, alterar configurações globais ou gerenciar permissões.

### Os dados são compartilhados com o bot all-in-one?

Não. Cada bot de contabilidade tem seu próprio livro-razão e permissões.
