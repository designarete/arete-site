# Prompt padrão para fluxogramas interativos

Versão reconstruída.

Crie um fluxograma BPMN interativo a partir do material de processo fornecido. Use como referência o fluxograma-base e o Design System da empresa, quando anexados.

## Processo e estrutura

- Identifique início, fim, atividades, responsáveis, decisões, retornos, exceções e subprocessos. Organize as raias por papel ou equipe e use verbos de ação nos rótulos.
- Preserve a sequência e as regras do material-fonte. Rotule cada saída de decisão com sua condição. Se uma passagem, um responsável ou uma condição estiver indefinida, registre a dúvida sem inventar um caminho.
- Use o sentido de leitura do modelo. Mantenha alinhamento em grade, espaçamento consistente e espaço para rótulos e conexões.
- Desenhe conectores ortogonais, apenas com segmentos horizontais e verticais e curvas de 90°. Prenda as pontas às bordas dos nós, indique o sentido com setas e roteie as linhas por corredores livres. Preserve a legibilidade nas bifurcações e nos retornos.

## Interface e entrega

- Aplique cores, tipografia e componentes do Design System. Diferencie eventos, atividades e decisões também pelo formato, para que a leitura não dependa de cor.
- Permita navegar pelo diagrama com zoom, deslocamento e um controle para reenquadrar. Ao selecionar uma atividade, mostre os detalhes disponíveis, como responsável, descrição e regras, mantendo o diagrama visível.
- Entregue uma página HTML funcional com CSS e JavaScript e com instruções breves para abrir os arquivos. Use os assets fornecidos por caminhos relativos.
- Antes da entrega, verifique as rotas, as condições das decisões e a correspondência entre raias e responsáveis. Confira se as conexões chegam ao destino correto, sem sobrepor nós ou rótulos, e se os controles funcionam por teclado.
