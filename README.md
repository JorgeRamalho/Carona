# Carona

Aplicativo brasileiro de mobilidade urbana, com taxa de 5%, para passageiros e motoristas.

📂 **Repositório:** [github.com/JorgeRamalho/Carona](https://github.com/JorgeRamalho/Carona)

## Sobre

O Carona é um aplicativo de corridas para quem se desloca no Brasil e quer pagar menos do que nos aplicativos que cobram até 25% de taxa. A taxa fixa é de 5%, e o motorista fica com 95% do valor. Passageiro e motorista usam o mesmo site para se cadastrar, pedir ou aceitar corridas e acompanhar o trajeto.

## Funcionalidades

- Cadastro e login de passageiro e de motorista, com recuperação e redefinição de senha
- Cadastro do motorista com CNH, categoria e dados do veículo
- Estimativa de preço antes de confirmar a corrida, já com a taxa de 5%
- Pedido de corrida com Pix, dinheiro ou cartão, histórico e painel de uso do passageiro
- Painel do motorista para ficar online, aceitar, iniciar e concluir a corrida e ver os ganhos
- Avaliação ao final da corrida
- Instalação como aplicativo (PWA), com QR Code e página offline
- Rota no Google Maps quando a chave da API está configurada

## Tecnologias

- HTML, CSS e JavaScript
- Node.js com Express
- Autenticação com bcryptjs e token JWT
- Persistência local em JSON
- Google Maps
- PWA, com manifesto e service worker

## Como executar

É preciso ter o Node.js instalado.

```bash
git clone https://github.com/JorgeRamalho/Carona.git
cd Carona
npm install
npm start
```

O aplicativo abre em `http://localhost:3000`. O comando `npm run dev` sobe o mesmo servidor.

Para calcular a rota pelo Google Maps, copie o modelo de ambiente e preencha `GOOGLE_MAPS_API_KEY`:

```bash
cp config/.env.example .env
```

O arquivo `.env` é opcional. Com a chave, a rota vem do Google Maps. O preço também pode sair de uma estimativa local, e o restante do aplicativo abre do mesmo jeito.

## Estrutura do projeto

A descrição das pastas está em [docs/ESTRUTURA.md](docs/ESTRUTURA.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial |
| `pages/` | Telas de login, passageiro, motorista e demais |
| `js/` | Interface das páginas e servidor Express |
| `css/` | Estilos da página inicial, da acessibilidade e dos painéis |
| `docs/` | Documentação extra |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
