# 🖼️ Guia de Imagens - Estilo Livre

Este documento lista todas as imagens utilizadas no site da Barbearia Estilo Livre.

## 📌 Favicon

**Arquivo:** `favicon.svg`
- **Tipo:** SVG personalizado
- **Descrição:** Ícone de tesoura estilizada em gradiente dourado sobre fundo escuro
- **Uso:** Aparece na aba do navegador

## 🎨 Logotipo

**Arquivo:** `images/logo.svg`
- **Tipo:** SVG personalizado
- **Descrição:** Logo com tesoura e texto "Estilo Livre"
- **Uso:** Pode ser usado como alternativa ao ícone + texto do navbar

## 📸 Imagens do Site

### Seção Home (Hero)
- **URL:** `https://images.unsplash.com/photo-1585747860715-2ba37e788b70`
- **Descrição:** Interior moderno de barbearia
- **Fonte:** Unsplash
- **Fotógrafo:** Unsplash Community
- **Dimensões recomendadas:** 800px largura

### Seção Sobre Nós
- **URL:** `https://images.unsplash.com/photo-1503951914875-452162b0f3f1`
- **Descrição:** Barbeiro profissional trabalhando
- **Fonte:** Unsplash
- **Fotógrafo:** Unsplash Community
- **Dimensões recomendadas:** 800px largura

### Depoimentos - Avatares

#### Carlos Eduardo
- **URL:** `https://i.pravatar.cc/150?img=12`
- **Fonte:** Pravatar (avatares aleatórios)
- **Dimensões:** 150x150px

#### Rafael Santos
- **URL:** `https://i.pravatar.cc/150?img=33`
- **Fonte:** Pravatar
- **Dimensões:** 150x150px

#### Bruno Almeida
- **URL:** `https://i.pravatar.cc/150?img=68`
- **Fonte:** Pravatar
- **Dimensões:** 150x150px

## 🔄 Como Substituir por Imagens Locais

Se você deseja usar imagens locais em vez de URLs externas:

### 1. Baixar as Imagens

**Para a seção Hero:**
```
Visite: https://unsplash.com/s/photos/barbershop-interior
Baixe uma imagem de alta qualidade
Salve como: images/hero-barbershop.jpg
```

**Para a seção Sobre:**
```
Visite: https://unsplash.com/s/photos/barber-working
Baixe uma imagem de alta qualidade
Salve como: images/about-barber.jpg
```

**Para os avatares:**
```
Você pode usar fotos de modelos ou clientes reais
Salve como: images/cliente1.jpg, images/cliente2.jpg, images/cliente3.jpg
```

### 2. Atualizar o HTML

Substitua as URLs no arquivo `index.html`:

**Hero Section:**
```html
<!-- De: -->
<img src="https://images.unsplash.com/photo-1585747860715-2ba37e788b70?w=800&q=80"

<!-- Para: -->
<img src="images/hero-barbershop.jpg"
```

**Sobre Nós:**
```html
<!-- De: -->
<img src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?w=800&q=80"

<!-- Para: -->
<img src="images/about-barber.jpg"
```

**Depoimentos (exemplo):**
```html
<!-- De: -->
<img src="https://i.pravatar.cc/150?img=12"

<!-- Para: -->
<img src="images/cliente1.jpg"
```

## 🎯 Sugestões de Imagens Adicionais

### Para Melhorar o Site:

1. **Background texture** para o hero
   - Padrões sutis de barbearia
   - Texturas de madeira ou couro

2. **Galeria de trabalhos** (opcional)
   - Fotos de antes/depois
   - Portfolio de cortes

3. **Imagens para os cards de serviços**
   - Corte de cabelo: Close-up de tesouras
   - Barba: Produtos de barba
   - Hidratação: Produtos capilares
   - Coloração: Paleta de cores
   - Tratamento facial: Ambiente spa
   - Pacote completo: Cadeira de barbeiro premium

### Fontes Gratuitas de Imagens:

- **Unsplash:** https://unsplash.com
- **Pexels:** https://pexels.com
- **Pixabay:** https://pixabay.com

### Termos de Busca Recomendados:
- "barbershop"
- "barber"
- "haircut"
- "men's grooming"
- "barber shop interior"
- "professional barber"

## ⚙️ Otimização de Imagens

### Ferramentas Recomendadas:
1. **TinyPNG** - https://tinypng.com
2. **Squoosh** - https://squoosh.app
3. **ImageOptim** (Mac)

### Diretrizes:
- **Formato:** WebP ou JPEG para fotos
- **Formato:** SVG para logos e ícones
- **Tamanho máximo:** 200KB por imagem
- **Dimensões:**
  - Hero: 1200x800px
  - Sobre: 800x800px
  - Avatares: 150x150px
  - Cards: 400x300px

## 📱 Responsividade

Todas as imagens devem ter a classe `img-fluid` do Bootstrap para serem responsivas automaticamente.

```html
<img src="caminho/imagem.jpg" alt="Descrição" class="img-fluid">
```

## ♿ Acessibilidade

Sempre inclua o atributo `alt` descritivo em todas as imagens:

```html
<img src="imagem.jpg" alt="Barbeiro cortando cabelo de cliente">
```

## 📄 Licenças

- **Unsplash:** Licença gratuita para uso comercial e pessoal
- **Pravatar:** Serviço gratuito de avatares placeholder
- **SVGs personalizados:** Criados especialmente para este projeto

---

**Nota:** As URLs do Unsplash podem mudar. Para produção, recomenda-se baixar e hospedar as imagens localmente.
