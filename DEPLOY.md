# 🚀 Guia de Deploy - SOS Telas de Proteção

## 📋 Checklist Pré-Deploy

### ✅ **Arquivos Essenciais**
- [x] `index.html` - Página principal
- [x] `styles.css` - Estilos CSS
- [x] `script.js` - Funcionalidades JavaScript
- [x] `manifest.json` - PWA manifest
- [x] `sw.js` - Service Worker
- [x] `README.md` - Documentação

### ⏳ **Assets Pendentes**
- [ ] Logo otimizado (PNG/WebP)
- [ ] Favicon (16x16, 32x32, 48x48)
- [ ] Ícones PWA (192x192, 512x512)
- [ ] Imagens reais dos projetos
- [ ] Imagem hero principal

## 🌐 Opções de Hospedagem

### 1. **Netlify (Recomendado)**

#### **Vantagens:**
- Deploy automático via Git
- HTTPS gratuito
- CDN global
- Formulários nativos
- Analytics integrado

#### **Como fazer:**
1. Acesse [netlify.com](https://netlify.com)
2. Clique em "New site from Git"
3. Conecte seu repositório GitHub
4. Configure build settings:
   ```
   Build command: (deixar vazio)
   Publish directory: /
   ```
5. Configure domínio personalizado
6. Ative HTTPS

#### **Configurações Netlify:**
```toml
# netlify.toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"

[[headers]]
  for = "/sw.js"
  [headers.values]
    Cache-Control = "public, max-age=0, must-revalidate"
```

### 2. **Vercel**

#### **Vantagens:**
- Deploy instantâneo
- Otimização automática
- Edge functions
- Analytics

#### **Como fazer:**
1. Acesse [vercel.com](https://vercel.com)
2. Conecte conta GitHub
3. Importe repositório
4. Configure projeto:
   ```
   Framework Preset: Other
   Root Directory: ./
   Build Command: (deixar vazio)
   Output Directory: ./
   ```

### 3. **GitHub Pages**

#### **Vantagens:**
- Gratuito
- Integração com GitHub
- HTTPS automático

#### **Como fazer:**
1. Faça upload dos arquivos para repositório GitHub
2. Vá em Settings > Pages
3. Selecione source: Deploy from a branch
4. Escolha branch: main
5. Configure domínio personalizado (opcional)

### 4. **Hospedagem Tradicional**

#### **Requisitos:**
- Servidor web (Apache/Nginx)
- Suporte a HTTPS
- PHP (opcional para formulários)

#### **Arquivos para upload:**
- Todos os arquivos HTML, CSS, JS
- Pasta `assets/` com imagens
- Arquivo `.htaccess` (Apache)

## 🔧 Configurações de Produção

### **1. Otimização de Imagens**

#### **Formato WebP (Recomendado):**
```bash
# Usando cwebp
cwebp -q 80 input.jpg -o output.webp

# Para múltiplas imagens
find . -name "*.jpg" -exec cwebp -q 80 {} -o {}.webp \;
```

#### **Tamanhos Otimizados:**
- Hero image: 1200x800px (WebP, < 200KB)
- Galeria: 800x600px (WebP, < 100KB)
- Ícones: 192x192px, 512x512px (PNG)

### **2. Minificação**

#### **CSS:**
```bash
# Usando clean-css-cli
npx clean-css-cli -o styles.min.css styles.css
```

#### **JavaScript:**
```bash
# Usando terser
npx terser script.js -o script.min.js -c -m
```

### **3. Compressão Gzip**

#### **Apache (.htaccess):**
```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>
```

#### **Nginx:**
```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
```

## 🔒 Segurança

### **Headers de Segurança:**

#### **Apache (.htaccess):**
```apache
Header always set X-Content-Type-Options nosniff
Header always set X-Frame-Options DENY
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
```

#### **Nginx:**
```nginx
add_header X-Content-Type-Options nosniff;
add_header X-Frame-Options DENY;
add_header X-XSS-Protection "1; mode=block";
add_header Referrer-Policy "strict-origin-when-cross-origin";
```

### **HTTPS Obrigatório:**
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

## 📊 Analytics & Monitoramento

### **1. Google Analytics 4**

#### **Configuração:**
```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### **2. Google Search Console**

#### **Verificação:**
1. Acesse [search.google.com/search-console](https://search.google.com/search-console)
2. Adicione propriedade (domínio)
3. Verifique propriedade via HTML tag
4. Envie sitemap

### **3. Monitoramento de Performance**

#### **Google PageSpeed Insights:**
- URL: [pagespeed.web.dev](https://pagespeed.web.dev)
- Teste regular para Core Web Vitals

#### **GTmetrix:**
- URL: [gtmetrix.com](https://gtmetrix.com)
- Monitoramento contínuo

## 🔄 Processo de Deploy

### **1. Preparação**
```bash
# 1. Teste local
python -m http.server 8000

# 2. Verifique responsividade
# 3. Teste todos os links
# 4. Valide formulário WhatsApp
```

### **2. Upload dos Arquivos**
```bash
# Para FTP/SFTP
scp -r * user@server:/var/www/html/

# Para Git
git add .
git commit -m "Deploy v1.0"
git push origin main
```

### **3. Configuração de Domínio**

#### **DNS Records:**
```
A Record: @ -> IP_DO_SERVIDOR
CNAME: www -> seu-dominio.com
```

#### **SSL Certificate:**
- Let's Encrypt (gratuito)
- Cloudflare (gratuito)
- Certificado comercial

### **4. Testes Pós-Deploy**
- [ ] Site carrega corretamente
- [ ] WhatsApp funciona
- [ ] Formulário envia mensagem
- [ ] Mobile responsivo
- [ ] HTTPS ativo
- [ ] Speed test OK

## 📱 PWA Configuration

### **1. Manifest.json**
```json
{
  "name": "SOS Telas de Proteção",
  "short_name": "SOS Telas",
  "theme_color": "#d92828",
  "background_color": "#ffffff",
  "display": "standalone"
}
```

### **2. Service Worker**
- Cache estratégico
- Offline fallback
- Update notifications

## 🚨 Troubleshooting

### **Problemas Comuns:**

#### **Site não carrega:**
- Verifique DNS
- Confirme arquivos no servidor
- Teste sem cache (Ctrl+F5)

#### **WhatsApp não funciona:**
- Verifique número no código
- Teste em dispositivo móvel
- Confirme link wa.me

#### **Imagens não aparecem:**
- Verifique caminhos relativos
- Confirme upload das imagens
- Teste diferentes navegadores

#### **CSS não aplica:**
- Verifique cache do navegador
- Confirme arquivo CSS no servidor
- Teste sem cache

## 📞 Suporte Pós-Deploy

### **Monitoramento:**
- Uptime monitoring (UptimeRobot)
- Performance monitoring
- Error tracking (Sentry)

### **Backup:**
- Backup regular dos arquivos
- Versionamento de mudanças
- Documentação de alterações

### **Manutenção:**
- Atualizações de segurança
- Otimizações de performance
- Conteúdo atualizado

---

**🚀 Site pronto para gerar orçamentos qualificados via WhatsApp!**
