Conceito: Aplicativo All-in-One de alta performance (Hábitos, Treinos, Dieta, Finanças com Open Finance e Metas) com estética minimalista e suporte a PWA.
​1. Estilo Visual (UI/UX) & Design System
​Tema: Dark mode absoluto e minimalista (#000000).
​Cards e Elementos: Fundo em cinza escuro (#121212) com bordas sutilmente arredondadas (rounded-xl) em tom cinza leve (#222222).
​Cores do Texto: Principal em branco, secundários em cinza claro, valores de entrada/positivos em verde e saídas/negativos em vermelho.
​Navegação: Barra inferior fixa (Bottom Navigation) com as abas: Hábitos, Tarefas, Treinos, Finanças, Metas e Perfil.
​2. Módulos e Funcionalidades do App
​Módulo de Hábitos & Streaks:
​Topo com contador de dias em destaque ("X DIAS") e subtítulo "HOJE: X/Y HÁBITOS" com a regra "Se faltar 1, zera".
​Lista de checkboxes com emojis nativos (ex: ☕, 🧃, 🏋️‍♂️, 📚, 🧠, 💧).
​Gráfico de linha simples (fundo escuro, linha branca) para acompanhamento semanal (SEG a DOM).
​Módulo de Treinos & Dieta (Aba Dupla):
​Aba Treino: Fichas organizadas (ex: "Treino A") com tabela de SÉRIE, CARGA (kg) e REPS.
​Aba Dieta: Cards de refeições com marcadores de macronutrientes (P 30g, C 40g, G 12g) e bloco final somando o total do dia e as calorias estimadas (kcal).
​Módulo de Finanças (Pluggy Open Finance & IA):
​Dashboard com 3 métricas no topo: ENTROU (verde), SAIU (vermelho) e SALDO (branco).
​Integração com as credenciais da Pluggy (Client ID e Client Secret) para sincronização de extratos e cartões reais.
​Card "✨ IA FINANCEIRA" com chat interativo e atalhos rápidos ("Resumo do meu mês", "Onde eu mais gasto?").
​Módulo de Metas:
​Cards categorizados (FINANCEIRA, MATERIAL, PESSOAL) com barra de progresso visual.
​Bloco "SIMULE SEU PROGRESSO" com slider (0% a 100%) para simulação visual dos avanços.
​3. Arquitetura Técnica & Notificações em Segundo Plano (PWA)
​Implemente um Service Worker (sw.js) nativo com Web Push / Notification API e credenciais VAPID.
​Adicione o prompt de solicitação de permissão de notificações no primeiro acesso do usuário.
​Garanta o agendamento local de notificações (self.registration.showNotification) para lembretes diários de água, treinos e alertas de gastos em segundo plano, preparando o app tanto para PWA quanto para um futuro build nativo.
