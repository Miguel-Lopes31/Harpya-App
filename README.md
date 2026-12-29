# Harpya

Aplicativo Android **offline-first** para construção e manutenção de hábitos, com progressão gamificada, foco em privacidade e sincronização em nuvem.

> **Licença:** Software proprietário (código fechado)  
> **Status:** Beta fechado (Android)  
> **Download:** [Baixar última versão na aba Releases](./releases/latest)

---

## Sobre este repositório

O **Harpya não é um projeto de código aberto**. O código-fonte do aplicativo mobile e do painel administrativo é mantido em repositórios privados.

Este repositório público existe exclusivamente para:
- distribuir versões oficiais compiladas (`.apk`) via **GitHub Releases**;
- apresentar o projeto e suas atualizações;
- receber relatos de problemas e sugestões via **Issues**;
- hospedar, em breve, o site oficial do aplicativo.

---

## Sobre o aplicativo

O Harpya foi desenhado para ajudar você a manter consistência diária sem depender de conexão para usar e sem expor sua rotina pessoal. Todo o histórico — check-ins, ofensivas, agendas flexíveis e registros sensíveis — roda localmente no aparelho em SQLite, sincronizando apenas o necessário com a nuvem quando há internet.

### Principais recursos

- **Rotina flexível e dias de descanso:** hábitos diários, em dias específicos da semana ou metas semanais, com descanso planejado sem punir sua ofensiva.
- **Evolução da Ayra:** mascote que evolui em 5 estágios conforme seu XP acumulado (*Ovo → Filhote → Voadora → Caçadora → Rainha do Dossel*), personalizável com penas, acessórios, molduras e títulos desbloqueáveis com **Âmbar**.
- **Âncora SOS:** espaço reservado para lidar com impulsos por meio de respiração guiada e registro de gatilhos, isolado do restante da interface.
- **Ranking e desafios:** tabela semanal e geral com proteção anti-farm, desafios mensais, insígnias e revisão semanal de consistência.
- **Integração nativa no Android:** sincronização opcional com o calendário do aparelho, lembretes locais e bloqueio de acesso ao app.
- **Atualizações e suporte no app:** aviso nativo de novas versões, códigos de resgate, eventos temporários e envio de feedback direto pelas configurações.

---

## Privacidade por arquitetura

Registros pessoais de hábitos e da **Âncora SOS** não aparecem em rankings públicos nem são compartilhados com terceiros. Na camada de nuvem, os dados privados de rotina e progresso permanecem restritos exclusivamente ao titular da conta — sem acesso nem mesmo por contas administrativas.

---

## Capturas de tela

> Em atualização junto ao polimento visual da v1.0.

| Hoje | Jornada | Ranking | Perfil |
| :---: | :---: | :---: | :---: |
| *(em breve)* | *(em breve)* | *(em breve)* | *(em breve)* |

---

## Como instalar (Android)

1. Acesse a [última release oficial](./releases/latest) e baixe o arquivo `harpya-vX.Y.Z.apk`.
2. Abra o arquivo no celular e autorize a instalação de fontes desconhecidas para o navegador ou gerenciador de arquivos.
3. Faça login com sua conta Google para ativar o backup em nuvem e o ranking.

---

## Stack (visão geral)

- **Mobile (Android):** React Native, Expo, TypeScript e SQLite local (Drizzle ORM), com testes automatizados e fluxos E2E.
- **Backend & Nuvem:** Firebase Authentication (Google Sign-In) e Cloud Firestore com validação estrita por Security Rules.
- **Operação:** painel administrativo web interno para gestão de releases, configuração remota, moderação e auditoria.

---

## Feedback e suporte

Encontrou algum bug ou tem uma ideia de melhoria? Envie diretamente pelo aplicativo em **Configurações → Reportar problema / Sugerir ideia** ou abra uma [Issue](./issues) neste repositório.

---

## Propriedade intelectual e licença

Copyright © 2026 Harpya. **Todos os direitos reservados.**

Este é um software proprietário de código fechado. Não é permitida a cópia, modificação, engenharia reversa, redistribuição do APK fora dos canais oficiais ou uso comercial da marca, dos assets visuais ou de qualquer parte do aplicativo sem autorização prévia por escrito.