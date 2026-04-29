Detector de Shake - Trabalho Aula 7
Esse é o meu projeto da disciplina onde a gente teve que implementar o acesso aos sensores do celular. Escolhi fazer o detector de movimento (shake) porque achei mais prático de testar e demonstrar.
O que eu fiz
Desenvolvi uma aplicação que detecta quando o usuário sacode o dispositivo móvel. A implementação foi baseada nos conceitos apresentados nos slides da aula 7, especificamente sobre os "cinco sentidos da aplicação". Escolhi trabalhar com o sensor de equilíbrio (acelerômetro).
Funcionalidades principais

Detecção de movimento em tempo real através do acelerômetro
Visualização dos valores capturados nos eixos X, Y e Z
Contador de eventos de shake detectados
Interface visual com feedback de estado

Utilizei a API devicemotion que já é nativa do navegador, então não foi necessário adicionar bibliotecas externas para essa funcionalidade.
Como funciona
O sistema monitora continuamente os dados do acelerômetro do dispositivo. Quando a variação de movimento nos eixos X ou Y ultrapassa o threshold de 15 unidades, o evento é registrado como um shake. Implementei um cooldown de 1 segundo entre detecções para evitar contagens duplicadas do mesmo movimento.
typescript// Lógica básica de detecção
window.addEventListener('devicemotion', (event) => {
  const { x, y } = event.acceleration;
  
  if (Math.abs(x) > 15 || Math.abs(y) > 15) {
    // Shake detectado
  }
});
Tecnologias utilizadas

Ionic Framework + React - seguindo o padrão já estabelecido na disciplina
TypeScript - para tipagem estática e melhor manutenibilidade
DeviceMotion API - interface nativa para acesso ao acelerômetro

Como executar
Para executar o projeto localmente:

Clone o repositório
Execute npm install para instalar as dependências
Execute npm run dev para iniciar o servidor de desenvolvimento

Observação importante: Para testes completos da funcionalidade, é necessário utilizar um dispositivo físico. Em navegadores desktop, os valores do acelerômetro retornam zero por ausência do hardware.
Para testes em dispositivo móvel:

Execute npm run dev -- --host e acesse através do IP da rede local
Ou realize o build e instale a aplicação Android

Aprendizados
Durante o desenvolvimento, pude compreender na prática como funciona a integração com sensores de hardware através de APIs web. Inicialmente esperava maior complexidade na implementação, mas a API devicemotion se mostrou bastante acessível.
O principal desafio foi calibrar o threshold adequado para detecção de shake - valores muito baixos geravam falsos positivos, enquanto valores muito altos tornavam a detecção insensível.
Também aprofundei conhecimentos sobre gerenciamento de estado no React quando lidando com fluxos contínuos de dados em tempo real e o correto uso de event listeners com cleanup.
Estrutura do projeto
src/
├── hooks/
│   └── useDeviceMotion.ts    # Hook customizado para gerenciar acelerômetro
├── pages/
│   └── Tab1.tsx              # Componente principal da interface
└── App.tsx                   # Configuração de rotas da aplicação
Referências
A implementação foi baseada nos slides 5 e 6 da Aula 7, que abordam especificamente o sensor de equilíbrio e a volatilidade da inércia físico-digital. O código segue a matriz de integração de hardware nativo apresentada no slide 13.
Autor
Nycolas Neves

Projeto desenvolvido para a disciplina de Desenvolvimento Mobile - UCDB
