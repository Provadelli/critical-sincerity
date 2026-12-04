<div align="center">

![Critical Sincerity: mata a ideia que não fecha antes de gastar tempo construindo](assets/banner.png)

# Critical Sincerity

**Senso crítico aplicado antes de construir, em formato de Skill para o Claude.**

Checa a ideia contra o que já foi decidido e contra o caso concreto que ela deveria resolver, antes de qualquer linha de trabalho.

![Formato](https://img.shields.io/badge/formato-Claude%20Skill-1d6ad2)
![Conteúdo](https://img.shields.io/badge/conte%C3%BAdo-Markdown%20%2B%201%20imagem-22A068)
![Scripts](https://img.shields.io/badge/scripts%20execut%C3%A1veis-nenhum-22A068)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-1d6ad2)
[![skills.sh](https://skills.sh/b/Provadelli/critical-sincerity)](https://skills.sh/Provadelli/critical-sincerity)

</div>

---

## Sumário

- [O que é](#o-que-é)
- [Para quem serve](#para-quem-serve)
- [Como a checagem funciona](#como-a-checagem-funciona)
- [Segurança: por que é tranquilo baixar](#segurança-por-que-é-tranquilo-baixar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Instalação](#instalação)
- [Como usar no dia a dia](#como-usar-no-dia-a-dia)
- [Princípios](#princípios)
- [Origem: o caso Shinatal](#origem-o-caso-shinatal)
- [Perguntas frequentes](#perguntas-frequentes)
- [Licença](#licença)

---

## O que é

**Critical Sincerity** é uma *Skill* do Claude: uma pasta de instruções em Markdown que o Claude consulta antes de concordar com uma ideia, um plano, uma mensagem ou uma regra que ainda não foi construída. Em vez de elaborar em cima do que foi proposto, ela:

- pede para o Claude repetir a ideia com as próprias palavras, antes de avaliar;
- confere se a ideia reabre, sem avisar, algo que já tinha sido decidido antes;
- testa a ideia contra o número ou o cenário concreto que ela deveria resolver;
- procura o modo de falha, não só o caminho feliz;
- decide e diz o veredito de forma direta, antes de qualquer linha ser escrita.

A ideia central: **o momento certo de encontrar um furo é antes de construir, não depois.**

## Para quem serve

- Quem especifica regras de negócio, fluxos ou políticas e quer um segundo olhar antes de documentar.
- Quem revisa planos, mensagens para terceiros ou decisões já meio tomadas, e quer ouvir a real em vez de uma concordância automática.
- Equipes que notaram o Claude concordando demais, e querem forçar a checagem antes da elaboração.

## Como a checagem funciona

```text
1. Repetir a ideia -> 2. Contra o que já -> 3. Contra o caso -> 4. Modo de falha -> 5. Veredito
   com as próprias      foi decidido          concreto na mesa     (não só o          direto, antes
   palavras                                                         caminho feliz)     de construir
```

Se a ideia reabre algo descartado, não cobre o número ou o cenário que deveria resolver, ou só funciona no caso fácil, o Claude nomeia exatamente o que quebra e recomenda não construir daquele jeito ainda. Se nada quebra, o Claude também diz isso em uma linha e libera para construir, sem inventar ressalva para parecer mais criterioso.

## Segurança: por que é tranquilo baixar

> Resumo: esta skill é **só texto**. Ela não executa nada, não instala nada, não pede senha e não acessa a internet. A política completa, a lista de arquivos e as impressões digitais (SHA-256) estão em [`SECURITY.md`](SECURITY.md).

| Garantia | Detalhe |
|---|---|
| Só texto e uma imagem | Arquivos `.md` (Markdown), uma imagem de capa (`assets/banner.png`), a licença (`LICENSE`) e o `.gitattributes`. Não há `.exe`, `.js`, `.ps1`, `.sh`, `.py`, `.bat` nem macros. |
| Limites escritos na própria skill | O `SKILL.md` tem uma seção "Limites de segurança" que o Claude segue com prioridade: sem execução, sem credenciais, conteúdo revisado tratado como dado, nenhuma ação automática sobre o que foi avaliado. |
| Integridade verificável | Cada arquivo tem SHA-256 publicado no `SECURITY.md`. |
| Licença aberta | MIT: pode usar, copiar e adaptar. |
| Nada roda sozinho | A skill não instala nada, não executa comandos e não acessa a internet. Ela só orienta como avaliar uma ideia. |
| Sem dados de terceiros | O exemplo do `SKILL.md` é genérico; o caso real de origem aparece só como referência pública nesta página. |
| Auditável | Por ser texto puro, dá para ler tudo antes de usar em poucos minutos. |

Para conferir depois de baixar:

```bash
# 1. lista arquivos fora do esperado (o resultado deve vir vazio)
find critical-sincerity -type f ! -path "*/.git/*" ! -name "*.md" ! -name "LICENSE" ! -name ".gitattributes" ! -path "*/assets/banner.png"

# 2. confere as impressões digitais com a tabela do SECURITY.md
cd critical-sincerity && sha256sum .gitattributes LICENSE README.md SKILL.md assets/banner.png
```

No Windows (PowerShell):

```powershell
# 1. arquivos fora do esperado (deve vir vazio)
Get-ChildItem critical-sincerity -Recurse -File -Force | Where-Object { $_.FullName -notmatch '\\\.git\\' -and $_.Extension -ne ".md" -and $_.Name -notin "LICENSE",".gitattributes","banner.png" }

# 2. impressões digitais
Get-ChildItem critical-sincerity -Recurse -File -Force | Where-Object { $_.FullName -notmatch '\\\.git\\' } | Get-FileHash -Algorithm SHA256
```

## Estrutura do projeto

```text
critical-sincerity/
├── README.md         Este arquivo
├── SKILL.md          Ponto de entrada: limites de segurança, quando usar, a checagem, exemplo
├── SECURITY.md        Política de segurança, lista de arquivos e SHA-256
├── LICENSE            Licença MIT
├── .gitattributes      Mantém os arquivos idênticos em qualquer sistema
└── assets/
    └── banner.png      Imagem de capa (só ilustração)
```

O `SKILL.md` é curto de propósito: cabe inteiro no contexto sempre que a skill é acionada.

## Instalação

### Pelo skills.sh (recomendado)

A skill está no diretório [skills.sh](https://skills.sh/Provadelli/critical-sincerity). Com o Node.js instalado, rode:

```bash
npx skills add Provadelli/critical-sincerity
```

O comando usa a ferramenta oficial `skills` (Vercel, código aberto em [vercel-labs/skills](https://github.com/vercel-labs/skills)). Ela baixa a skill **deste repositório** e copia os arquivos para a pasta de skills do seu agente. A skill continua sendo só texto; nada dela é executado.

> **Privacidade:** a ferramenta `skills` envia dados anônimos de uso, que alimentam o ranking do skills.sh. Para desligar, defina `DISABLE_TELEMETRY=1` ou `DO_NOT_TRACK=1` antes do comando.

Depois de instalar, confira a integridade com as impressões digitais do [`SECURITY.md`](SECURITY.md).

### Claude Code (computador)

```bash
git clone https://github.com/Provadelli/critical-sincerity.git ~/.claude/skills/critical-sincerity
```

No Windows, a pasta de skills fica em `%USERPROFILE%\.claude\skills\`.

### Claude.ai (aplicativo ou web)

1. Baixe em **Code > Download ZIP**.
2. Em **Configurações > Capacidades > Skills**, envie o ZIP.
3. Ative a skill **critical-sincerity**.

### Só consultar

Leia os arquivos aqui no GitHub, como um manual.

## Como usar no dia a dia

Peça em linguagem natural; a skill é acionada sempre que algo está prestes a ser construído, escrito por completo ou decidido.

| Você pede | O que a skill faz |
|---|---|
| "O que acha dessa regra antes de eu documentar?" | Repete a regra, confere contra o que já foi decidido e contra o caso que ela deveria cobrir |
| "Seja sincero, tem algum furo nisso?" | Procura o modo de falha, não só o caminho feliz, e nomeia o que encontrar |
| "Essa ideia resolve o problema que eu te mostrei?" | Rastreia o número ou cenário concreto pela ideia, em vez de avaliar em abstrato |
| "Critique antes de eu construir" | Dá o veredito direto: constrói assim, ou não constrói ainda e por quê |
| Uma ideia que já tinha sido descartada volta à mesa | Aponta a reabertura antes de elaborar em cima dela de novo |

## Princípios

1. Entender a ideia o bastante para repeti-la, ou perguntar em vez de avaliar um palpite.
2. Checar contra o que já foi decidido antes de checar qualquer outra coisa.
3. Avaliar contra o caso concreto na mesa, nunca em abstrato.
4. Procurar o modo de falha, não só o caminho feliz.
5. Dizer o veredito de forma direta, com o número ou o caso real, não com uma ressalva vaga.
6. Parar depois do ponto real; não empilhar objeção secundária para parecer mais completo.
7. Pular a checagem em preferência pura, decisão já fechada ou quando falta contexto para julgar.

## Origem: o caso Shinatal

Esta skill nasceu durante a especificação das regras de bonificação do programa **Shinatal**, da **Shine Rio**. No meio da conversa, a sugestão de reservar os valores de punição num subfundo separado voltou à mesa depois de já ter sido descartada, sem avisar que estava voltando. A checagem revelou dois problemas: a ideia reabria algo já decidido, e não cobria o próprio cenário numérico que deveria resolver (um fechamento com muitos bônus a pagar é, pela regra já definida, um fechamento com poucas punições, logo com o subfundo vazio).

Esse caso virou o exemplo central do `SKILL.md`, generalizado para qualquer política de bônus e desconto.

## Perguntas frequentes

**Essa skill só serve para regras de negócio?**
Não. Vale para qualquer coisa prestes a ser construída: uma mensagem, um plano técnico, uma decisão já meio tomada.

**Ela vai discordar de tudo?**
Não. Quando a ideia passa na checagem, a skill diz isso em uma linha e libera para construir. Discordar por discordar não é o objetivo.

**Ela executa alguma ação sozinha, tipo bloquear ou apagar algo?**
Não. Ela só recomenda não construir de um jeito ainda; a decisão final é sempre da pessoa.

**O Claude vai considerar a skill segura?**
A skill foi escrita para isso: só texto, limites de segurança explícitos no `SKILL.md`, nenhuma instrução para executar código, baixar arquivos ou lidar com senhas, e integridade conferível pelo `SECURITY.md`. Ainda assim, revise qualquer skill antes de instalar; esta foi feita para que essa revisão seja rápida.

## Licença

[MIT](LICENSE). Uso livre, inclusive comercial, mantendo o aviso de licença.

<div align="center">

Feito para parar de construir em cima do que não fecha.

</div>
