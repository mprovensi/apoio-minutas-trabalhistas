# Apoio a minutas trabalhistas

Skill textual para organizar fontes, elaborar trechos e revisar minutas de sentenças trabalhistas na fase de conhecimento, com indicação do suporte das afirmações e das questões que dependem de decisão humana.

Desenvolvida por **Mateus Ricardo Provensi** como produto complementar de monografia de pós-graduação em Direito Material e Processual do Trabalho. É um protótipo acadêmico; não possui vínculo ou homologação institucional.

> **Versões:** a versão **`v1.0.0`** (referenciada na monografia) permanece preservada intacta na tag [`v1.0.0`](https://github.com/mprovensi/apoio-minutas-trabalhistas/tree/v1.0.0). A versão atual **`v1.1.0`** incorpora evoluções complementares documentadas em [CHANGELOG.md](CHANGELOG.md).

## O que é uma skill

Uma skill é um conjunto de instruções reutilizáveis que orienta um modelo de linguagem. Neste projeto, o arquivo principal é [SKILL.md](SKILL.md), acompanhado dos [critérios de revisão C01–C08](references/criterios.md). Não é um programa autônomo, uma integração com o PJe ou um modelo treinado.

## Funcionalidades

- Organizar pedidos, respostas e fontes de informação.
- Elaborar trechos com base em premissas jurídicas e probatórias fornecidas pelo responsável humano.
- Confrontar uma minuta com as fontes recebidas e apontar divergências, lacunas e referências pendentes.
- Separar o texto proposto das pendências e decisões ainda necessárias.

A skill não escolhe autonomamente o resultado do julgamento. Seu recorte é a sentença de conhecimento trabalhista, com exemplos relativos a jornada e horas extras.

## Instalação no Codex

Requisitos: Codex com suporte a skills locais e Git, caso use os comandos abaixo. Não há dependências de execução, chave de API própria ou servidor deste projeto.

Clone este repositório para a pasta de skills do Codex. Se você configurou `CODEX_HOME`, use a subpasta `skills` desse diretório em vez do caminho padrão. Antes de clonar, confira se já existe uma pasta com o mesmo nome e preserve eventuais alterações locais.

Windows, em PowerShell:

```powershell
git clone https://github.com/mprovensi/apoio-minutas-trabalhistas.git "$env:USERPROFILE/.codex/skills/apoio-minutas-trabalhistas"
```

macOS ou Linux:

```bash
git clone https://github.com/mprovensi/apoio-minutas-trabalhistas.git ~/.codex/skills/apoio-minutas-trabalhistas
```

Também é possível baixar o ZIP pelo botão **Code → Download ZIP**, extrair e colocar a pasta, com o nome `apoio-minutas-trabalhistas`, no diretório de skills. O arquivo deve ficar em `apoio-minutas-trabalhistas/SKILL.md`, e não dentro de outra pasta intermediária.

Abra uma nova sessão do Codex e invoque a skill no pedido:

```text
$apoio-minutas-trabalhistas

Revise apenas o tópico de horas extras da minuta abaixo, confrontando-o
com as fontes que forneço. Não altere o resultado do julgamento.
Apresente achados, suporte e pendências para revisão humana.
```

Em outros ambientes, forneça o conteúdo de `SKILL.md` e de `references/criterios.md` como instruções da tarefa. A forma de carregar arquivos depende do ambiente; este repositório não certifica compatibilidade com todas as plataformas.

## Instalação no Claude

### Claude.ai e aplicativo Claude

1. Baixe o [pacote da skill v1.0.0](https://github.com/mprovensi/apoio-minutas-trabalhistas/releases/download/v1.0.0/apoio-minutas-trabalhistas.zip). Use esse arquivo ZIP diretamente, sem extraí-lo.
2. Nas configurações do Claude, habilite **Code execution and file creation** ou **Create and edit files**, em **Settings → Capabilities**. Em contas institucionais, a disponibilidade também depende das configurações da organização.
3. Abra **Customize → Skills**, clique em **+ → Create skill → Upload a skill** e selecione o ZIP.
4. Confira se `apoio-minutas-trabalhistas` aparece na lista e habilite-a.
5. Inicie uma conversa e peça o uso da skill, por exemplo:

```text
Use a skill apoio-minutas-trabalhistas para revisar apenas o tópico
de horas extras abaixo. Confronte a minuta com as fontes fornecidas,
indique divergências e pendências e não altere o resultado do julgamento.
```

O Claude também pode selecionar a skill quando o pedido corresponder à descrição. O recurso depende de sua disponibilidade na conta; se a opção de upload não aparecer, confira as configurações e permissões. Consulte o [guia oficial de uso de skills no Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

O pacote contém uma pasta `apoio-minutas-trabalhistas/` com `SKILL.md`, `references/criterios.md` e `LICENSE`. Ele conserva as instruções da versão 1.0.0 e não inclui a pasta `.git`. Veja também as [orientações oficiais de estrutura e empacotamento](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

### Claude Code no terminal

Com o Claude Code e o Git instalados, clone para a pasta de skills pessoais. Se a pasta de destino já existir, preserve suas alterações antes de atualizar.

Windows, em PowerShell:

```powershell
git clone https://github.com/mprovensi/apoio-minutas-trabalhistas.git "$env:USERPROFILE/.claude/skills/apoio-minutas-trabalhistas"
```

macOS ou Linux:

```bash
git clone https://github.com/mprovensi/apoio-minutas-trabalhistas.git ~/.claude/skills/apoio-minutas-trabalhistas
```

Para restringir a instalação a um projeto, execute na raiz desse projeto:

```bash
git clone https://github.com/mprovensi/apoio-minutas-trabalhistas.git .claude/skills/apoio-minutas-trabalhistas
```

Abra uma nova sessão do Claude Code e invoque:

```text
/apoio-minutas-trabalhistas Revise o tópico abaixo com base nas fontes fornecidas, sem alterar o resultado do julgamento.
```

No Codex, a chamada usa `$apoio-minutas-trabalhistas`; no Claude Code, usa `/apoio-minutas-trabalhistas`. A instalação local no terminal é diferente do upload na conta Claude. Consulte a [documentação oficial de skills no Claude Code](https://code.claude.com/docs/en/skills).

Estas instruções foram conferidas na documentação oficial em **18/11/2026**. O pacote e seus arquivos foram verificados estruturalmente; não foi realizado teste funcional em uma conta Claude.

## Como preparar um pedido

1. Defina a operação: organizar fontes, elaborar um trecho ou revisar uma minuta.
2. Delimite o tópico, o rito e a fase, quando conhecidos.
3. Forneça as fontes com identificadores estáveis e trechos localizáveis.
4. Para fundamentos conclusivos, informe a valoração da prova e a solução jurídica adotadas pelo responsável humano.
5. Confira a resposta, as fontes citadas e as pendências antes de qualquer utilização.

Exemplo de organização:

```text
$apoio-minutas-trabalhistas

Organize as versões sobre jornada nas fontes P1, D1 e T1.
Distinga alegações das partes e conteúdo do depoimento.
Ainda não foi definida a valoração da prova: não conclua pela procedência
ou improcedência. Liste as questões que precisam de deliberação humana.

[Inserir aqui somente material cujo uso neste ambiente seja autorizado.]
```

Um pedido completo com dados fictícios está em [examples/caso-sintetico.md](examples/caso-sintetico.md). O exemplo ilustra o uso; não representa resultado de avaliação.

## Saída e conferência

Na elaboração, espere texto de apoio separado das fontes e pendências. Na revisão, espere achados relacionados aos critérios pertinentes, suporte disponível e correções ou decisões pendentes. Uma resposta sem achados diz respeito apenas ao material recebido.

Confira as afirmações relevantes nas fontes originais, a atualidade e pertinência das referências jurídicas e a coerência entre fundamentos e conclusão. A conferência realizada pelo modelo não comprova revisão humana.

## Limites e dados

O protótipo foi objeto de demonstração exploratória com quatro casos sintéticos, sem avaliação independente ou comparação controlada. Isso não comprova eficácia causal, desempenho em autos reais ou segurança contra todos os tipos de instrução maliciosa inserida em documentos.

As referências jurídicas dos critérios foram examinadas na pesquisa em **11/11/2026**. A publicação não representa nova conferência normativa. Reconﬁra a legislação, os atos e os precedentes antes de uso que exija atualidade jurídica.

Use apenas ambientes e dados autorizados conforme as regras aplicáveis à sua atividade. Não publique autos, dados pessoais, segredos de justiça ou informações internas em issues, pull requests ou exemplos. Para reproduzir um problema, use material sintético.

A skill não realiza protocolo, publicação de decisões, acesso ao PJe ou registro institucional de uso de IA. O uso do ambiente de IA continua sujeito às permissões e às regras da instituição responsável.

## Versão e relação com a monografia

A versão pública inicial é **v1.0.0**, correspondente à skill versão 1 examinada na demonstração acadêmica. `SKILL.md` e `references/criterios.md` foram copiados sem alteração de conteúdo. O README e o exemplo de uso foram preparados para a publicação e não constituem nova rodada de demonstração.

Título da monografia: *Inteligência artificial generativa na elaboração de minutas de sentenças trabalhistas: fundamentação individualizada e supervisão humana*. Este repositório distribui a skill; não inclui a monografia, suas anotações ou arquivos de trabalho. O apêndice da monografia conserva a versão de leitura do produto examinado. Para identificar a versão pública, prefira a tag **v1.0.0** e o respectivo commit.

## Contribuir e citar

Veja [CONTRIBUTING.md](CONTRIBUTING.md) para sugestões e correções e [SECURITY.md](SECURITY.md) para comunicação de vulnerabilidades. Metadados de citação estão em [CITATION.cff](CITATION.cff).

Sugestão de referência, adaptável às regras da instituição:

> PROVENSI, Mateus Ricardo. **Apoio a minutas trabalhistas**. Versão 1.0.0. 2026. Disponível em: https://github.com/mprovensi/apoio-minutas-trabalhistas/tree/v1.0.0. Acesso em: [data da consulta].

## Licença

Distribuído sob a [licença MIT](LICENSE). A licença permite uso, cópia e adaptação, preservado o aviso de direitos autorais e de licença. Não concede homologação institucional nem substitui as regras aplicáveis ao uso dos dados e dos sistemas.
