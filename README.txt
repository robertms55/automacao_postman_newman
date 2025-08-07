# Testes de API - Postman + Newman

Este projeto contém uma collection do Postman para testes automatizados de API. Os testes podem ser executados via linha de comando com o [Newman](https://www.npmjs.com/package/newman) e gerar relatórios em HTML.

---

##  Requisitos

- [Node.js](https://nodejs.org) instalado (recomenda-se LTS)
- Newman instalado globalmente:
  
```bash
npm install -g newman


```Instalar reporter extra
npm install -g newman-reporter-htmlextra

```Gerar relatório com htmlextra:
newman run minha-collection.postman_collection.json -r htmlextra --reporter-htmlextra-export resultado.html
