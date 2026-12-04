# Autoavaliação — Luiz Matheus Silva Carvalho

**Nome:** Luiz Matheus Silva Carvalho  
**Equipe:** Luiz Matheus Silva Carvalho e Wanderson Soares da Silva  
**Trilha:** A — API pública de dados abertos sobre municípios do Ceará

---

## Parte 1 — O que você fez

### 1. Qual era o seu papel declarado no plano? Ele mudou durante o semestre? Por quê?

No plano de ação, minha responsabilidade principal era cuidar da documentação e das evidências do projeto, incluindo o README, o plano de ação e o diário de bordo. Também fiquei responsável por participar da definição da API.

Durante o semestre, minhas responsabilidades continuaram concentradas nessas atividades, mas também participei dos contatos com usuários externos, da avaliação dos feedbacks e de testes para pensar em formas de facilitar a utilização da API.

Essas atividades foram importantes porque percebemos que não bastava desenvolver uma API funcional: também precisávamos garantir que pessoas sem experiência em programação conseguissem compreender como utilizá-la.

### 2. As três coisas mais substanciais que você produziu ou conduziu.

1. **Documentação do projeto:** Participei da elaboração e atualização do README, incluindo instruções de instalação, exemplos de consultas e explicações dos campos retornados. Também contribuí para a documentação da fonte de dados do IBGE.  
   **Evidências:** `README.md` e `dados/README.md`.

2. **Organização das evidências e registros da extensão:** Participei da organização dos registros dos contatos com usuários externos, dos convites e dos retornos recebidos. Também contribuí para manter a documentação do processo e as informações necessárias para as entregas dos marcos.  
   **Evidências:** `evidencias/evidencias.csv`, `evidencias/convite-externo.md` e `diario-debordo.md`.

3. **Contato com usuários externos e avaliação da experiência de utilização:** Participei do envio de convites e da análise dos três feedbacks recebidos. A partir dessas respostas, identificamos dificuldades na compreensão da API. Também participei de pesquisas e testes iniciais para desenvolver uma interface com campo de entrada, buscando facilitar as consultas.  
   **Evidências:** registros de 22/11 e 29/11 no `diario-debordo.md` e arquivos da pasta `evidencias/`.

### 3. Quanto tempo, aproximadamente, a ação consumiu por semana? Compare com as 28 horas de execução autônoma previstas.

Levando em consideração as atividades de documentação, organização das evidências, reuniões e conversas com meu colega, análise dos retornos dos usuários e preparação das entregas dos marcos, estimo que dediquei aproximadamente **3 a 4 horas por semana** ao projeto.

---

## Parte 2 — O que aconteceu com a ação

### 1. Retome os indicadores do plano.

| Indicador | Planejado | Obtido |
|---|---|---|
| Alcançabilidade | 3 pessoas externas à UFC utilizando a API | 3 pessoas externas convidadas e com retornos registrados |
| Retorno qualitativo | 3 avaliações de usuários externos | 3 feedbacks recebidos |
| Resultado do produto | 1 rota funcional, documentada e publicada | API publicada com uma rota funcional e documentação interativa |
| Formação acadêmica | Registros semanais no diário de bordo | Atividades, dificuldades e aprendizados registrados durante o desenvolvimento |

### 2. Onde a diferença foi maior? Qual é a explicação?

A maior diferença ocorreu na facilidade de utilização do produto. Inicialmente, nossa preocupação estava concentrada no funcionamento da API e na consulta correta dos dados do IBGE. Entretanto, os retornos dos usuários mostraram que nem todas as pessoas compreendiam facilmente como utilizar uma API.

Isso aconteceu principalmente porque nosso produto foi desenvolvido como uma interface de programação, que exige algum entendimento sobre requisições e parâmetros.

Percebemos que a documentação precisava ser mais explicativa e que uma interface visual poderia facilitar o acesso. Portanto, a principal diferença esteve na adequação da solução ao público, algo que só conseguimos perceber melhor depois dos testes externos.

### 3. Alguém de fora usou o que vocês fizeram? Como vocês sabem disso?

Sim. Três pessoas externas à UFC foram convidadas a conhecer e testar a API. Temos os registros dos contatos e dos retornos recebidos nos arquivos `evidencias/evidencias.csv` e `evidencias/convite-externo.md`.

Os feedbacks demonstraram diferentes experiências de utilização, permitindo identificar pontos positivos e dificuldades encontradas pelos usuários.

### 4. O que o público disse que vocês não esperavam ouvir?

Um dos retornos que mais chamou minha atenção foi a sugestão de disponibilizar informações climáticas dos municípios. Inicialmente, nosso foco estava somente nas informações territoriais do IBGE, então não havíamos considerado essa necessidade como uma possibilidade de evolução do produto.

Além disso, tivemos reclamações sobre a dificuldade de compreender o funcionamento da API. Isso nos fez perceber que, mesmo com o produto funcionando corretamente, sua utilização ainda poderia ser complicada para pessoas sem conhecimentos técnicos.

---

## Parte 3 — O que aconteceu com você

### 1. O que você não sabia fazer em agosto e sabe agora?

Durante o projeto, aprendi melhor sobre o funcionamento e a documentação de APIs, especialmente sobre como apresentar rotas, parâmetros, respostas JSON e códigos de erro de maneira compreensível.

Também aprendi mais sobre a utilização de dados públicos do IBGE, a importância de registrar corretamente as fontes e a organização de evidências em um projeto de extensão.

### 2. Qual foi o erro que custou mais tempo? O que você faria diferente?

Um dos problemas que mais exigiu ajustes foi perceber que o endereço utilizado inicialmente para apresentar a API aos usuários era `127.0.0.1`, que permite acesso somente à própria máquina. Isso impossibilitava que pessoas externas acessassem o produto.

Foi necessário configurar a hospedagem no Render e atualizar os convites com o endereço público da API.

Se pudesse fazer diferente, daria mais atenção à disponibilização externa desde as primeiras etapas do projeto, evitando esse problema próximo ao momento de apresentar o produto aos usuários.

### 3. O que faltou para a ação sair melhor?

Acredito que faltou mais tempo para desenvolver uma interface visual que facilitasse a utilização da API por pessoas sem conhecimentos técnicos.

Também seria interessante ter realizado mais avaliações com usuários durante o desenvolvimento, em vez de concentrar boa parte dessa validação nas etapas finais. Além disso, seria interessante explorar a possibilidade de adicionar informações climáticas dos municípios como uma evolução futura do projeto.

### 4. Alguma coisa nesta disciplina mudou o que você pensa sobre dados públicos ou sobre para quem você programa?

Sim. Antes do projeto, eu associava bastante o desenvolvimento de uma API à implementação técnica e ao funcionamento correto das requisições. Durante a extensão, percebi que disponibilizar dados públicos também envolve pensar em quem precisa acessá-los e nas dificuldades que essas pessoas podem encontrar.

Os dados já estavam disponíveis no IBGE, mas nosso projeto buscou criar uma maneira mais simples e específica de consultá-los.

Também entendi que programar para outras pessoas exige preocupação com documentação, acessibilidade e clareza, não somente com o código.

---

## Parte 4 — A equipe

### 1. Como o trabalho se distribuiu, honestamente?

O trabalho foi dividido conforme as responsabilidades definidas no plano de ação. Minha participação ficou mais concentrada na documentação, organização das evidências, definição da API e contato com usuários externos.

Wanderson ficou mais concentrado no desenvolvimento, na integração com o IBGE, no tratamento dos dados e nos testes automatizados.

### 2. O que cada integrante fez que você não teria feito sozinho?

Wanderson teve uma participação fundamental na implementação e manutenção da API, principalmente na integração com o serviço do IBGE, nas validações e nos testes automatizados. Essas atividades foram essenciais para que o produto funcionasse corretamente.

Minha participação contribuiu principalmente para organizar a documentação, registrar as evidências e acompanhar a interação com os usuários externos.

Essa divisão permitiu que conseguíssemos desenvolver o produto e, ao mesmo tempo, manter os registros necessários para a ação de extensão.

### 3. Houve momento em que a equipe travou? Como saiu?

Um momento de dificuldade ocorreu quando percebemos que o endereço local da API não permitia que os usuários externos acessassem o produto. Foi necessário conversar e buscar uma alternativa para disponibilizar o serviço publicamente. Nesse momento, o professor sugeriu a utilização do Render, que foi a solução adotada para hospedar a API.

Outro desafio foi compreender que os usuários tinham dificuldades para utilizar a API, mesmo depois de sua implementação. A partir dos feedbacks, discutimos melhorias na documentação e possibilidades de simplificar a interação com o produto.

---

## Considerações finais

Considero que a participação neste projeto foi importante para compreender melhor o desenvolvimento de soluções que utilizam dados públicos e que precisam atender a pessoas externas à universidade.

Apesar das limitações de tempo e do escopo, conseguimos disponibilizar uma API funcional, documentada e acessível publicamente.

Além dos conhecimentos técnicos adquiridos, aprendi que desenvolver um produto não significa apenas fazer com que ele funcione. Também precisamos pensar em como uma pessoa comum, que não possui conhecimentos de programação, vai utilizá-lo. Essa foi uma das principais lições que tirei do projeto.
