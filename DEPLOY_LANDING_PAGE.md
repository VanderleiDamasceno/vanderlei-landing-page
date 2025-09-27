# 🚀 Deploy da Landing Page de Pré-Lançamento

## Estratégia de Publicação

Esta landing page deve ser publicada **PRIMEIRO** no domínio oficial www.vanderleidemouradamasceno.com.br, funcionando como teaser até que o site completo esteja pronto.

## 📋 Passo a Passo Completo

### 1. Upload para GitHub

1. **Criar repositório no GitHub:**
   - Nome: `vanderlei-landing-page`
   - Descrição: "Landing page de pré-lançamento - Vanderlei de Moura Damasceno"
   - Visibilidade: **Public**

2. **Upload dos arquivos:**
   - Faça upload de todos os arquivos desta pasta
   - Ou clone e faça push para seu repositório

### 2. Deploy na Vercel

1. **Acessar Vercel:**
   - Vá para [vercel.com](https://vercel.com)
   - Faça login com sua conta GitHub

2. **Criar projeto:**
   - Clique em "New Project"
   - Selecione o repositório `vanderlei-landing-page`

3. **Configurações:**
   ```
   Project Name: vanderlei-landing-page
   Framework Preset: Vite
   Root Directory: ./
   Build Command: npm run build
   Output Directory: dist
   Install Command: npm install
   ```

4. **Deploy inicial:**
   - Clique em "Deploy"
   - Aguarde o build (2-3 minutos)
   - Anote a URL temporária

### 3. Configurar Domínio Oficial

1. **Adicionar domínio na Vercel:**
   - Vá para Settings > Domains
   - Adicione: `www.vanderleidemouradamasceno.com.br`

2. **Registros DNS fornecidos pela Vercel:**
   ```
   Tipo: CNAME
   Nome: www
   Valor: cname.vercel-dns.com
   TTL: 3600
   ```

### 4. Configurar DNS no Registro.br

1. **Painel do Registro.br:**
   - Acesse [registro.br](https://registro.br)
   - Vá para "Meus domínios" > `vanderleidemouradamasceno.com.br`

2. **Configurar zona DNS:**
   - DNS > Zona DNS
   - **Adicionar registro CNAME:**
     - Tipo: CNAME
     - Nome: www
     - Valor: cname.vercel-dns.com
     - TTL: 3600

3. **Redirecionamento do domínio raiz (opcional):**
   - Tipo: A
   - Nome: @
   - Valor: 76.76.19.61
   - TTL: 3600

### 5. Verificação e SSL

1. **Aguardar propagação:**
   - Tempo: 15 minutos a 24 horas
   - Teste: `nslookup www.vanderleidemouradamasceno.com.br`

2. **SSL automático:**
   - ✅ Vercel configura automaticamente
   - ✅ Certificado Let's Encrypt gratuito
   - ✅ HTTPS forçado

3. **Verificar funcionamento:**
   - Acesse: `https://www.vanderleidemouradamasceno.com.br`
   - Teste o formulário de newsletter
   - Verifique responsividade

## 🔄 Transição para Site Completo

### Quando o site completo estiver pronto:

1. **Manter landing page como backup:**
   - Renomeie o projeto na Vercel para `vanderlei-landing-backup`
   - Mantenha o repositório GitHub

2. **Deploy do site completo:**
   - Crie novo projeto na Vercel com o site completo
   - Configure o mesmo domínio (substituirá automaticamente)

3. **Migração de dados:**
   - Exporte emails coletados da landing page
   - Importe para o sistema de newsletter definitivo

## 📊 Monitoramento da Landing Page

### Métricas importantes:
- **Visitantes únicos**
- **Taxa de conversão** (cadastros/visitas)
- **Origem do tráfego**
- **Dispositivos utilizados**

### Vercel Analytics:
- Ative nas configurações do projeto
- Monitore Core Web Vitals
- Acompanhe performance

## 🛠️ Manutenção

### Atualizações possíveis:
- **Ajustar texto** da mensagem de pré-lançamento
- **Adicionar contador** regressivo (se houver data definida)
- **Incluir prévia** de conteúdo (trechos de livros)
- **Atualizar links** das redes sociais

### Como atualizar:
1. Edite os arquivos no repositório GitHub
2. Faça commit das alterações
3. Vercel fará deploy automático

## 🔒 Configurações de Segurança

### Headers de segurança (já configurados):
- X-Content-Type-Options: nosniff
- X-Frame-Options: DENY
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: strict-origin-when-cross-origin

### LGPD:
- ✅ Consentimento explícito implementado
- ✅ Finalidade clara do cadastro
- ✅ Dados mínimos coletados

## 📞 Suporte

### Se houver problemas:

1. **DNS não propaga:**
   - Aguarde até 24h
   - Verifique configuração no Registro.br
   - Use ferramentas online de verificação DNS

2. **SSL não ativa:**
   - Aguarde propagação DNS completa
   - Refresh na configuração da Vercel
   - Contate suporte da Vercel se necessário

3. **Formulário não funciona:**
   - Verifique console do navegador
   - Teste em diferentes dispositivos
   - Confirme validação LGPD

## ✅ Checklist Final

- [ ] Repositório criado no GitHub
- [ ] Deploy realizado na Vercel
- [ ] Domínio configurado
- [ ] DNS configurado no Registro.br
- [ ] SSL ativo e funcionando
- [ ] Formulário de newsletter testado
- [ ] Links das redes sociais funcionando
- [ ] Responsividade verificada
- [ ] Analytics configurado
- [ ] Backup da landing page planejado

---

**Resultado esperado:**
Landing page elegante funcionando em `https://www.vanderleidemouradamasceno.com.br`, capturando interessados enquanto o site completo é desenvolvido.

**Tempo estimado:** 30 minutos + propagação DNS

---

**Desenvolvido por:** Manus AI  
**Para:** Vanderlei de Moura Damasceno  
**Data:** 27 de Setembro, 2024
