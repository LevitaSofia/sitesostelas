# 🎨 Guia de Personalização Rápida

## 📞 Informações de Contato - ALTERAR OBRIGATÓRIO

### 1. Número do WhatsApp ✅ JÁ ATUALIZADO
**Arquivo**: `index.html`
**Status**: ✅ Atualizado para `5516991020273`
**Número atual**: (16) 99102-0273

**Exemplos de onde alterar:**
```html
<!-- Linha ~30 -->
<a href="https://wa.me/5511999999999?text=Olá! Gostaria de solicitar um orçamento gratuito para telas de proteção." class="cta-button" target="_blank">

<!-- Linha ~50 -->
<a href="https://wa.me/5511999999999?text=Olá! Gostaria de solicitar um orçamento gratuito para telas de proteção." class="hero-cta" target="_blank">

<!-- E várias outras ocorrências... -->
```

### 2. Instagram ✅ JÁ ATUALIZADO
**Arquivo**: `index.html`
**Status**: ✅ Atualizado para `@sostelasribeirao`
**Instagram atual**: @sostelasribeirao

### 3. Área de Atendimento ✅ JÁ ATUALIZADO
**Arquivo**: `index.html`
**Status**: ✅ Atualizado para "Ribeirão Preto e Região"
**Área atual**: Ribeirão Preto e Região

### 4. Telefone Fixo ✅ JÁ ADICIONADO
**Arquivo**: `index.html`
**Status**: ✅ Adicionado telefone fixo
**Telefone atual**: (16) 3024-7057

## 🖼️ Imagens - RECOMENDADO

### Substituir Imagens do Hero e Galeria
**Arquivo**: `index.html`

**Imagens atuais (Unsplash):**
- Hero: `https://images.unsplash.com/photo-1581578731548-c6a0c3f2fcc0`
- Galeria: Várias URLs do Unsplash

**Como substituir:**
1. Faça upload das suas fotos para um servidor
2. Substitua as URLs pelas suas imagens
3. Mantenha o atributo `alt` descritivo

### Exemplo:
```html
<!-- Antes -->
<img src="https://images.unsplash.com/photo-1581578731548-c6a0c3f2fcc0" alt="Sacada com tela de proteção">

<!-- Depois -->
<img src="https://seudominio.com/suas-fotos/sacada-protecao.jpg" alt="Sacada com tela de proteção instalada pela SOS Telas">
```

## 🎨 Cores - OPCIONAL

### Alterar Paleta de Cores
**Arquivo**: `styles.css`
**Localizar**: Seção `:root` (linha ~20)

```css
:root {
    --primary-color: #ff6b35;    /* Laranja principal */
    --secondary-color: #2c3e50;  /* Azul escuro */
    --accent-color: #f39c12;     /* Laranja claro */
    /* ... outras variáveis */
}
```

### Sugestões de Cores:
- **Azul**: `#3498db`
- **Verde**: `#27ae60`
- **Roxo**: `#9b59b6`
- **Vermelho**: `#e74c3c`

## 📝 Textos - OPCIONAL

### Alterar Título Principal
**Arquivo**: `index.html`
**Localizar**: `<h1>Sua Família Segura, Sua Mente Tranquila</h1>`

### Alterar Subtítulo
**Localizar**: `<p>Instalação de redes de proteção com 5 anos de garantia...</p>`

### Alterar Nome da Empresa
**Arquivo**: `index.html`
**Localizar**: `<h2>SOS Telas de Proteção</h2>`
**Substituir por**: Nome da sua empresa

## 🔧 Configurações Avançadas

### Alterar Garantia
**Arquivo**: `index.html`
**Localizar**: "Garantia de 5 Anos"
**Substituir por**: Sua garantia real

### Alterar Formas de Pagamento
**Arquivo**: `index.html`
**Localizar**: "Aceitamos Cartão, PIX e Dinheiro"
**Modificar conforme necessário**

### Adicionar/Remover Serviços
**Arquivo**: `index.html`
**Seção**: `.services-grid`
**Copiar/remover** blocos `.service-card`

## 📱 Teste Rápido

### Checklist de Personalização:
- [ ] Número do WhatsApp alterado
- [ ] Instagram alterado
- [ ] Área de atendimento atualizada
- [ ] Imagens substituídas (opcional)
- [ ] Cores personalizadas (opcional)
- [ ] Textos ajustados (opcional)

### Como Testar:
1. Abra o arquivo `index.html` no navegador
2. Teste todos os botões do WhatsApp
3. Verifique se as informações estão corretas
4. Teste em celular (modo responsivo)

## 🚀 Próximos Passos

1. **Personalizar** conforme este guia
2. **Testar** em diferentes dispositivos
3. **Fazer upload** para hospedagem
4. **Configurar domínio** personalizado
5. **Monitorar** conversões e ajustar

## ❓ Dúvidas Comuns

**P: Como alterar apenas o número do WhatsApp?**
R: Use Ctrl+F para buscar `5511999999999` e substitua todas as ocorrências.

**P: Posso usar minhas próprias fotos?**
R: Sim! Apenas substitua as URLs das imagens pelas suas.

**P: Como alterar as cores?**
R: Edite as variáveis CSS na seção `:root` do arquivo `styles.css`.

**P: O site funciona em celular?**
R: Sim! O design é totalmente responsivo.

---

**💡 Dica**: Faça uma cópia de backup antes de personalizar!
