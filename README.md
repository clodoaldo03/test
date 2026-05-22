# 🍼 SOS Primeiros Meses - Landing Page

Landing page de alta conversão para o e-book "SOS Primeiros Meses" - Guia de sobrevivência para mães de primeira viagem.

## 🚀 Como Publicar no GitHub Pages

### Passo a Passo Simples:

1. **Crie um repositório no GitHub**
   - Vá para https://github.com/new
   - Nomeie como `sos-primeiros-meses` (ou qualquer nome que preferir)
   - Marque como **Public**
   - Clique em "Create repository"

2. **Faça upload dos arquivos**
   - No repositório criado, clique em "uploading an existing file"
   - Arraste TODOS os arquivos desta pasta (exceto a pasta `node_modules` se existir)
   - Clique em "Commit changes"

3. **Ative o GitHub Pages**
   - Vá em **Settings** do repositório
   - No menu lateral, clique em **Pages**
   - Em "Source", selecione **GitHub Actions**
   - O deploy será feito automaticamente!

4. **Acesse seu site**
   - Após o deploy (cerca de 2-3 minutos), seu site estará em:
   - `https://SEU_USUARIO.github.io/sos-primeiros-meses/`

## 📁 Estrutura do Projeto

```
├── .github/workflows/deploy.yml  # Deploy automático
├── src/
│   ├── App.tsx                    # Landing page principal
│   ├── index.css                  # Estilos
│   └── main.tsx                   # Ponto de entrada
├── index.html                     # HTML base
├── package.json                   # Dependências
└── vite.config.ts                 # Configuração do Vite
```

## 🛠️ Para Desenvolvimento Local

```bash
# Instalar dependências
npm install

# Iniciar servidor de desenvolvimento
npm run dev

# Build para produção
npm run build
```

## 📝 Copy Completa Incluída

- ✅ 3 opções de Headlines (para teste A/B)
- ✅ Sub-headline acolhedora
- ✅ Framework PAS (Problema-Agitação-Solução)
- ✅ 6 benefícios persuasivos
- ✅ 2 bônus digitais
- ✅ Ancoragem de preço
- ✅ Garantia de 7 dias
- ✅ CTAs focados em transformação
- ✅ FAQ com 4 perguntas estratégicas

## 🎨 Tecnologias

- React 19
- Vite
- Tailwind CSS
- Lucide Icons

## 📄 Licença

© 2024 SOS Primeiros Meses
