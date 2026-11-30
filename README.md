# SPX AutoMessage — Android project (prototype 0.1.0)

Projeto Android nativo em Kotlin, com interface escura e processamento local. A captura é iniciada somente pelo toque do usuário na bolinha. A primeira tentativa lê a árvore de acessibilidade; se não encontrar telefone, tenta OCR local usando o modelo Latin do ML Kit. O app não automatiza cliques no Shopee Xpress nem envia mensagens sem confirmação.

## Estado deste pacote

Este é um **protótipo de arquitetura/código-fonte**, ainda não é um APK pronto para instalação. A próxima etapa é completar a tela popup que recebe `PHONE_RESULT`, incluir seleção de ocorrência, gerar a mensagem e abrir o WhatsApp via intent, além de testar a captura em aparelho real. O histórico SQLite também precisa ser integrado.

## Build em nuvem

O workflow em `.github/workflows/android.yml` compila o APK quando o projeto é enviado a um repositório GitHub. É necessário configurar o repositório e executar a action.

## Permissões

O Android exige autorização explícita para sobreposição e serviço de acessibilidade. O usuário deve ativar manualmente essas permissões nas configurações do aparelho. A leitura da tela deve ser explicada ao usuário e limitada à ação iniciada por ele.

## Recursos já incluídos no protótipo

- Bolinha flutuante acionada manualmente.
- Tentativa de localizar o número no texto acessível e fallback OCR local.
- Popup com quatro motivos: cliente ausente, chuva, endereço não localizado e alto volume/falta de tempo.
- Abertura do WhatsApp com texto preenchido; o entregador revisa e envia.
- Registro local SQLite de telefone, motivo e horário.

**Importante:** este pacote ainda precisa de revisão de compilação e testes em Android real. O fallback OCR usa captura de tela fornecida pelo serviço de acessibilidade do Android (Android 11 ou superior). O comportamento de leitura depende da estrutura que o Shopee Xpress expõe ao serviço.
