# O poder do REA AI

> **Visão do projeto — em desenvolvimento.** As capacidades descritas aqui são o que queremos construir. A disponibilidade e o funcionamento de cada ferramenta serão documentados conforme forem implementados e testados.

O REA AI quer ajudar agentes de inteligência artificial a entender como programas funcionam por dentro. Você faz uma pergunta sobre um aplicativo ou arquivo; o agente escolhe ferramentas de análise, reúne evidências e explica o que descobriu.

## Um agente, várias formas de investigar

A proposta é conectar o agente às ferramentas de engenharia reversa por meio do sistema do REA — incluindo MCP e CLI. Assim, uma investigação poderá combinar diferentes perspectivas:

- **Análise estática:** examinar arquivos, funções, strings, imports, referências e código descompilado.
- **Depuração e instrumentação:** observar processos em execução, módulos, memória e comportamento, quando a ferramenta e a autorização permitirem.
- **Análise de rede:** estudar capturas de tráfego e, quando configurado, investigar comunicações ao vivo.

O escopo planejado inclui Ghidra, IDA Pro, Radare2, x64dbg, Binary Ninja, Frida, OllyDbg, JADX, Immunity Debugger e Wireshark/TShark. Cada integração terá seus próprios requisitos, plataformas, licenças e limites documentados.

## Da pergunta às evidências

Uma investigação poderá seguir este caminho:

1. O usuário pede para entender um comportamento ou recurso.
2. O agente identifica o tipo de alvo e seleciona uma ferramenta compatível.
3. O REA AI executa as operações autorizadas e coleta resultados.
4. O agente relaciona as evidências, aponta incertezas e apresenta uma explicação.
5. Se solicitado, o agente usa esse entendimento para orientar uma implementação ou uma nova análise.

A meta é que as respostas mostrem de onde vieram as conclusões, em vez de apenas apresentar palpites.

## Segurança e transparência

Ações que iniciem ou alterem processos precisam de autorização explícita. Ferramentas comerciais usam instalações licenciadas pelo próprio usuário. Recursos opcionais, como descompiladores e pontes de automação, só serão anunciados quando estiverem disponíveis e confirmados.

A documentação distinguirá uma ferramenta detectada, uma integração implementada, testes simulados e uma operação validada na ferramenta real.

## A base continua sendo o REA

O REA AI será construído sobre o sistema completo do [REA original](https://github.com/morluto/rea), preservando sua integração com agentes, funcionalidades, testes, documentação, licenças e créditos. As adaptações serão acrescentadas e verificadas em etapas.

**O objetivo:** permitir que o agente passe da pergunta “o que este programa faz?” a uma explicação sustentada por evidências e, quando você pedir, ajude a construir algo inspirado no que descobriu.
## Explore o poder do REA AI

[Abra a experiência visual interativa](https://rea-ai-showcase.kathiuscia.chatgpt.site) para explorar a visão do projeto, ver uma demonstração ilustrativa do fluxo de investigação e conhecer as integrações planejadas.

> A página apresenta efeitos visuais e interações de demonstração. Ela não significa que as integrações ou capacidades exibidas já estejam implementadas.
