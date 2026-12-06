# TCC-termo-higrometro
# Ambiente Conectado
Low-cost connected thermo-hygrometer: an ESP32 device measures temperature
and humidity, and a web dashboard displays the readings.

Termo-higrômetro digital de baixo custo com dashboard web. Projeto de
conclusão de curso (TCC), Técnico Integrado em Informática, IFSP Campus Jacareí, 2026.

## Demonstração
[Site no Render](https://tcc-termo-higrometro.onrender.com/) · [Captura de tela do site com dados reais]
Observação: o plano gratuito do Render pode levar alguns segundos para iniciar.

## Problema
Falta de monitoramento acessível de temperatura e umidade, que afeta
conforto, saúde e equipamentos de informática. (2 a 3 frases)

## Como funciona
ESP32 + sensor -> Wi-Fi -> [computador local] -> site (Render)
[Desenho simples ou diagrama do fluxo]

## Tecnologias
- Site: JavaScript, EJS, CSS, [Node.js/Express, se houver], Render
- Dispositivo: ESP32, sensor DHT22, placa soldada (versão final)
- Protótipo inicial: Arduino, protoboard, LCD e LEDs

## Como executar o site
1. Pré-requisitos
2. Instalação (`npm install`)
3. Variáveis de ambiente (modelo `.env.example`, sem valores reais)
4. Execução (`npm start`)

## Estrutura do repositório
/views (páginas EJS) · /public (CSS e JS) · [demais pastas]

## Equipe e contribuições
- Renan Godoy: hardware e firmware
- Luís Felipe Araújo Decarli: desenvolvimento do site
- Isabelle Nogueira Pereira Correa de Oliveira: Design dos ícones e escolhas estéticas (cores, fontes e proporções)
- Isabel Diniz: Pesquisa de aplicações para o projeto e seleção de materiais. 
Orientador: Olavo Olimpio de Matos Junior

## Limitações e próximos passos
Testes de longa duração, conexão entre múltiplos ambientes.

## Documentação
TCC em DOCX:
https://docs.google.com/document/d/1SnFeLwys1ZgTsgD8qGHMeklEyAhuKdSY/edit?usp=drivesdk&ouid=100535517738889488257&rtpof=true&sd=true