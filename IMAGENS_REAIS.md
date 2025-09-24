# 📸 Guia para Adicionar Imagens Reais

## 🖼️ Imagens Necessárias

Baseado no perfil da empresa e nas fotos fornecidas, você precisa das seguintes imagens:

### 1. **Imagem Principal (Hero Section)**
- **Localização**: Seção hero do site
- **Tamanho recomendado**: 800x600px ou maior
- **Descrição**: Profissional da SOS Telas instalando rede de proteção em sacada
- **Sugestão**: Use a foto do trabalhador com a camiseta "SOS Telas de Proteção"

### 2. **Galeria de Projetos**

#### **Sacadas**
- 3 imagens de sacadas com redes instaladas
- Tamanho: 400x300px cada
- Diferentes tipos: residencial, condomínio, apartamento

#### **Janelas**
- 3 imagens de janelas com telas de proteção
- Tamanho: 400x300px cada
- Diferentes tipos: janela comum, janela grande, apartamento

#### **Escadas**
- 3 imagens de escadas protegidas
- Tamanho: 400x300px cada
- Diferentes tipos: escada residencial, escada condomínio

#### **Piscinas**
- 3 imagens de piscinas com redes
- Tamanho: 400x300px cada
- Diferentes tipos: piscina residencial, área de lazer

## 🔄 Como Substituir as Imagens

### Método 1: Upload para Servidor
1. Faça upload das imagens para seu servidor de hospedagem
2. Substitua as URLs no arquivo `index.html`

### Método 2: Usar Google Drive ou Similar
1. Upload das imagens para Google Drive
2. Compartilhe com link público
3. Use o link direto no código

### Exemplo de Substituição:

```html
<!-- ANTES (imagem placeholder) -->
<img src="https://via.placeholder.com/800x600/ff6b35/ffffff?text=SOS+Telas+de+Proteção" alt="Profissional da SOS Telas instalando rede de proteção em sacada" loading="lazy">

<!-- DEPOIS (imagem real) -->
<img src="https://seudominio.com/images/profissional-instalando.jpg" alt="Profissional da SOS Telas instalando rede de proteção em sacada" loading="lazy">
```

## 📍 Locais no Código para Alterar

### Hero Section (Linha ~58)
```html
<img src="[SUA_IMAGEM_HERO]" alt="Profissional da SOS Telas instalando rede de proteção em sacada" loading="lazy">
```

### Galeria - Sacadas (Linhas ~157-165)
```html
<img src="[SUA_IMAGEM_SACADA_1]" alt="Sacada com rede de proteção instalada pela SOS Telas" loading="lazy">
<img src="[SUA_IMAGEM_SACADA_2]" alt="Sacada residencial com tela de proteção" loading="lazy">
<img src="[SUA_IMAGEM_SACADA_3]" alt="Sacada de condomínio protegida" loading="lazy">
```

### Galeria - Janelas (Linhas ~170-178)
```html
<img src="[SUA_IMAGEM_JANELA_1]" alt="Janela com tela de proteção instalada" loading="lazy">
<img src="[SUA_IMAGEM_JANELA_2]" alt="Janela residencial protegida" loading="lazy">
<img src="[SUA_IMAGEM_JANELA_3]" alt="Janelas de apartamento com redes de segurança" loading="lazy">
```

### Galeria - Escadas (Linhas ~183-191)
```html
<img src="[SUA_IMAGEM_ESCADA_1]" alt="Escada com rede de proteção" loading="lazy">
<img src="[SUA_IMAGEM_ESCADA_2]" alt="Escada residencial protegida" loading="lazy">
<img src="[SUA_IMAGEM_ESCADA_3]" alt="Escada de condomínio com tela de segurança" loading="lazy">
```

### Galeria - Piscinas (Linhas ~196-204)
```html
<img src="[SUA_IMAGEM_PISCINA_1]" alt="Piscina com rede de proteção" loading="lazy">
<img src="[SUA_IMAGEM_PISCINA_2]" alt="Piscina residencial protegida" loading="lazy">
<img src="[SUA_IMAGEM_PISCINA_3]" alt="Área de piscina com tela de proteção" loading="lazy">
```

## 🎨 Dicas para Boas Imagens

### Qualidade das Fotos:
- **Resolução**: Mínimo 800px de largura
- **Formato**: JPG ou PNG
- **Compressão**: Otimizada para web (menor tamanho de arquivo)
- **Iluminação**: Boa iluminação natural ou artificial

### Conteúdo das Fotos:
- **Profissional**: Use a foto do trabalhador com a camiseta da empresa
- **Projetos Concluídos**: Mostre trabalhos bem executados
- **Diferentes Tipos**: Varie os tipos de instalação
- **Ambiente Limpo**: Evite fotos com bagunça ou desorganização

### SEO das Imagens:
- **Nome do arquivo**: Use nomes descritivos (ex: "sacada-rede-protecao-ribeirao.jpg")
- **Alt text**: Mantenha as descrições já criadas
- **Loading lazy**: Já configurado para melhor performance

## 🚀 Ferramentas Recomendadas

### Para Otimizar Imagens:
1. **TinyPNG** - Comprimir sem perder qualidade
2. **Squoosh** (Google) - Ferramenta online gratuita
3. **Photoshop** - Para edição avançada

### Para Hospedar Imagens:
1. **Google Drive** - Gratuito e fácil
2. **Imgur** - Específico para imagens
3. **Servidor próprio** - Mais profissional

## ✅ Checklist Final

- [ ] Imagem hero principal adicionada
- [ ] 3 imagens de sacadas adicionadas
- [ ] 3 imagens de janelas adicionadas
- [ ] 3 imagens de escadas adicionadas
- [ ] 3 imagens de piscinas adicionadas
- [ ] Todas as imagens otimizadas para web
- [ ] URLs atualizadas no código
- [ ] Site testado com as novas imagens

## 📞 Suporte

Se precisar de ajuda para adicionar as imagens:
- **WhatsApp**: (16) 99102-0273
- **Instagram**: @sostelasribeirao

---

**💡 Dica**: Teste o site após adicionar cada imagem para garantir que está carregando corretamente!
