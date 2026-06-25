# Vlock — Vigilant Lock

> **Conceito:** App de segurança para iPhone (e Android) que torna o dispositivo inútil para ladrões, combinando detecção comportamental por software com um dispositivo BLE opcional (V-Key).

> **Domínio:** vlockapp.com (disponível)

---

## 1. O Problema

Em mercados como Brasil, Colômbia e África do Sul, o roubo de celulares vai além do furto simples:

- **Furto (pickpocket):** dispositivo é levado sem que a vítima perceba
- **Roubo com violência:** ladrões armados forçam a vítima a desbloquear o celular, desativar modo avião, e entregar o aparelho totalmente acessível
- **Consequências vão além do aparelho:** contas bancárias drenadas, roubo de identidade, engenharia social via WhatsApp/email
- **Brasil sozinho tem ~1 milhão de roubos de celular/ano**

### O que existe hoje (e por que não basta)

- **Emergency SOS (iOS):** liga para emergências e compartilha localização, mas é óbvio para o ladrão
- **Stolen Device Protection (iOS 17.3+):** exige biometria para ações sensíveis fora de locais familiares, adiciona delay para trocar senha do Apple ID — mas é um delay passivo, não uma defesa ativa
- **Lockdown Mode:** projetado para alvos de spyware estatal, não roubo físico
- **Nenhuma solução existente oferece:** PIN de coação, falso desbloqueio, lock automático por proximidade, ou dead man's switch

---

## 2. Restrições Técnicas do iOS (Realidade da Plataforma)

Um app de terceiros no iOS **não pode**:

| Ação | Possível? | Motivo |
|---|---|---|
| Travar a tela | ❌ | Reservado para MDM e o próprio iOS |
| Desabilitar botões físicos | ❌ | Nenhuma API disponível |
| Forçar app para primeiro plano | ❌ | Bloqueado desde iOS 10+ |
| Impedir fechamento do app | ❌ | Usuário sempre pode fechar |
| Bloquear acesso a Ajustes/Control Center | ❌ | Superfícies do sistema operacional |
| Monitorar sensores em background continuamente | ⚠️ | Limitado a ~30s ou Background App Refresh |

### O que É tecnicamente possível:

| Capacidade | Viabilidade | API |
|---|---|---|
| Detectar mudanças significativas de localização em background | Parcial | `CLLocationManager` (significant change) |
| Detectar desconexão WiFi | Limitada | `NWPathMonitor` (confiável apenas em foreground) |
| Enviar push notification em evento suspeito | Sim | APNs + servidor |
| Monitorar periféricos BLE em background | Sim | `CoreBluetooth` background mode |
| Detectar remoção de SIM / queda de celular | Sim | `CTTelephonyNetworkInfo` |

### Solução: MDM (Mobile Device Management)

Perfis MDM **podem** travar telas, desabilitar botões, forçar passcodes, e restringir acesso. A abordagem do Vlock é empacotar um perfil MDM em uma experiência consumer-friendly.

**Riscos do MDM:**
- Apple pode rejeitar um MDM consumer que dificulta intencionalmente a remoção do perfil
- Usuários precisam instalar um perfil de gerenciamento (barreira de confiança)
- Necessário revisão legal e certificações de segurança

---

## 3. Arquitetura de Duas Camadas

### Layer 1 — Software-only (sem fob, sempre ativo)

Motor de detecção comportamental rodando no próprio celular. Tier gratuito/base.

**Sinais monitorados:**

| Sinal | Normal | Suspeito | Viabilidade iOS (background) |
|---|---|---|---|
| Velocidade de deslocamento | Caminhando/dirigindo | Sprint súbito + veículo | Sim (significant location changes) |
| Locais familiares | Casa, trabalho, academia | Área desconhecida às 2h da manhã | CoreLocation + ML |
| Periféricos Bluetooth | AirPods, Watch, carro conectados | Todos desconectados de repente | Sim (CoreBluetooth background) |
| Padrão de uso | Troca normal de apps | Ajustes → Modo Avião → Reset | Limitado |
| Horário | Uso em horários habituais | Atividade em horário incomum | Sim (ML local) |
| SIM / celular | SIM presente, rede ativa | SIM removido, rede caiu | Sim |

**Lógica de scoring:** nenhum sinal isolado significa roubo. A combinação gera uma pontuação:

```
WiFi desconectou                                    → provavelmente nada
WiFi desconectou + local desconhecido               → suspeito
WiFi desconectou + local desconhecido
  + AirPods desconectados + 2h da manhã             → quase certamente roubo → LOCK
```

**Mitigação de falsos positivos:**
- Período de aprendizado: primeiras 2 semanas o app observa mas nunca bloqueia
- Sensibilidade ajustável: modo "viajo frequentemente" vs. "nunca saio do bairro"
- Escalação progressiva: desafio PIN → alarme → lock (não lock direto)

### Layer 2 — Fob BLE + Software (opt-in, tier premium)

Dispositivo BLE pequeno (V-Key) pareado com o celular. Lock por proximidade.

**Como funciona:**

```
Fob perto:    📱 ←── BLE ──► 🔑   "Ainda aqui? Sim."  → permanece desbloqueado
Fob longe:    📱 ←── BLE ──► ❌    "Ainda aqui? ...não" → LOCK
```

O fob **não envia** um comando de lock. Ele apenas existe dentro do alcance. Quando sai do alcance, o celular se tranca sozinho. A ausência de sinal é o gatilho.

**Isso é melhor do que enviar um comando porque:**
- O ladrão não pode interceptar ou bloquear um "sinal de lock" — não existe sinal para bloquear
- Funciona mesmo se o botão de pânico nunca for pressionado
- Funciona para pickpocket quando a vítima ainda nem percebeu
- O fob pode ser um dispositivo simples e barato — apenas um beacon BLE que diz "estou aqui" a cada segundo

**Botão de pânico (recurso adicional):**
- Mesmo via BLE — uma característica GATT muda de `0` para `1` quando pressionado
- Diz ao celular "trave AGORA, sem esperar o grace period"
- Para o cenário de roubo armado — vítima aperta o botão no bolso após entregar o celular

**Viabilidade técnica:**

| Aspecto | iOS | Android |
|---|---|---|
| Monitoramento BLE em background | Sim — CoreBluetooth background mode | Sim — mais permissivo |
| Detectar desconexão do fob | Sim — `centralManager:didDisconnectPeripheral` | Sim |
| Trigger MDM lock na desconexão | Sim — servidor envia comando MDM | Sim — Device Admin API |
| Detecção de botão de pânico | Sim — notificação de característica BLE em background | Sim |
| Impacto na bateria | Moderado — BLE é low power | Similar |

**Considerações sobre o fob:**

| Formato | Prós | Contras |
|---|---|---|
| Chaveiro | Familiar, fácil de apertar, barato | Visível, pode ser levado junto com o celular |
| Anel/pulseira | Escondido no corpo, sempre com a vítima | Fabricação complexa, tamanhos, resistência fashion |
| Clip (cinto/meia) | Muito escondido, barato | Fácil de esquecer |
| Cartão (tamanho carteira) | Fica na carteira (separado do celular) | Sem bom botão para pânico |

**Recomendação:** lançar com **chaveiro** (custo baixo, rápido de fabricar) e **pulseira** (fica no corpo, cobre cenário de roubo armado). Dois SKUs.

### Como as camadas trabalham juntas

```
┌─────────────────────────────────────────────┐
│              LAYER 2 (fob)                  │
│   BLE desconecta → lock imediato            │
│   Botão de pânico → lock imediato + alerta  │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │         LAYER 1 (software)            │  │
│  │  Motor de scoring comportamental      │  │
│  │  Anomalia detectada → desafio PIN     │  │
│  │  PIN errado → lock + alerta           │  │
│  │  PIN de coação → falso desbloqueio    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

Layer 1 está sempre rodando. Layer 2 tem prioridade — mais rápida, mais certa, sem falsos positivos.

---

## 4. PIN de Coação (Duress PIN)

O iPhone **não possui** recurso de PIN de coação nativamente. Esta é uma lacuna real no mercado.

**Conceito:** dois PINs configurados no app:

- **PIN real** — desbloqueia normalmente
- **PIN de coação** — aparenta desbloquear, mas silenciosamente:
  - Transmite localização GPS para contatos de emergência e/ou polícia
  - Inicia gravação de áudio (onde legalmente permitido)
  - Mostra uma tela fake de "desbloqueado" com dados falsos
  - Ativa beacon GPS silencioso

**Viabilidade como app de terceiros:**

| Feature do PIN de coação | Viável via app MDM? | Por quê |
|---|---|---|
| PIN alternativo que dispara alerta silencioso | **Sim** — dentro do fluxo de desbloqueio do próprio app |
| Transmissão GPS para contatos/servidor | **Sim** — o app controla isso |
| Gravação de áudio silenciosa | **Legalmente complexo** — varia por jurisdição, tecnicamente possível |
| Apagar dados de outros apps (bancos) | **Não** — não tem acesso a apps de terceiros |
| Tela fake de "desbloqueado" com dados falsos | **Parcialmente** — pode mostrar uma tela falsa dentro do app, mas não pode falsificar a home screen real do iOS |

**Nota sobre a tela fake:** um ladrão experiente perceberia que está dentro de um app, não na home screen real. Porém, em um roubo de alta pressão durando 30-60 segundos, o ladrão provavelmente não vai analisar a UI — vai ver o que parece uma vítima cooperando e ir embora. A ilusão não precisa ser perfeita, precisa comprar tempo.

---

## 5. Defesa Contra Coação (Ladrão Manda Desativar)

Se o app ganhar notoriedade, ladrões tentarão forçar vítimas a desativá-lo. Estratégias de defesa:

### 5.1 Remoção com delay temporal

- Remoção do perfil MDM requer requisição ao servidor com **delay obrigatório de 24-48h**
- Fluxo: vítima solicita remoção → servidor inicia contagem → dispositivo permanece restrito por 24h → vítima (agora segura) cancela a remoção
- O ladrão não ganha nada útil no momento

### 5.2 "Não consigo desativar aqui"

Projetar o perfil MDM para que a remoção **exija uma ação impossível de fazer na rua:**
- Remoção apenas via portal web com email + SMS 2FA enviado para um **contato de confiança secundário**
- Remoção apenas de um **local registrado como confiável** (casa, escritório) — usando geofencing
- Remoção requer **autorização de duas pessoas** (vítima + pessoa designada)

A vítima pode honestamente dizer: *"Não consigo desligar isso, precisa da aprovação da minha esposa de casa."* Isso protege a vítima fisicamente — o ladrão percebe que coação não vai funcionar.

### 5.3 Escalação progressiva sob ameaça

| Nível | Gatilho | Resposta |
|---|---|---|
| Normal | Local familiar, uso normal | Acesso total |
| Alerta | Local desconhecido + horário incomum | Exigir biometria para apps sensíveis |
| Lockdown | PIN de coação ou tentativa de remoção | Delay em todas as mudanças, alerta silencioso |
| Brick | Remoção MDM forçada | Dispositivo inutilizado, beacon GPS ativo |

### 5.4 Árvore de decisão do ladrão

```
Ladrão rouba celular
  → Consegue desbloquear? Não → Celular inútil, descarta
  → Força vítima a desbloquear?
    → Vítima digita PIN de coação → Celular aparenta desbloqueado mas está
      transmitindo localização, dados apagados
    → Vítima digita PIN real → MDM ainda ativo
      → Tenta desativar MDM? → "Requer 24h + aprovação remota"
        → Esperar 24 horas? → Não vale o risco
        → Forçar vítima a ficar? → Escala gravidade do crime,
          contatos da vítima já alertados
```

---

## 6. O que Acontece se o Ladrão Desliga o Celular?

**GPS é receptor, não transmissor.** O celular recebe sinais de satélites GPS para calcular sua posição, mas não envia nada de volta. Nenhum dispositivo externo pode enviar um comando "lock" via GPS.

**Se o ladrão desliga o celular, nada funciona:** nem BLE, nem GPS, nem WiFi, nem celular. Um iPhone desligado é completamente inerte para apps de terceiros.

### Exceção da Apple (não acessível)

Desde o iOS 15, iPhones têm um chip **Find My** que permanece ativo mesmo com o celular "desligado" — usa Bluetooth de ultra-baixa potência para transmitir para dispositivos Apple próximos. Mas é exclusivo da Apple e apenas rastreia (não trava).

### Arquitetura "Dead Man's Switch"

```
Celular ligado + fob perto         → operação normal
Celular ligado + fob ausente       → grace period → lock
Celular fica silencioso (off/avião) → servidor marca como roubado
Celular volta online               → lock MDM enfileirado executa instantaneamente
                                   → Activation Lock bloqueia factory reset
```

**Opções do ladrão colapsam:**

| Ação do ladrão | Resultado |
|---|---|
| Manter ligado | BLE desconecta → lock |
| Desligar | Dead man's switch, lock enfileirado para reboot |
| Modo avião | Mesmo que desligar — heartbeat do servidor para, lock enfileira |
| Factory reset | Activation Lock (Apple ID) bloqueia setup |
| DFU restore | Activation Lock ainda se aplica |

**O celular se torna inútil independente do que o ladrão fizer.**

---

## 7. Comunicação: BLE, não GPS

**BLE é bidirecional.** O fob e o celular estão constantemente comunicando para manter a conexão. Mas o gatilho de lock não é "enviar um sinal" — é a **ausência de sinal.**

```
Fob ──BLE──► Celular ──Celular/WiFi──► Servidor ──Push──► Contatos de emergência
                │                          │
                └── GPS (própria posição) ──┘
```

- **BLE** = o gatilho (fob fala com celular)
- **GPS** = o payload (celular diz ao servidor onde está)
- **Celular/WiFi** = o transporte (celular fala com servidor)

O fob nunca precisa de GPS, celular, ou internet. É um dispositivo BLE simples com um botão e uma bateria de moeda que dura meses.

**Se o ladrão desabilita BLE:** o celular trava. Desabilitar BLE é indistinguível do celular sair do alcance do fob. O sistema não se importa *por que* a conexão caiu — só que caiu.

---

## 8. Cenário Layer 1 + BLE Desabilitado pelo Ladrão

Quando o ladrão força a vítima a desbloquear e desativar o BLE na frente dele:

1. BLE desativado manualmente → sinal suspeito
2. Periféricos conhecidos sumiram → sinal suspeito
3. Local desconhecido ou horário incomum → sinal suspeito
4. Score cruza o threshold → **desafio PIN aparece**
5. Vítima digita PIN de coação → falso desbloqueio + alerta silencioso + GPS
6. Ladrão vai embora satisfeito
7. Servidor enfileira lock completo

---

## 9. Jornada do Usuário (Completa)

### Fase 1 — Onboarding

1. **Download na App Store** (gratuito, tier Free)
2. **Criar conta + PINs** (PIN principal + PIN de coação)
3. **Instalar perfil MDM** (explicação transparente do que o perfil faz)
4. **Configurar contatos de emergência**
5. **Período de aprendizado (14 dias)** — app observa padrões de uso, locais, horários, periféricos — nunca bloqueia neste período

### Fase 2 — Uso Diário (Invisível)

- Layer 1 ativa em background (GPS, WiFi, BLE, horário)
- Fob pareado (opcional) — Layer 2 proximity lock
- **Usuário não percebe nada** — app 100% invisível durante uso normal

### Fase 3a — Furto (Pickpocket / Sem Violência)

1. Ladrão pega o celular — vítima não percebe
2. BLE desconecta (fob) ou Layer 1 detecta anomalia
3. Timer de 30 segundos → **LOCK via MDM**
4. Alerta enviado: GPS + contatos de emergência notificados

### Fase 3b — Roubo (Com Violência / Coação)

1. Ladrão força vítima a desbloquear o celular
2. Vítima digita PIN:
   - **PIN real:** celular desbloqueia, Layer 1 continua monitorando
   - **PIN de coação:** falso desbloqueio + alerta silencioso + GPS transmitindo + contatos alertados
3. Ladrão vai embora
4. Se PIN real foi usado: Layer 1 detecta anomalias em 30-60s → desafio PIN → lock
5. Se PIN de coação foi usado: servidor já tem localização em tempo real

### Fase 3c — Ladrão Tenta Desativar Proteções

| Ação do ladrão | Resultado |
|---|---|
| Desliga Bluetooth | Conexão BLE cai → **LOCK** |
| Modo avião | Sem rede + sem BLE → **LOCK** |
| Desliga celular | Dead man's switch → **Lock enfileirado no servidor** |
| Tenta remover app/MDM | Delay de 24-48h + requer 2ª pessoa + local confiável |
| Factory reset / DFU | Activation Lock (Apple ID) bloqueia setup |

**Resultado: celular inútil para o ladrão.**

### Fase 4 — Pós-Roubo (Recuperação)

1. Vítima acessa portal web (web.vlockapp.com)
2. Confirma roubo — ativa modo emergência
3. Wipe remoto via MDM — apaga dados sensíveis
4. B.O. automático com dados GPS + histórico para polícia

---

## 10. Modelo de Negócio

### Tiers

| Tier | O que inclui | Preço |
|---|---|---|
| **Gratuito** | Layer 1 (software), detecção comportamental, 1 contato de emergência, alerta básico | R$ 0 |
| **Pro** | Layer 1 avançada (ML), PIN de coação + tela fake, dead man's switch, contatos ilimitados | R$ 14,90/mês |
| **Pro + V-Key** | Tudo do Pro + fob BLE (proximity lock) + botão de pânico + lock instantâneo | R$ 199 (dispositivo) + R$ 14,90/mês |

### Estratégia

- **Tier gratuito gera adoção** — milhões de usuários em mercados de alto roubo instalam, construindo confiança na marca
- **Software-only prova o conceito** — sem logística de hardware, mais rápido para o mercado
- **Fob é upsell** para power users, não um requisito
- **Dados da Layer 1 melhoram com o tempo** — mais usuários = melhores modelos de anomalia
- **Lançar Layer 1 primeiro**, provar tração, depois introduzir o fob como lançamento v2 de hardware (evento separado de fundraising, ciclo de press, bump de receita)

### Ângulos adicionais

- **Hardware + assinatura** — fob ($30-50) + assinatura mensal. Receita recorrente, LTV mais alto
- **Moat defensível** — app puro é fácil de copiar; hardware + firmware + cloud + MDM não é
- **Parcerias com seguradoras** — seguradoras poderiam subsidiar o dispositivo em troca de menores taxas de sinistro. Um dispositivo de R$199 que previne roubo de celular de R$6.000 + R$25.000 em fraude é óbvio
- **Feature de separation-lock é única** — nada no mercado faz lockdown via MDM por BLE

---

## 11. Riscos e Mitigações

| Risco | Mitigação |
|---|---|
| **Falsos positivos (Layer 1)** | Período de aprendizado de 14 dias; sensibilidade ajustável; desafio PIN antes de lock hard |
| **Bateria do fob acaba** | Notificação "bateria baixa" com antecedência; modo fallback (app desbloqueado mas em alerta elevado) |
| **Apple rejeita na App Store** | Fluxos claros de consentimento do usuário; descrições transparentes do perfil MDM; revisão legal |
| **Alcance BLE variável** | Tuning via RSSI thresholds ao invés de puro disconnect; grace period configurável |
| **Platform risk (Apple copia)** | Lançar rápido; construir marca e base antes; hardware como moat; Android como hedge |
| **Apple já tem Stolen Device Protection** | Valida o mercado; focar nas lacunas (PIN de coação, proximity lock, dead man's switch — coisas que Apple não faz) |

---

## 12. Arquitetura Técnica (Visão Geral)

```
┌─────────────┐         BLE          ┌─────────────────┐
│   V-Key     │◄────────────────────►│   App Vlock     │
│  (fob BLE)  │   pareado, always on │  (MDM-managed)  │
└─────────────┘                      └────────┬────────┘
                                              │
                                         HTTPS│
                                              ▼
                                     ┌────────────────┐
                                     │  Cloud Server   │
                                     │  - Comando lock │
                                     │  - GPS tracking │
                                     │  - Sistema de   │
                                     │    alertas      │
                                     │  - Dead man's   │
                                     │    switch       │
                                     └────────────────┘
```

---

## 13. Próximos Passos Recomendados

1. **Pesquisar iOS 17.3+ Stolen Device Protection** a fundo — entender o que Apple já cobre e onde ficam as lacunas
2. **Prototipar no Android** — validar a lógica de detecção onde o SO permite (Brasil é ~85% Android)
3. **Prototipar BLE disconnect → lock** no iOS com placa BLE barata (ESP32, ~$5)
4. **Testar confiabilidade de BLE em background** no iOS em vários cenários (tela off, app killed, celular reiniciado)
5. **Entrevistar 20 vítimas de roubo no Brasil** — entender a sequência exata de eventos para refinar heurísticas de detecção
6. **Explorar viabilidade MDM** — testar se App Store review aprovaria um app MDM consumer-facing
7. **Registrar domínio vlockapp.com**
8. **Registrar patente provisória** sobre lockdown MDM por BLE — é suficientemente novel para proteger
9. **Projetar o UX do grace period / falsos positivos** — isso define adoção ou abandono
10. **Construir pitch deck** para investidores
