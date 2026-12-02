# Segundo Cérebro: manual de instalação e uso

Um método diário para centralizar tarefas e pendências, organizar tudo pelo PARA (Projetos, Áreas, Recursos, Arquivo) e fechar o dia com um debriefing.

O pacote é composto por três partes:

| Parte | Arquivo | Papel |
|---|---|---|
| Motor | `skill/SKILL.md` | O método e os passos. Igual para todos. |
| Config | `config/config.md` | Seus dados: quem você é, áreas, rotinas, IDs, ferramentas. Só seu. |
| Manual | `README.md` | Este documento. |

O produto não guarda nenhum dado seu. Tudo roda no seu assistente (Claude), nas suas ferramentas conectadas.

---

## 1. O que você precisa

- Um assistente que aceite skills e conectores (Claude).
- Um lugar para tarefas e conhecimento. A versão atual usa **Notion** como referência.
- Opcional: agenda (Google Calendar ou Outlook) e e-mail (Gmail ou Outlook), em modo de leitura.

## 2. Instalação (10 a 30 minutos)

1. **Conecte as ferramentas** no seu assistente: Notion e, se quiser, agenda e e-mail.
2. **Instale a skill**: carregue `skill/SKILL.md` como uma skill chamada `second-brain`.
3. **Crie sua config**: copie `config/config.template.md` para `config/config.md`. Há duas formas de preencher:
   - Manual: edite o arquivo.
   - Guiada (recomendada): peça "faça o onboarding do segundo cérebro". A skill entrevista você e monta a config.
4. **Crie os bancos no Notion**: Tarefas, Projetos e Recursos, com os campos da seção 5. Se você pedir, a skill propõe a criação e só cria depois do seu ok.
5. **Crie a view Inbox** no banco Tarefas: filtro "Projeto vazio e Área de vida vazia".
6. **Crie a página Hoje** com a view de tarefas do dia, as atrasadas, o Inbox e um bloco de debriefing.
7. **Teste**: diga "plano do dia" e depois "debriefing". Se os dois funcionarem, a instalação está pronta.

## 3. O método em 5 minutos

### PARA

- **Projeto**: resultado com **critério de fim** e próxima ação. Você se comprometeu a fazer agora. Ex.: "Publicar a POC no portfólio".
- **Área**: responsabilidade contínua, sem fim, com padrão a manter. Ex.: Finanças, Fé, um produto em operação.
- **Recurso**: consulta. Não pede ação agora. Ex.: notas de estudo, referências.
- **Arquivo**: o que ficou inativo ou concluído. Nunca se apaga, só se arquiva.
- **Algum dia / talvez**: ideias sem compromisso. Ficam guardadas sem poluir os projetos.

### Duas coisas diferentes

- **Entidade**: onde o trabalho acontece (empresa, cliente).
- **Área de vida**: a que parte da sua vida o item pertence.

Uma tarefa tem as duas. Exemplo: entidade "Empresa A", área de vida "Carreira".

### Teste do Projeto

Pergunte: **"Eu me comprometi a fazer isso agora? Sei dizer quando termina?"** Se não, não é Projeto.

### O ciclo

1. **Captura**: tudo que surge vai para o Inbox, sem classificar.
2. **Plano do dia**: de manhã, agenda, Top 3, rotinas e atrasadas.
3. **Debriefing**: no fim do dia, o que foi feito, o que ficou, classificar o Inbox, Top 3 de amanhã.
4. **Revisão semanal**: projetos parados, planejados prontos para começar, áreas sem uso.

## 4. Uso diário

Frases que a skill entende:

| Você diz | Acontece |
|---|---|
| "plano do dia" | agenda, Top 3, rotinas e atrasadas, em uma tela curta |
| "anota: ligar para o banco" | cria a tarefa no Inbox, sem classificar |
| "classifica meu inbox" | propõe Projeto, Área, Recurso ou Arquivo, com o motivo, e aplica o que você confirmar |
| "debriefing" | feito, ficou, Inbox, Top 3 de amanhã e no máximo 2 perguntas de aprendizado |
| "revisão semanal" | projetos sem avanço, planejados prontos, áreas vazias |

Dicas:
- Defina o **Top 3** no debriefing. De manhã, você só confirma.
- Se um projeto não tem critério de fim, escreva um antes de ativá-lo. Isso evita projeto infinito.
- Rotinas fixas entram no plano do dia sozinhas, a partir da config.

## 5. Esquema dos bancos

**Tarefas**: Nome, Status (A fazer, Fazendo, Esperando, Feito), Prazo, Entidade (opcional), Área de vida (opcional), Projeto (relação), Horas (opcional), Notas.

**Projetos**: Nome, Tipo (Projeto ou Área), Status (Planejado, Ativo, Pausado, Concluído, Arquivado), Critério de fim, Entidade, Área de vida, Tarefas (relação).

**Recursos**: Nome, Status (Ativo, Arquivado), Tags, Área de vida, Projeto (relação), Link, Notas.

Se o seu Notion já tem bancos parecidos, não precisa recriar: informe na config qual propriedade corresponde a qual campo (veja o exemplo em `config.rodrigo.md`, seção "notion").

## 6. Perfil que aprende

O arquivo de config tem a seção `perfil_vivo`. No debriefing, a skill pode fazer até duas perguntas para melhorar o sistema.

Regras:
- Só entra no perfil o que você **disse ou confirmou**.
- Nada é deduzido ou inferido.
- Você pode pedir para ver, corrigir ou apagar qualquer linha.

## 7. Segurança e privacidade

- Nada é enviado a terceiros pelo pacote. Os dados ficam no seu assistente e nas suas ferramentas.
- **Leitura por padrão** em e-mail e agenda. Envio de e-mail, aceite de convite e exclusão só com seu ok.
- Use `somente_leitura` e `nao_tocar` na config para proteger áreas (por exemplo, o workspace do seu empregador ou finanças pessoais).
- Não publique o seu `config.md`. Ele tem seus dados. Só `config.template.md` é compartilhável.
- Nunca guarde senhas, números de cartão ou documentos na config.

## 8. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| A skill pede onboarding de novo | config ausente ou campo obrigatório vazio | complete nome, idioma, fuso e áreas de vida |
| Não encontra o banco Tarefas | ID errado na config | recoloque o `collection://` do banco |
| Cria tarefa sem Área | é o comportamento do Inbox | classifique no debriefing |
| Plano do dia vem sem agenda | agenda não conectada | conecte o Google Calendar ou Outlook |
| Projetos demais na lista | itens que são Áreas marcados como Projeto | mude o Tipo para Área ou use Algum dia / talvez |

## 9. Evolução

Esta é a versão 0.1, em teste de uso pessoal. Próximos passos previstos:
- Conferir, depois de 2 a 4 semanas de uso, quais campos e perguntas realmente são usados.
- Adicionar adaptadores para outras ferramentas de tarefas.
- Empacotar para distribuição, com onboarding guiado.

Versão do documento: 0.1 (2026-11-04)
