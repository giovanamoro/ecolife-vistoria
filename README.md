# Ecolife – Vistoria de Campo

App para vistoria de lotes do empreendimento Ecolife. Funciona no celular/tablet e salva os dados localmente.

## Fluxo

1. **Campo (celular)** → preenche o questionário lote a lote → exporta `.json`
2. **Escritório (computador)** → acessa `/exportar` → importa o `.json` → baixa o `.xlsx`

## Deploy no Vercel (passo a passo)

### 1. Instalar dependências
```bash
npm install
```

### 2. Testar localmente (opcional)
```bash
npm run dev
# Abra http://localhost:3000
```

### 3. Subir para o GitHub
```bash
git init
git add .
git commit -m "Ecolife vistoria app"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/ecolife-vistoria.git
git push -u origin main
```

### 4. Deploy no Vercel
1. Acesse https://vercel.com e faça login
2. Clique em **"Add New Project"**
3. Importe o repositório do GitHub
4. Clique em **"Deploy"** (sem configurações extras)
5. Pronto! Você recebe uma URL tipo `ecolife-vistoria.vercel.app`

## Páginas

- `/` → Questionário de campo (use no celular)
- `/exportar` → Importa JSON e gera Excel (use no computador)

## Dados

Os dados ficam salvos no **localStorage** do browser. Isso significa:
- ✅ Funciona offline
- ✅ Persiste ao fechar e reabrir o app
- ⚠️ Cada dispositivo/browser tem seus próprios dados
- ⚠️ Limpar dados do browser apaga as respostas

Por isso o fluxo é: exportar JSON no celular → importar no computador.
