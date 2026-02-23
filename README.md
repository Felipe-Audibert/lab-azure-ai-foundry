# lab-azure-ai-foundry
Nesse lab foram explorados as ferramentas de chatbot e RAG deploy de uma ferramenta de apoio para pesquisa em um web app azure.

## Desenvolvimento
Foi criado um ambiente de azure Foundry na azure e os pdf's de artigos cientificos da area de metasuperficies foram cadastrados como dados pesquisaveis em banco vetorial. Dessa forma a função de RAG para pesquisa está configurado, o processo todo foi rápido e as configurações padrões do ambiente são funcionais, o que permite rápido desenvolvimento a baixo custo, acelerando a construção de POC e testes.

![artigos](img/artigos.png)
![projects](img/Project.png)

Depois foi feito um deploy com web app da azure. O chat precisou de alguns debugs para acessar o key-vault e realizar as autenticações necessárias para funcionar, mas depois disso funcionou bem.
![web_app](img/web_app.png)



