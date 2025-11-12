# DOCUMENTACAO-SEA-ALL-ROBUST[README_SAC_ALL_Robusto.md](https://github.com/user-attachments/files/23506605/README_SAC_ALL_Robusto.md)
# 💻 SEA ALL — Sistema de Cálculos e Colaboração

## 🧭 Visão geral
O **SEA ALL** é uma plataforma web criada para **automatizar cálculos operacionais** e **promover a colaboração entre equipes de atendimento** (SAC, financeiro e técnico) de provedores de internet.  

Desenvolvido em **React + JavaScript**, o sistema reúne **módulos inteligentes de cálculo proporcional**, voltados para rotinas financeiras e administrativas, além de um **módulo colaborativo social** que incentiva a troca de ideias entre os colaboradores.

A aplicação é **totalmente web**, responsiva, leve e hospedada na **Hostinger**, podendo ser acessada por desktop, tablet ou celular.

---

## 🧩 Módulos principais

### 📅 1. VENCIMENTO
**Função:** calcular valores proporcionais entre duas datas, no caso de **mudança de vencimento de fatura**.

**Características:**
- Permite inserir a data de vencimento atual e a nova;
- Realiza o cálculo proporcional com base em **30 dias padrão** (ajustável);
- Arredonda valores para evitar frações de dias;
- Exibe o **valor a ser cobrado** ou **desconto proporcional** com base no período.

**Exemplo prático:**
Cliente muda o vencimento do dia 10 para o dia 25.  
O sistema calcula o período adicional de 15 dias e retorna o valor proporcional a ser cobrado.

---

### 👤 2. TITULARIDADE
**Função:** calcular o valor proporcional no **cancelamento por troca de titularidade**.

**Características:**
- Recebe a data de cancelamento e o valor mensal do plano;
- Calcula o valor referente aos dias efetivamente utilizados;
- Gera o **valor de restituição** (crédito) ou **débito proporcional**.

**Exemplo prático:**
Titular solicita cancelamento no dia 20, e a fatura vence no dia 30.  
O sistema calcula o uso de 20/30 dias e mostra o valor proporcional.

---

### 📊 3. PLANOS
**Função:** calcular a diferença proporcional entre **dois planos (antigo e novo)**, quando ocorre **mudança de plano** no meio do ciclo.

**Características:**
- Identifica o valor diário de cada plano;
- Calcula a diferença de valores proporcional ao tempo de uso;
- Retorna se haverá **crédito** (redução de plano) ou **débito adicional** (upgrade).

**Exemplo prático:**
Cliente muda de um plano de R$100 para R$150 no meio do ciclo.  
O sistema calcula 15 dias de uso do plano antigo e 15 do novo, retornando o valor exato a cobrar.

---

### 💸 4. DESCONTO
**Função:** calcular **descontos proporcionais por dias sem conexão**.

**Características:**
- Usuário informa o valor mensal e os dias sem serviço;
- O sistema divide o valor mensal por 30 e multiplica pelos dias sem conexão;
- Retorna o valor exato a ser descontado na próxima fatura.

**Exemplo prático:**
Cliente paga R$120/mês e ficou 2 dias sem internet.  
Cálculo: `120 / 30 * 2 = R$8,00 de desconto`.

---

### 🧾 5. MASK O.S
**Função:** gerar **máscaras padronizadas de Ordens de Serviço (O.S)**, garantindo uniformidade no cadastro de chamados técnicos.

**Características:**
- Aplica a máscara correta automaticamente conforme o padrão definido (ex: `BL-Manutenção`);
- Facilita a integração com outros sistemas internos (atualização);
- Reduz erros de digitação e duplicidade de O.S.

**Benefícios:**
- Padronização documental;
- Agilidade na criação de registros técnicos;
- Maior controle e rastreabilidade de chamados (atualização).

---

### 💡 6. COLLAB SAC
**Função:** espaço colaborativo estilo **rede social corporativa** para publicação de ideias, sugestões e melhorias internas.

**Características:**
- Usuários podem **postar ideias**, **curtir** e **comentar**;
- Sistema registra o engajamento (quantidade de curtidas e comentários);
- As ideias mais apoiadas podem ser priorizadas para implementação;
- Pode ser aplicado a qualquer setor (SAC, técnico, administrativo, etc.).

**Objetivo:**
Promover a **inovação colaborativa**, transformando o conhecimento da equipe em melhorias práticas para o negócio.

---

## 🧰 Tecnologias utilizadas
| Camada | Tecnologia |
|--------|-------------|
| **Frontend** | React 18, JavaScript (ES6+) |
| **Estilização** | CSS3, Flexbox/Grid |
| **Deploy** | Hostinger (hospedagem estática) |
| **Cálculos** | JavaScript nativo com manipulação de datas e arredondamento |
| **Backend** | (banco de dados supabase) |
| **Controle de versão** | Git / GitHub |

---

## ⚙️ Fluxo de uso do sistema
1. O usuário acessa a aplicação via navegador.  
2. Faz login com e-mail e senha:  
   - **Email:** `priszoeteste@teste.com`  
   - **Senha:** `12345678`  
3. O painel principal exibe os módulos:  
   `VENCIMENTO | TITULARIDADE | PLANOS | DESCONTO | MASK O.S | COLLAB SAC`  
4. Cada módulo executa uma tarefa específica de cálculo ou colaboração.  
5. O usuário pode copiar resultados ou exportar dados conforme necessidade interna.  

---

## 🧭 Arquitetura e estrutura de diretórios
```
src/
├── components/        → Componentes reutilizáveis (inputs, botões, cards, modais)
├── pages/             → Páginas principais (Login, Dashboard, ColabSAC, Calculadoras)
├── utils/             → Funções lógicas (proporcionalidade, arredondamento, máscaras)
├── assets/            → Ícones, logos e imagens
└── App.jsx            → Configuração principal, rotas e layout global
```

---

## 🔒 Segurança e autenticação
- Login simples por e-mail e senha (armazenado em banco de dados);
- Acesso restrito às ferramentas internas após autenticação;
- Design pensado para uso interno por colaboradores (SAC / Administrativo).

---

## 📈 Benefícios organizacionais
- **Redução de erros humanos** nos cálculos financeiros manuais;  
- **Agilidade no atendimento** ao cliente;  
- **Padronização de processos** administrativos e técnicos;  
- **Integração entre setores**, via módulo colaborativo;  
- **Centralização** de ferramentas úteis em um único painel web.

---

## 🎯 Objetivos do projeto
- Automatizar cálculos que antes eram feitos manualmente em planilhas;  
- Agilizar respostas para clientes e setores internos;  
- Padronizar procedimentos de O.S e vencimento;  
- Estimular a colaboração e inovação entre os colaboradores.

---

## 🌐 Acesso
**URL oficial:**  
🔗 [https://darkturquoise-leopard-623174.hostingersite.com](https://darkturquoise-leopard-623174.hostingersite.com)

---

## 👩‍💻 Autoria
Desenvolvido por **Prislayne Caroline Gonçalves de Sousa**  
📍 Castanhal - PA  
🎓 Formação: *Sistemas para Internet (Estácio)*  
📧 Contato: `prislayne.dev@gmail.com`

---

## 🪪 Licença
Uso interno — sistema destinado a automação e colaboração de equipes SAC e administrativas.
