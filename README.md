# Pateo Cafe — Menu Digital

Menu digital com QR Code para o Páteo Café, Lisboa.  
Disponível em 6 idiomas: 🇵🇹 🇬🇧 🇫🇷 🇪🇸 🇩🇪 🇮🇹

**Site online:** [tubular-creponne-bfe5b7.netlify.app](https://tubular-creponne-bfe5b7.netlify.app)

---

## Como atualizar o menu

Todos os dados do menu (pratos, preços, descrições) estão no ficheiro `data.js`.

Para alterar um preço, adicionar um prato ou remover um item:

1. Abre o ficheiro `data.js`
2. Encontra o item que queres alterar
3. Edita o campo `price`, `name_pt`, `desc_pt`, etc.
4. Guarda o ficheiro
5. Envia para o Netlify (ver secção abaixo)

---

## Como publicar uma atualização no site

1. Acede a [netlify.com](https://netlify.com) e faz login
2. Abre o projeto **tubular-creponne-bfe5b7**
3. Clica em **Deploys**
4. Arrasta a pasta `pateo-cafe-menu` para a área de upload
5. O site fica atualizado em segundos — o URL não muda

---

## Ficheiros do projeto

| Ficheiro | Descrição |
|---|---|
| `index.html` | O menu digital que os clientes veem |
| `data.js` | Todos os dados: pratos, preços, informações do café |
| `generate_qr.html` | Gerador do QR Code para imprimir nas mesas |

---

## Contacto do desenvolvedor

Desenvolvido por **Daniel Viana**
