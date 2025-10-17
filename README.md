# Aurora Duo – MVP de App SaaS Mobile para Casais

## Visão Geral
Aurora Duo é um aplicativo mobile SaaS focado em fortalecer a conexão emocional entre casais por meio de interações rápidas, recompensadoras e altamente engajantes. O MVP propõe uma experiência premium com estética minimalista inspirada no ecossistema Apple, privilegiando animações suaves, tipografia elegante e microinterações dopaminérgicas.

## Público-Alvo
- Casais entre 24 e 38 anos, digitais, com alta penetração de iOS/Android flagship.
- Interessados em tecnologia, bem-estar emocional e experiências premium.
- Disponíveis para assinatura mensal em troca de acompanhamento relacional contínuo.

## Proposta de Valor
- Elevar a percepção de proximidade diária mesmo em rotinas corridas.
- Transformar pequenos gestos de carinho em uma trilha gamificada com recompensas visuais instantâneas.
- Fornecer insights acionáveis, personalizados por IA, para conversas e atividades compartilhadas.

## Funcionalidades MVP (1–3 principais)
1. **Pulse Cards** – Cartas diárias com perguntas profundas ou desafios rápidos. Swipe horizontal revela cartas “Luz” (leve) e “Profunda” (reflexiva). Microanimações com feedback háptico e partículas luminosas ao completar.
2. **Mood Sync** – Check-in emocional sincronizado em tempo real. Ambos selecionam humor com controles radiais cromados; ao coincidir ou contrastar, a tela gera uma animação generativa que sugere atividades específicas.
3. **Recompensas Aurora** – Barra de progresso compartilhada que carrega com interações concluídas. Ao atingir marcos, desbloqueia wallpapers exclusivos, stickers e cupons de experiências parceiras.

## Fluxo de Onboarding
1. Convite via link seguro enviado por quem cria a conta.
2. Escolha de avatar minimalista e configuração de preferências de notificação.
3. Tutorial rápido com cards de 3 passos destacando microinterações e o ritmo diário sugerido (5 minutos).

## Estratégias Dopaminérgicas
- Feedback instantâneo com microvibração e brilho progressivo nos cards.
- “Aurora Bloom”: animação de aurora boreal pulsando em tela cheia para marcos emocionais (ex. completar 7 dias consecutivos).
- Streak semanal visualmente representada por um anel luminoso que se completa em 360°.

## UI/UX e Diretrizes de Design
- **Estilo visual**: gradientes suaves (Midnight Blue → Magenta Aurora), vidro fosco, sombras sutis.
- **Tipografia**: SF Pro / Inter com hierarquia clara e tracking ampliado em títulos.
- **Componentes-chave**: botões “pill” translúcidos, cards com cantos 24px, ícones outline com brilho interno.
- **Acessibilidade**: contraste mínimo 4.5:1, suporte a VoiceOver/TalkBack, gestos alternativos aos swipes.

## Arquitetura Técnica (Escalabilidade)
- **Frontend Mobile**: Flutter (codebase única iOS/Android) com arquitetura limpa (MVVM + Riverpod) e animações via Impeller.
- **Backend SaaS**: microserviços em Node.js (NestJS) sobre Kubernetes (GKE). Autenticação com Firebase Auth + Firestore para sincronização em tempo real dos Mood Sync.
- **IA e Recomendação**: serviço dedicado em Python (FastAPI) consumindo modelos de linguagem para sugerir prompts personalizados, escalado horizontalmente via autoscaling.
- **Infraestrutura**: Cloud Run para serviços stateless, Pub/Sub para eventos (conquista desbloqueada, novos cards), CDN (CloudFront) para assets premium.
- **Observabilidade**: Grafana + Prometheus, tracing com OpenTelemetry.

## Monetização e Crescimento
- Assinatura mensal com 7 dias grátis e planos Duo/Family.
- Loja in-app de conteúdos premium (packs de cartas temáticas, experiências co-branded).
- Programa de indicações com créditos convertidos em meses extras.
- Parcerias com terapeutas de casal e marcas de lifestyle para benefícios exclusivos.

## Roadmap Pós-MVP
1. **Q2** – Video check-ins assíncronos com resumos automáticos por IA.
2. **Q3** – Integração com calendários pessoais para sugerir microencontros.
3. **Q4** – Marketplace de especialistas (coaches, terapeutas) integrado ao app.

## Métricas-Chave
- Taxa de conclusão diária das Pulse Cards (>55%).
- Retenção semanal (W1-4) e manutenção de streaks.
- Conversão trial → assinatura paga (>25%).
- Engajamento em recompensas (redeem rate >40%).

## Diferenciais Competitivos
- Experiência sensorial premium com estética Apple-like.
- Foco em micromomentos diários, reduzindo fricção de uso.
- Personalização contínua via IA com contexto emocional do casal.

## Próximos Passos
- Validar protótipos de alta fidelidade com 10 casais early adopters.
- Configurar pipeline CI/CD (Flutter + Firebase) para releases quinzenais.
- Mapear parceiros para catálogo inicial de recompensas Aurora.

## Como visualizar um preview do app
Como ainda estamos na fase conceitual, não existe um aplicativo binário pronto para instalar. Há duas formas rápidas de gerar um preview tangível:

1. **Protótipo em Figma (recomendado para validar UX)**
   - Importe os mockups do Aurora Duo para um arquivo Figma.
   - Conecte as telas usando as interações descritas na seção de funcionalidades (swipe, check-in radial, barra de progresso).
   - Ative o "Prototype" e use o Figma Mirror (iOS/Android) para testar no celular em tempo real.

2. **Protótipo clicável em Flutter (MVP técnico)**
   - Instale o [Flutter SDK](https://docs.flutter.dev/get-started/install) e execute `flutter doctor` para validar o ambiente.
   - Use `flutter create aurora_duo_preview` para gerar um projeto base e substitua os widgets padrão pelos fluxos principais descritos neste README.
   - Rode `flutter run` em um emulador ou dispositivo físico para experimentar animações básicas e validar o conceito.

Para uma demonstração rápida para stakeholders, priorize o protótipo Figma. Quando o time de engenharia iniciar o desenvolvimento, o protótipo Flutter servirá como base para implementar as animações, estados e integrações SaaS descritas acima.
