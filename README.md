# cronometro.js
Um cronômetro simples em JavaScript que mostra o tempo em horas, minutos e segundos. Possui três botões: ▶️Iniciar (começa a contar), ⏸️Pausar (para sem perder o tempo) e 🔄Zerar (volta para 00:00:00). Ideal para medir duração de estudos📚 treinos💪 ou tarefas rápidas✅. Usa apenas JavaScript puro ⚡.

## 🧪Tecnologias e Bibliotecas
- ⚡JavaScript (ES5+/Vanilla)
- 🧩DOM API nativa (createElement, appendChild, events)
- 🎨CSS inline via propriedades JS (sem frameworks)

## 📋Regras de Negócio (Cronômetro)
1. - ⏱️Exibe tempo formatado em horas, minutos e segundos.
- Botões: ▶️Iniciar, ⏸️Pausar e 🔄Zerar.
- 🚫Evita múltiplos intervalos concorrentes.
- ✨Feedback visual com micro‑animação (scale) ao clique.
- ▶️Iniciar: começa a contar o tempo em segundos.
- ⏸️Pausar: para a contagem e mantém o tempo atual.
- 🔄Zerar: volta para 00:00:00 e deixa parado.
- 🚫Não cria múltiplos cronômetros ao clicar várias vezes em Iniciar.
- 🧮Sempre mostra os números com dois dígitos (ex: 01:05:09).

## 🧠 O que aprendi
- criação de elementos e estilização via JS..
- Formatar tempo com zeros à esquerda de forma manual.
- Prevenir múltiplas execuções duplicadas de setInterval.
- Aplicar pequenas animações para melhorar a experiência do usuário.
- Organizar regras de negócio em linguagem simples e direta.
- Melhorar UX com feedback visual imediato (transform scale).
- Separar lógica (atualizaTela) da camada de interação (eventos dos botões).
- Noções básicas de acessibilidade: contraste alto e fonte espaçada para leitura clara.
- Importância de limpar intervalos para evitar consumo desnecessário.


## Licença
Uso livre para fins educacionais e pessoais.
