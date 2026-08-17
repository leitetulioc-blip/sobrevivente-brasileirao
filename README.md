# ⚽ SOBREVIVENTE - Brasileirão 2026

[![Deploy](https://img.shields.io/badge/Deploy-Vercel-blue)](https://vercel.com)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Jogo de palpites do Brasileirão onde os jogadores escolhem um time por rodada e tentam "sobreviver" até o fim do campeonato!

## 🎯 Regras
- Escolha 1 time por rodada
- Não pode repetir time
- Acertou = SOBREVIVE ✅
- Errou = MORTO ❌
- R$10,00 (única vez)

## 🚀 Tecnologias
- **Backend**: Node.js + Express
- **Banco**: Firebase Firestore
- **Frontend**: HTML + CSS + JavaScript
- **Deploy**: GitHub Actions + Vercel
- **API**: API-Football

## 📦 Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/sobrevivente-brasileirao.git

# Instale as dependências
cd sobrevivente-brasileirao/backend
npm install

# Configure as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas credenciais

# Inicie o servidor
npm start
