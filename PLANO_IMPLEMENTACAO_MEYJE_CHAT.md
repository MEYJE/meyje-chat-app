# Plano de Implementação - MEYJE Chat

## Objetivo
Customizar o aplicativo Chatwoot Mobile para "MEYJE Chat" e empacotar em APK.

## Fases do Plano

### Fase 1: Preparação do Ambiente
- [x] Verificar dependências do sistema (Node.js, pnpm, EAS CLI)
- [x] Instalar dependências do projeto
- [x] Configurar EAS CLI

### Fase 2: Customização do App
- [x] Alterar nome do app para "MEYJE Chat"
- [x] Atualizar slug do app
- [x] Modificar package name e bundle identifier
- [x] Atualizar URLs para app.magechat.com.br
- [x] Configurar variáveis de ambiente necessárias

### Fase 3: Configuração do Build
- [x] Criar arquivo .env com variáveis necessárias
- [x] Configurar EAS Build para build local
- [x] Testar configuração

### Fase 4: Geração do APK
- [ ] Executar build local do APK
- [ ] Verificar arquivo gerado
- [ ] Testar instalação

### Fase 5: Documentação
- [ ] Criar documentação de instalação
- [ ] Documentar processo de build
- [ ] Criar guia de distribuição

## Progresso
- **Status**: Pausado - Aguardando criação do Android Keystore
- **Fase atual**: Fase 4 - Geração do APK
- **Próximos passos**: Criar Android Keystore e finalizar build

## Resumo do que foi feito:

### ✅ Fase 1: Preparação do Ambiente (COMPLETA)
- Node.js v22.14.0 instalado
- pnpm v10.13.1 instalado
- EAS CLI v16.17.4 instalado
- Dependências do projeto instaladas com `pnpm install`
- Login no EAS realizado com sucesso (usuário: meyje)

### ✅ Fase 2: Customização do App (COMPLETA)
- Nome do app alterado para "MEYJE Chat"
- Slug alterado para "meyje-chat"
- Package name Android: "com.meyje.chat"
- Bundle identifier iOS: "com.meyje.chat"
- URLs atualizadas para "app.magechat.com.br"
- Owner alterado para "meyje"
- Package.json atualizado para "@meyje/mobile-app"

### ✅ Fase 3: Configuração do Build (COMPLETA)
- Projeto EAS criado: @meyje/meyje-chat
- Project ID: 600cc97e-2f81-4fe8-be8b-4f089a5f900d
- Arquivo .env criado com configurações
- EAS Build configurado para Android e iOS
- Arquivo eas.json atualizado com perfil "preview"

### 🔄 Fase 4: Geração do APK (EM ANDAMENTO)
- Tentativa de build falhou devido à falta de Android Keystore
- Erro: "Request failed: 500 (Internal Server Error)" ao gerar keystore no servidor
- Necessário criar keystore manualmente

## Próximos Passos:

### 1. Criar Android Keystore
```bash
# Instalar Java JDK se necessário
# Usar keytool para criar keystore:
keytool -genkey -v -keystore meyje-chat.keystore -alias meyje-chat -keyalg RSA -keysize 2048 -validity 10000
```

### 2. Configurar Keystore no EAS
```bash
# Fazer upload da keystore:
eas credentials
```

### 3. Executar Build Final
```bash
# Build para APK:
eas build --platform android --profile preview

# Ou build para AAB (produção):
eas build --platform android --profile production
```

## Arquivos Modificados:
- `app.config.ts` - Configurações do app customizadas
- `package.json` - Nome do projeto atualizado
- `eas.json` - Configurações de build
- `.env` - Variáveis de ambiente
- `env.example` - Exemplo de configuração

## Configurações Importantes:
- **URL do Chatwoot**: https://app.magechat.com.br
- **Project ID**: 600cc97e-2f81-4fe8-be8b-4f089a5f900d
- **Package**: com.meyje.chat
- **Slug**: meyje-chat

## Notas Técnicas
- Projeto usa Expo SDK 52
- Build via EAS Build (local ou remoto)
- Variáveis de ambiente necessárias identificadas
- Scripts de build já configurados no package.json
