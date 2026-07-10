Pomodoro

Aplicação de temporizador Pomodoro feita com HTML, CSS e JavaScript puro (sem frameworks), rodando direto no navegador.




Funcionalidades



Ciclo de foco de 25 minutos

Descanso curto de 5 minutos entre ciclos

Descanso longo de 15 minutos a cada 4 ciclos de foco concluídos

Botões para iniciar, pausar e reiniciar o temporizador

Indicação visual do modo atual (Foco ou Descanso), com cores diferentes

Alerta na tela ao final de cada ciclo, avisando a transição

Tecnologias e conceitos utilizados

HTML para estrutura da página

CSS para estilização (cartão central, cores por modo, botões de ação)

JavaScript puro:

setInterval / clearInterval para controlar a contagem regressiva

Operações com módulo (%) para calcular minutos/segundos e identificar ciclos múltiplos de 4

Manipulação do DOM (textContent, className) para atualizar o visor e o modo na tela

Controle de estado (foco/descanso, timer ativo/pausado, contagem de ciclos)

 

Estrutura do projeto

iniciar() — inicia a contagem regressiva

pausar() — pausa a contagem sem reiniciar o tempo

reiniciar() — zera o temporizador e o contador de ciclos, voltando ao início

alternarModo() — alterna entre foco e descanso, decidindo a duração do descanso (curto ou longo) com base no número de ciclos concluídos

atualizarVisor() — atualiza o texto do cronômetro na tela (formato MM:SS)

atualizarModoNaTela() — atualiza o texto e a cor indicando o modo atual (Foco ou Descanso)
